# STP transparency through a Nokia SR Linux mac-vrf (L2CP xSTP tunneling)

A small containerlab demo of **L2CP transparency** on a Nokia **7220 IXR-D1**
(SR Linux 26.7.1): a mac-vrf with two bridged subinterfaces either **eats**
spanning-tree BPDUs (default) or **tunnels them transparently**, so that
customer/host STP can detect and break a loop that runs *through* the switch.

The demo reproduces the classic failure-then-fix story:

* **Tunneling off** — the D1 drops BPDUs at ingress. Two STP bridges connected
  both back-to-back *and* through the D1 form a physical triangle, but STP
  cannot see the leg through the D1: **an undetected L2 loop**.
* **Tunneling on** — BPDUs flow through the mac-vrf like ordinary L2 multicast.
  STP immediately spots the parallel path and **blocks the port toward the D1**,
  keeping the direct link. Kill the direct link and STP promotes the D1 path
  back into service (~30 s, classic 802.1D timers).

```
         eth2 ── direct link (STP cost 2) ── eth2
        ┌────┐                              ┌────┐
        │ h1 │ prio 4096 (root)             │ h2 │ prio 32768
        └────┘                              └────┘
         eth1 (cost 200)                     eth1 (cost 200)
           │                                   │
          e1-1                                e1-2
            └────────── [ dut: 7220 IXR-D1 ] ──┘
                     mac-vrf "mv1", 2 bridged subifs
                     (no STP of its own — SR Linux has none)
```

h1/h2 are plain Linux kernel bridges (`stp_state 1`) in the
[network-multitool](https://github.com/srl-labs/network-multitool) container —
the kernel originates and processes real 802.1D BPDUs, no daemon needed.
The D1-facing ports are costed 200 so the direct link deterministically wins
and the pruned leg is always the one through the D1.

## Requirements

* Docker + [containerlab](https://containerlab.dev) (tested with 0.77.0)
* Images (pulled automatically, no license file needed):
  `ghcr.io/nokia/srlinux:26.7.1`, `ghcr.io/srl-labs/network-multitool:latest`
* ~2 GB RAM free for the SR Linux node

## Step 0 — deploy

```bash
sudo containerlab deploy -t stp-transparency.clab.yml
```

Everything is pre-wired at deploy time: the DUT boots with the mac-vrf
configured (see `configs/dut.cfg`) but **L2CP tunneling off**, and both hosts
come up with their STP bridges already built.

> **⚠️ Do not add IP addresses to the hosts yet.** Until step 2 the triangle
> is a live loop that STP cannot see. The lab ships storm-safe — hosts have
> no IPs and IPv6 disabled, so there is nothing to flood — but any frame you
> inject would circulate forever.

## Step 1 — see the loop STP cannot see

Give STP ~30 s after deploy (listening → learning → forwarding), then:

```bash
docker exec clab-stp-transparency-h2 sh -c 'echo "eth1-viaD1: $(cat /sys/class/net/br0/brif/eth1/state)  eth2-direct: $(cat /sys/class/net/br0/brif/eth2/state)"'
```

States: `1` listening, `2` learning, `3` forwarding, `4` blocking. Expected:

```
eth1-viaD1: 3  eth2-direct: 3        <-- BOTH forwarding = loop is live
```

Root election *did* work (over the direct link), but h2's port into the D1
heard nothing, so h2 believes it is alone on that segment — check who h2
thinks the designated bridge on that wire is (it names **itself**):

```bash
docker exec clab-stp-transparency-h2 cat /sys/class/net/br0/brif/eth1/designated_bridge   # = h2's own bridge id
```

Meanwhile the D1 is eating every BPDU — counters on the DUT:

```bash
docker exec clab-stp-transparency-dut sr_cli "info from state system l2cp-transparency l2cp-statistics"
```

```
total-in-packets 28
total-in-discarded-packets 28        <-- all BPDUs dropped
total-in-tunneled-packets 0
```

The per-port rule that causes this:

```bash
docker exec clab-stp-transparency-dut sr_cli "info from state interface ethernet-1/1 ethernet l2cp-transparency xstp"
```

```
tunnel false
oper-rule drop-tagged-and-untagged
```

## Step 2 — enable xSTP tunneling

The knob is **per physical interface** (it covers all subinterfaces of that
port) and must be set on **both** ports — each is an ingress rule:

```bash
docker exec -i clab-stp-transparency-dut sr_cli <<'CFG'
enter candidate
set / interface ethernet-1/1 ethernet l2cp-transparency xstp tunnel true
set / interface ethernet-1/2 ethernet l2cp-transparency xstp tunnel true
commit now
CFG
```

## Step 3 — watch STP prune the D1 path

Within one hello (~2 s), h2 hears the root through the mac-vrf and blocks
its D1-facing port:

```bash
docker exec clab-stp-transparency-h2 sh -c 'echo "eth1-viaD1: $(cat /sys/class/net/br0/brif/eth1/state)  eth2-direct: $(cat /sys/class/net/br0/brif/eth2/state)"'
```

```
eth1-viaD1: 4  eth2-direct: 3        <-- D1 leg BLOCKED, direct link kept
```

`designated_bridge` on that port now names h1 (the root) instead of h2 —
proof the BPDUs really cross the mac-vrf. On the DUT the discard counter
freezes and `xstp in-tunneled-packets` starts climbing. h1's ports both stay
forwarding — it is the root; pruning always happens on the far bridge.

## Step 4 — data plane sanity

Safe to add IPs now (the loop is broken):

```bash
docker exec clab-stp-transparency-h1 ip addr add 10.0.0.1/24 dev br0
docker exec clab-stp-transparency-h2 ip addr add 10.0.0.2/24 dev br0
docker exec clab-stp-transparency-h1 ping -c 3 10.0.0.2
```

Expect 0% loss, RTT ~0.1 ms — the traffic rides the **direct** link
(capture on h2's blocked `eth1` during the ping: no ICMP; you may still see
h1's flooded ARP *arrive* there — a blocked port receives frames, it just
refuses to forward them into the bridge).

## Step 5 — failover: the pruned path is a real backup

```bash
docker exec clab-stp-transparency-h2 ip link set eth2 down
```

STP promotes the D1 path: listening → learning → forwarding, ~30 s
(2 × forward-delay). Then the same ping succeeds **through the mac-vrf** —
RTT jumps to ~0.7 ms, the D1 dataplane's signature. Bring `eth2` back up and
STP re-prunes the D1 leg.

## Cleanup

```bash
sudo containerlab destroy -t stp-transparency.clab.yml --cleanup
```

## Variation: dot1q-tagged service (VLAN 10)

Tunneling also works with tagged BPDUs — the oper-rule is
`tunnel-tagged-and-untagged` — and the VLAN tag survives the trip. Verified
delta vs. this lab, on the DUT (replace the subinterface config):

```
set / interface ethernet-1/1 vlan-tagging true
set / interface ethernet-1/1 subinterface 10 type bridged
set / interface ethernet-1/1 subinterface 10 admin-state enable
set / interface ethernet-1/1 subinterface 10 vlan encap single-tagged vlan-id 10
set / network-instance mv1 interface ethernet-1/1.10
```

(same for `ethernet-1/2`), and on the hosts send BPDUs tagged by bridging a
VLAN subinterface instead of the raw port:

```bash
ip link add link eth1 name eth1.10 type vlan id 10
ip link set eth1.10 master br0
```

Captured result: BPDUs arrive at the far host as
`802.1Q vlan 10 … STP 802.1d, Config` — tag intact, same pruning behavior.

## Notes

* Tested on: SR Linux **26.7.1**, `type: ixr-d1`, containerlab 0.77.0.
* Default L2CP behavior on 7220 IXR-Dx: xSTP/PTP/PAUSE dropped (tagged and
  untagged); LLDP/LACP/dot1x trapped to CPU if untagged. PAUSE is never
  tunnelable.
* This demo uses the **per-protocol** knob (`… l2cp-transparency xstp tunnel
  true`). The catch-all `tunnel-all-l2cp true` exists but is rejected on
  interfaces where LLDP is enabled — and SR Linux enables LLDP by default.
* The knob is per **port**, not per subinterface: you cannot tunnel BPDUs on
  one VLAN of a port while dropping them on another.
* xSTP L2CP tunneling is **not supported on 7250 IXR** platforms (7220
  IXR-Dx is fine — that is what this lab proves).
* Handy state paths:
  `info from state interface <if> ethernet l2cp-transparency` (per-port rule),
  `info from state system l2cp-transparency l2cp-statistics` (box-wide
  discarded/tunneled/trapped counters, incl. per-protocol),
  `tools system l2cp-transparency l2cp-total-statistics clear`.

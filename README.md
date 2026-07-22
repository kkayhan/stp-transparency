# STP transparency through a Nokia SR Linux mac-vrf

Containerlab lab: a **7220 IXR-D1** (SR Linux 26.7.1) with a mac-vrf and
**L2CP xSTP tunneling enabled** — the switch passes spanning-tree BPDUs
transparently. Two Linux STP bridges are connected back-to-back *and*
through the D1, forming a triangle; because the BPDUs cross the mac-vrf,
STP sees the redundant path and blocks the leg through the D1.

```
         eth2 ── direct link (STP cost 2) ── eth2
        ┌────┐                              ┌────┐
        │ h1 │ prio 4096 (root)             │ h2 │ prio 32768
        └────┘                              └────┘
         eth1 (cost 200)                     eth1 (cost 200, BLOCKED)
           │                                   │
          e1-1                                e1-2
            └────────── [ dut: 7220 IXR-D1 ] ──┘
                     mac-vrf "mv1", 2 bridged subifs
```

The config lines that make it work (`configs/dut.cfg`) — without them the
D1 silently drops all BPDUs and the loop would be invisible to STP:

```
set / interface ethernet-1/1 ethernet l2cp-transparency xstp tunnel true
set / interface ethernet-1/2 ethernet l2cp-transparency xstp tunnel true
```

## Run

Requires Docker + [containerlab](https://containerlab.dev). Images are
public, no license needed.

```bash
sudo containerlab deploy -t stp-transparency.clab.yml
```

Hosts come up fully configured (kernel bridges with STP, IPs on `br0`).
Give STP ~30 s to converge, then look at h2's port states
(`3` = forwarding, `4` = blocking):

```bash
docker exec clab-stp-transparency-h2 sh -c 'echo "eth1-viaD1: $(cat /sys/class/net/br0/brif/eth1/state)  eth2-direct: $(cat /sys/class/net/br0/brif/eth2/state)"'
```

```
eth1-viaD1: 4  eth2-direct: 3     <-- leg through the D1 pruned
```

Traffic rides the direct link:

```bash
docker exec clab-stp-transparency-h1 ping -c 3 10.0.0.2
```

BPDUs are being tunneled, not dropped — counters on the D1:

```bash
docker exec clab-stp-transparency-dut sr_cli "info from state system l2cp-transparency l2cp-statistics"
```

## Failover

```bash
docker exec clab-stp-transparency-h2 ip link set eth2 down
```

STP promotes the path through the D1 (~30 s, classic 802.1D timers); the
same ping then works through the mac-vrf. Bring `eth2` back up and the D1
leg gets re-pruned.

## Cleanup

```bash
sudo containerlab destroy -t stp-transparency.clab.yml --cleanup
```

## Notes

* The knob is per **physical port** (covers all its subinterfaces) and is
  an ingress rule — set it on both ports. Default is drop.
* xSTP L2CP tunneling is not supported on 7250 IXR platforms; 7220 IXR-Dx
  is fine — this lab is the proof.
* Tested: SR Linux 26.7.1, `type: ixr-d1`, containerlab 0.77.0.

# Phase 2 Results: Redundancy

Scope: add HQ-DSW2, an EtherChannel between the two distribution switches, a second uplink from HQ-ASW1, per-VLAN load sharing (STP root and HSRP active on the same switch), HSRP with uplink tracking, and failover tests.
Configs: [`configs/phase2/`](../../configs/phase2/) · Design decisions: [docs/design.md](../../docs/design.md#phase-2-redundancy)

## Layout

```
                 HQ-R
         Fa0/0 /      \ Fa1/0
   10.10.255.0/30    10.10.255.4/30
            /            \
       HQ-DSW1 ══Po1══ HQ-DSW2        Po1 = Fa1/14 + Fa1/15 (mode on)
       Fa1/0  \        /  Fa1/0
               \      /
          Fa1/0 HQ-ASW1 Fa1/1
                   |
         FIN · OPS · GUEST · IT
```

| VLAN | STP root (priority 4096) | HSRP active (priority 110) | Backup (STP 8192 / HSRP 100) |
|---|---|---|---|
| 1, 10, 20, 40, 50, 999 | HQ-DSW1 | HQ-DSW1 (10, 20, 40, 50) | HQ-DSW2 |
| 30 | HQ-DSW2 | HQ-DSW2 | HQ-DSW1 |

Gateway addresses: `.1` = HSRP virtual IP, `.2` = HQ-DSW1, `.3` = HQ-DSW2. The active switch tracks its uplink to HQ-R (`track FastEthernet0/0 20`), and both switches preempt.

## Setup checks

| Check | Expected | Result | Evidence |
|---|---|---|---|
| EtherChannel | Po1(SU), both members (P) on both switches | Pass | [01_etherchannel.txt](01_etherchannel.txt) |
| Trunks | Native 999 and the same allowed list on every trunk; ASW1 forwards 1/10/20/40/50/999 on Fa1/0 and 30 on Fa1/1 | Pass | [02_trunk.txt](02_trunk.txt) |
| STP | DSW1 root of VLAN 20, DSW2 root of VLAN 30; ASW1 blocks the other uplink in each | Pass | [03_stp.txt](03_stp.txt) |
| HSRP | Active and standby match the table above; preempt on every group | Pass | [04_hsrp.txt](04_hsrp.txt) |
| Routes | HQ-R reaches `10.10.0.0/20` through both `.2` and `.6` | Pass | [05_routes.txt](05_routes.txt) |
| End to end | Every VPCS gets DHCP, reaches its gateway and other VLANs | Pass | [06_basic_test.txt](06_basic_test.txt) |

## Failover tests

Method: a continuous ping between two VPCS in different VLANs (so traffic crosses the gateway), captured on the source PC's cable. Outage = longest gap between replies minus the normal 1 s interval. During an outage VPCS sends one request every 2 s, so the number of lost pings is about half the outage in seconds.

| # | Failure | How (GNS3) | Ping | Outage | What decided the time | Evidence |
|---|---|---|---|---|---|---|
| 1 | HSRP active fails | Stop node DSW1 | FIN → OPS | ≈ 48 s with HSRP 3/10 s, ≈ 48 s with 1/3 s | STP: Max Age 20 s + forward delay 2 × 15 s | [timer 3/10](07_case1_dsw1_down_timer3-10.pcapng), [timer 1/3](07_case1_dsw1_down_timer1-3.pcapng) |
| 2 | Active's uplink fails | Shut Fa0/0 on DSW1 and HQ-R | FIN → HQ-R loopback | ≈ 2 s (1 ping lost) | HSRP: next hello with the tracked priority | [08_case2](08_case2_uplink_down.pcapng) |
| 3 | One EtherChannel member fails | Shut Fa1/14 on both DSWs | OPS → FIN | 0 pings lost | Po1 stayed up; no STP change | [09_case3](09_case3_etherchannel_member_down.pcapng) |
| 4 | ASW1's forwarding uplink fails | Shut Fa1/0 on ASW1 and DSW1 | FIN → OPS | ≈ 30 s | STP: forward delay 2 × 15 s | [10_case4](10_case4_asw1_uplink_down.pcapng) |
| 5 | DSW1 returns | Start node DSW1 | FIN → OPS | ≈ 28 s (runs 2 and 3); 60 s in run 1, not reproduced | STP root moves back to DSW1; HSRP preempt lost no packets | [run 1](11_case5_dsw1_returns_run1.pcapng), [run 2](11_case5_dsw1_returns_run2.pcapng), [run 3](11_case5_dsw1_returns_run3.pcapng) |

**Conclusion.** HSRP and EtherChannel recovered within 0–2 s. Every long outage (28–48 s) came from 802.1D spanning tree. On real switches, Rapid PVST+ would cut these to a few seconds.

## Observations

**Case 1: the HSRP timer change made no difference.**
- Stopping DSW1 in GNS3 left its neighbours' ports up (ASW1 Fa1/0, DSW2 Po1, HQ-R Fa0/0), so ASW1 had no direct sign that its root bridge was gone. It waited for the stored BPDU to age out (Max Age 20 s), then moved Fa1/1 through listening and learning (2 × 15 s): about 50 s.
- DSW2 became HSRP active within the hold time, but its hellos and the users' traffic could not cross ASW1 Fa1/1 while it was still blocking. In the capture on FIN's cable, no hello from DSW2 (`10.10.0.195`) arrives during the outage; the first one arrives together with the first reply.
- Both runs show the same ≈ 49 s gap (seq 10 → 35 and 11 → 36), even though the hellos in the second capture confirm the 1/3 s timers.

**Case 2: HSRP alone (STP did not change).**

| Frame | From | What |
|---|---|---|
| 43 | DSW1 `.194` | Hello, Active, priority 110 |
| 50 | DSW1 `.194` | Hello, Active, priority 90 (uplink tracked down) |
| 52 | DSW2 `.195` | Coup, 0.08 s after frame 50 |
| 55 | DSW1 `.194` | Hello, Speak |
| 94 | DSW1 `.194` | Hello, Standby, exactly 10.0 s (one hold time) after frame 55 |

Only one ping was lost: DSW2 takes over as soon as it hears a hello with the lower priority, so the outage is at most one hello interval. ASW1 kept forwarding on Fa1/0 because DSW1 was still the STP root, so for a while FIN's traffic went ASW1 → DSW1 → Po1 → DSW2.

**Case 3: EtherChannel hides a member failure from STP.** On DSW1, Po1's path cost rose from 12 to 19 (200 → 100 Mbps) while the topology-change count stayed at 1. No ping was lost.

**Case 4: no Max Age wait when the port really goes down.** Fa1/1 on ASW1 was listening at 6 s and 15 s, learning at 27 s and forwarding at 37 s. The topology-change count went from 1 to 3: once when Fa1/0 stopped forwarding and once when Fa1/1 started. Compared with case 1, the missing 20 s is Max Age, which was not needed because ASW1 saw Fa1/0 go down.

**Case 5: the outage comes from STP, not from HSRP preempt.**
- As soon as DSW1's BPDUs (priority 4096) reached ASW1, ASW1 made Fa1/0 its root port and blocked Fa1/1 at once. DSW1's own ports had just booted and were still listening and learning, so traffic had no path until they forwarded. In every run the outage begins within a second of DSW1's first BPDU on FIN's cable.
- DSW1's Vlan20 SVI came up at about the moment traffic recovered: its gratuitous ARP for `10.10.0.194` appears within about a second of the first reply in all three runs. DSW1 then took back HSRP active with a Coup 5–7 s later (runs 2 and 3) and sent gratuitous ARPs for the virtual IP `10.10.0.193`. No packet was lost at the switchover.
- Run 1 took 60 s instead of 30 s. Runs 2 and 3 both took ≈ 28 s, matching the forward delay. The cause of run 1 was not found; heavy CPU load while DSW1 booted is a guess, not a confirmed cause.

## Problems found

| Problem | Cause | Fix |
|---|---|---|
| DSW2 Vlan30 showed no `P` in `show standby brief` | `standby 30 preempt` was missing; a stray `standby preempt` without a group number had created group 0 | Added `standby 30 preempt`, removed the stray line |
| DSW2 had no `vtp file nvram:vlan.dat` | Missed in the base config | Added it; VLANs now survive a project restart |
| After removing `standby 20 timers` from both switches, both still used 1/3 s | Each switch learned 1/3 s from the other's hellos. `standby 20 timers 3 10` had no effect because IOS does not store default values | Shut down Vlan20 on both switches, then brought DSW1 up first so the group restarted with the defaults |

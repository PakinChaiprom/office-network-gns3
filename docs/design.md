English | [ภาษาไทย](design.th.md)

# Design Decisions

Each decision links to the evidence that backs it. Numbers come from [ip-plan.md](ip-plan.md) and [tests/phase1](../tests/phase1/README.md).

## Phase 1: HQ LAN

### 1. Subnetting

Address space from the brief: `10.10.0.0/16` (private) and `203.0.113.0/29` (public).

**1.1 Three blocks first.** The private range is split into three blocks before any subnet is made: HQ (`10.10.0.0/20`), branch (`10.10.16.0/20`) and infrastructure (`10.10.255.0/24`). This makes the network easier to manage: an address tells you at once which part of the network it belongs to, and each block can be summarized as one route. HQ-R already reaches every HQ subnet with a single static route, `10.10.0.0/20` ([HQ-R config](../configs/phase1/HQ-R.txt)).

**1.2 VLSM sized for 3 years.** Each block is divided per department with VLSM, largest subnet first, sized by the number of hosts expected in 3 years rather than today. Every HQ subnet reserves 3 addresses for gateways (HSRP virtual IP, DSW1, DSW2) and the branch reserves 1; most subnets also reserve 7 more for static devices added later. After allocation every department has more than 10 addresses of headroom, except OPS, which fits its 3-year estimate exactly (3 spare). If OPS grows beyond that, it can move to a /24: HQ has only used `10.10.0.0 – 10.10.1.63` (320 addresses) of its /20 (2^12 = 4,096 addresses).

### 2. VLANs

**2.1 Numbering.** A VLAN number means the same function at every site, at HQ or the branch (for example, 10 = MGMT at both), so there is no confusion during changes and maintenance. Numbers go up in steps of 10, leaving room for related VLANs later (for example, 21 for FIN's IP phones).

**2.2 One VLAN = one subnet = one broadcast domain.** A broadcast in one VLAN never reaches another VLAN without passing through the gateway, so traffic between departments can be controlled with ACLs at one point. In the Phase 1 test, FIN's ARP never reached the OPS port ([04_arp_ops.pcapng](../tests/phase1/04_arp_ops.pcapng)).

**2.3 Inter-VLAN routing on the Layer 3 switch.** On real hardware a Layer 3 switch routes between VLANs in hardware, without relying on the CPU of an external router. In this emulator the benefit shows up as less traffic through the router when there are many users. In the earlier [VLAN lab](https://github.com/PakinChaiprom/cisco-routing-labs/tree/main/vlan-intervlan), one ping through router-on-a-stick put 4 frames on the router link, while with an SVI the router link carried none.

**2.4 Native VLAN 999.** The trunk's native VLAN is one that no access port belongs to (VLAN 999). This blocks double-tagging VLAN hopping, which only works when the attacker sits in the native VLAN.

**2.5 Parking VLAN 998.** Unused ports are shut down and placed in VLAN 998. If one is enabled by mistake, it lands in a VLAN with no hosts and no gateway instead of VLAN 1.

### 3. STP

**3.1 DSW1 is the root.** In Phase 1, DSW1 is the root bridge for every VLAN, with priority set to 4096 by hand. DSW1 holds the gateways, so traffic converges there anyway. Without a set priority, the root is the switch with the lowest MAC address, which could be any switch, such as an access switch, and traffic would then pass through a point we did not choose ([05_stp_dsw1.txt](../tests/phase1/05_stp_dsw1.txt)). In Phase 2 the root role will be split with DSW2.

### 4. DHCP

**4.1 One DHCP server on HQ-R.** All HQ pools live on one router, which is easier to manage and avoids a problem coming in Phase 2. When DSW2 is added, pools on DSW1 would fail together with DSW1; on HQ-R, DHCP keeps working through DSW2 if DSW1 fails.

**4.2 Relay to HQ-R's loopback.** Every SVI that needs DHCP has `ip helper-address`, because a router does not forward broadcasts. The helper points to HQ-R's loopback rather than a physical interface: in Phase 2, DSW2 adds a second path to HQ-R, and an interface address would stop working if that one interface had a problem, even though the other path was still up. The relay was confirmed in the capture: the Discover goes to the loopback, and HQ-R picks the pool from the relay address, giaddr ([02_dora.pcapng](../tests/phase1/02_dora.pcapng)).

**4.3 Exclusions before pools.** In each subnet, the addresses that must not be handed out are excluded before the pool is created, to prevent duplicate addresses. Changing `excluded-address` later does not remove existing bindings: any binding inside a newly excluded range must be cleared with `clear ip dhcp binding`. Both lessons came from a real conflict in Phase 1 ([Problems found](../tests/phase1/README.md#problems-found-and-fixed)).

**4.4 GUEST settings.** GUEST uses an external DNS server, so a later ACL can block guests from all internal addresses with no exceptions. GUEST has a 4-hour lease because guest devices come and go often; a long lease would fill the pool with addresses held by devices that have already left.

## Phase 2: Redundancy

Results and captures: [tests/phase2](../tests/phase2/README.md).

### 5. Redundancy and load sharing

**5.1 Add DSW2.** A second distribution switch makes sure that one failed switch cannot take down the whole HQ network (REQ-04).

**5.2 Split the VLANs between the two switches.** DSW1 handles VLANs 10, 20, 40 and 50 and DSW2 handles VLAN 30. The split follows the number of users (about 109 against 120), so traffic is spread across both switches and both of ASW1's uplinks carry traffic.

**5.3 STP root and HSRP active on the same switch.** For each VLAN, the STP root is also the HSRP active router. If they were on different switches, ASW1 would block its direct uplink to the gateway, and frames would have to detour through the other switch and the port-channel. ASW1's trunk table shows the split working: Fa1/0 forwards VLANs 1, 10, 20, 40, 50 and 999, and Fa1/1 forwards VLAN 30 ([02_trunk.txt](../tests/phase2/02_trunk.txt)).

### 6. HSRP

**6.1 Virtual IP = `.1`.** The virtual IP is the gateway address DHCP already hands out, so no PC and no DHCP pool had to change. `.2` and `.3` are the real SVI addresses of DSW1 and DSW2 in each VLAN.

**6.2 Priority 110/100 and preempt on both switches.** The switch that must take over needs `preempt`: without it, a tracked priority drop on the active switch would never hand over the active role. Because each switch is active for some VLANs and standby for others, preempt is set on every group on both switches.

**6.3 Track the uplink with a decrement of 20.** The active switch runs at 110 and the standby at the default 100. A decrement of 10 would only make them equal, and the tie would be decided by the higher IP address, which is not a design choice. A decrement of 20 drops the active switch to 90, clearly below the standby. When DSW1's uplink failed, DSW2 took over with one ping lost (failover case 2).

**6.4 HSRP timers.** Lowering the timers from 3/10 s to 1/3 s made HSRP switch faster, but when DSW1 was stopped the outage stayed at about 48 s in both runs. In GNS3 a stopped node does not take its neighbours' ports down, so ASW1 had to wait for STP (Max Age plus forward delay) before it could reach DSW2. The STP timers hid the HSRP timers.
Resetting the timers also needed care: after `standby 20 timers` was removed from one switch at a time, both kept 1/3 s, because each learned the timers from the other's hellos, and `standby 20 timers 3 10` had no effect because IOS does not store default values. The fix was to shut down the Vlan20 SVI on both switches, then bring the active switch up first so the group restarted with the defaults.

### 7. EtherChannel between DSW1 and DSW2

**7.1 Two links bundled into one.** Two links protect the DSW1–DSW2 path against a single cable failure, and bundling them stops STP from blocking one of them. In failover case 3, Po1's path cost rose from 12 to 19 (200 → 100 Mbps) when one member went down, but the topology-change count stayed the same, so STP did not recalculate and no ping was lost.

**7.2 `mode on`.** The NM-16ESW offers only `channel-group 1 mode on`, with no LACP. In the feasibility test, shutting a member on only one side lost about half the traffic, because in Dynamips the other side stays up and keeps sending its share into the dead link. On real switches LACP would detect this and remove the member.

### 8. STP

**8.1 Secondary root at priority 8192.** If the primary root fails, the switch that takes over must be the other distribution switch (8192), not ASW1 (default 32768).

**8.2 No PortFast on ASW1's uplinks.** PortFast and BPDU Guard are only on ports that face PCs. With the global BPDU Guard, a PortFast uplink would be err-disabled as soon as it received a BPDU from a DSW. Without the guard, PortFast would let an uplink forward before STP decides which port to block, which could cause a short loop in the ASW1–DSW1–DSW2 triangle.

### 9. Routing and DHCP in Phase 2

**9.1 Two static routes on HQ-R.** HQ-R reaches `10.10.0.0/20` through both `.2` (DSW1) and `.6` (DSW2). The limitation: a static route cannot tell whether its next hop still works if the interface stays up. This is one reason Phase 3 moves to OSPF.

**9.2 DHCP relay on both DSWs.** A DHCP broadcast in a VLAN reaches the SVIs of both switches, so both may relay it to HQ-R. This has not been captured yet.

### 10. What the failover tests showed

| Case | Failure | Outage | What decided the time |
|---|---|---|---|
| 1 | HSRP active fails (stop DSW1) | ≈ 48 s (HSRP 3/10 s and 1/3 s) | STP: Max Age 20 s + forward delay 2 × 15 s |
| 2 | Active's uplink fails | ≈ 2 s (1 ping lost) | HSRP: next hello with the tracked priority |
| 3 | One EtherChannel member fails | 0 pings lost | Po1 stayed up; no STP change |
| 4 | ASW1's forwarding uplink fails | ≈ 30 s | STP: forward delay 2 × 15 s |
| 5 | DSW1 returns | ≈ 28 s (2 of 3 runs) | STP root moves back; HSRP preempt lost no packets |

HSRP and EtherChannel recovered within 0–2 s. The long outages (28–48 s) all came from 802.1D spanning tree. On real switches, Rapid PVST+ would shorten them to a few seconds, and LACP would protect the EtherChannel against one-sided failures.

## Later phases (to be written)

- Why the branch gets its own DHCP pool (Phase 3)
- Why OSPF instead of static routes or RIP (Phase 3)
- Why the ACLs sit where they do, and why on both DSWs (Phase 4)
- What else would change on real hardware (separate firewall, ...)

# Platform Limitations (NM-16ESW on Dynamips)

The switches are c3745 routers with an NM-16ESW EtherSwitch module (IOS 12.4). They behave differently from a Catalyst switch in the ways below.

| Limitation | Effect on the design | Workaround |
|---|---|---|
| VLANs are lost when the project is closed: they live in `vlan.dat` in flash, which is not kept | Trunks come up but no VLAN traffic passes after reopening | `vtp file nvram:vlan.dat` in global config, then in GNS3 uncheck "Automatically delete NVRAM and disk files" (node → Configure → Memories and disks). Tested on HQ-ASW1: VLANs and port assignments survived a close and reopen. Fallback: paste [`configs/vlan_database.txt`](../configs/vlan_database.txt) |
| VLANs are created only in `vlan database` mode | VLAN setup is not part of `show running-config` | Keep the VLAN commands in `configs/vlan_database.txt` |
| `show vlan brief` returns `% Ambiguous command` | – | Use `show vlan-switch brief` (and `show mac-address-table` instead of `show mac address-table`) |
| The trunk allowed list must include VLAN 1 and 1002–1005 | Cannot prune VLAN 1 from the trunk | `switchport trunk allowed vlan 1,10,20,30,40,50,999,1002-1005` |
| No DTP: trunks show mode `on` with negotiation disabled | Switch-spoofing attacks cannot be tested in this lab | – |
| STP is per-VLAN 802.1D (not Rapid PVST+), and each VLAN uses its own bridge MAC | Measured in Phase 2: 30 s when an uplink goes down, about 48 s when a neighbour fails silently | Recorded as the main cause of long outages; real switches would run Rapid PVST+ |
| The c3745 is a router, so `ip routing` is on by default | `ip default-gateway` only takes effect after `no ip routing` | `no ip routing` on HQ-ASW1 (Layer 2 only) |
| Onboard Fa0/0 on the c3745 came up half duplex | `%CDP-4-DUPLEX_MISMATCH` against HQ-R | `speed 100` and full duplex on both ends |
| The GNS3 default config includes `no cdp log mismatch duplex` | Duplex mismatches are not logged on the c3745 side | Check duplex with `show interfaces`, not only the logs |
| EtherChannel supports only `channel-group N mode on`; no LACP or PAgP (`mode ?` lists only `on`) | No negotiation, so a member that fails on one side is not detected | Shut members on both sides when testing; real switches would use LACP |
| Shutting a port on one side, deleting a link, or stopping a node does not bring the neighbour's port down | Failures look silent: STP waits for Max Age, HSRP waits for the hold time, static routes stay; with `mode on`, about half the EtherChannel traffic was lost when one member was shut on one side only | Shut both ends to simulate a cable cut; check whether the neighbour's port went down in every failover test |
| BPDU Guard exists only as the global `spanning-tree portfast bpduguard` (no per-interface command), and `show spanning-tree` does not show whether it is active | Guard applies to every PortFast port | Keep PortFast only on PC-facing ports; check with `show running-config` |
| During a topology change, `show spanning-tree` still shows `aging 300` instead of the 15 s that 802.1D uses | Not confirmed whether MAC entries actually age out faster | Not tested further |

English | [ภาษาไทย](README.th.md)

# Office Network in GNS3: HQ + Branch

> Work in progress. Phases 1–2 are done; Phase 3 (WAN and internet) is next.

Two-site office network designed and built in GNS3 from a written client brief.
Full brief: [docs/requirements.pdf](docs/requirements.pdf) · IP plan: [docs/ip-plan.md](docs/ip-plan.md)

## Progress

| Phase | Scope | Status |
|---|---|---|
| 1 | HQ LAN: VLSM, VLANs, trunks, STP, inter-VLAN routing, DHCP | [Done](tests/phase1/README.md) |
| 2 | Resilience: DSW2, EtherChannel, HSRP, failover tests | [Done](tests/phase2/README.md) |
| 3 | WAN and internet: OSPF, branch, NAT/PAT | Not started |
| 4 | Security: ACLs, SSH, NTP, syslog | Not started |
| 5 | Troubleshooting tickets T1–T8 | Not started |

## Key results

- HQ LAN: 7 of 7 acceptance tests pass (VLANs, trunks, STP root, inter-VLAN routing, DHCP relay).
- Failover (Phase 2): HSRP and EtherChannel recovered within 0–2 s; outages of 28–48 s all came from 802.1D spanning tree, which real switches would replace with Rapid PVST+.

## Repository layout

```
docs/             requirements, design decisions, IP plan, platform limitations
configs/          VLAN setup and running-configs per phase (no passwords)
tests/            show outputs, pcaps and results summary per phase
troubleshooting/  one file per ticket
```

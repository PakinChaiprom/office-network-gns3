[English](README.md) | ภาษาไทย

# ออกแบบเครือข่ายสำนักงานใน GNS3: HQ + สาขา

> กำลังทำ: Phase 1–2 เสร็จแล้ว ต่อไปคือ Phase 3 (WAN และอินเทอร์เน็ต)

ออกแบบและสร้างเครือข่ายสองสาขาใน GNS3 ตามโจทย์ที่เขียนเป็นเอกสาร
โจทย์ฉบับเต็ม: [docs/requirements.pdf](docs/requirements.pdf) · IP plan: [docs/ip-plan.md](docs/ip-plan.md)

## ความคืบหน้า

| Phase | ขอบเขต | สถานะ |
|---|---|---|
| 1 | LAN สำนักงานใหญ่: VLSM, VLAN, trunk, STP, inter-VLAN routing, DHCP | [เสร็จ](tests/phase1/README.md) |
| 2 | ความทนทาน: DSW2, EtherChannel, HSRP, ทดสอบ failover | [เสร็จ](tests/phase2/README.md) |
| 3 | WAN และอินเทอร์เน็ต: OSPF, สาขา, NAT/PAT | ยังไม่เริ่ม |
| 4 | ความปลอดภัย: ACL, SSH, NTP, syslog | ยังไม่เริ่ม |
| 5 | Ticket ฝึกแก้ปัญหา T1–T8 | ยังไม่เริ่ม |

## ผลที่สำคัญ

- LAN สำนักงานใหญ่: ผ่านการตรวจรับครบ 7 ข้อ (VLAN, trunk, STP root, inter-VLAN routing, DHCP relay)
- Failover (Phase 2): HSRP และ EtherChannel สลับได้ภายใน 0–2 วินาที ส่วนที่ระบบหยุด 28–48 วินาทีมาจาก STP 802.1D ทั้งหมด ซึ่งบนอุปกรณ์จริงจะใช้ Rapid PVST+ แทน

## โครงสร้าง repository

```
docs/             โจทย์, เหตุผลการออกแบบ, IP plan, ข้อจำกัดของ emulator
configs/          คำสั่งสร้าง VLAN และ running-config ของแต่ละ phase (ไม่มีรหัสผ่าน)
tests/            output, pcap และสรุปผลตรวจรับของแต่ละ phase
troubleshooting/  หนึ่งไฟล์ต่อหนึ่ง ticket
```

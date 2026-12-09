[English](design.md) | ภาษาไทย

# เหตุผลการออกแบบ

ทุกข้อมีลิงก์ไปที่หลักฐาน ตัวเลขมาจาก [ip-plan.md](ip-plan.md) และ [tests/phase1](../tests/phase1/README.md)

## Phase 1: LAN สำนักงานใหญ่

### 1. การแบ่ง Subnet

จาก private IP ที่ได้รับมาคือ `10.10.0.0/16` และ public IP คือ `203.0.113.0/29`

**1.1** เริ่มต้นได้ทำการแบ่ง private IP เป็น 3 block คือ HQ (`10.10.0.0/20`), BR (`10.10.16.0/20`) และ Infrastructure (`10.10.255.0/24`) เหตุผลที่แบ่งเป็น 3 block ใหญ่ก่อนเพื่อให้จัดการได้ง่าย เช่น ดู IP แล้วรู้ทันทีว่าอยู่ส่วนไหน และสามารถสรุป route ของแต่ละ block ได้ (HQ-R ใช้ static route เดียวคือ `10.10.0.0/20` ไปหาทุก subnet ของ HQ: [config HQ-R](../configs/phase1/HQ-R.txt))

**1.2** จากนั้นทำการแบ่ง IP ของ block หลักเป็น subnet ย่อยตามแต่ละแผนก โดยทำแบบ VLSM เริ่มจากแผนกที่ต้องการ IP เยอะที่สุดก่อน และที่สำคัญต้องดูที่การคาดการณ์จำนวน IP ที่ต้องใช้ในอนาคต ไม่ใช่ความต้องการปัจจุบัน และเผื่อ IP ว่างแต่ละตำแหน่งไว้สำหรับ gateway HQ 3 IP, BR 1 IP ตามจำนวนอุปกรณ์ และอีก 7 IP สำหรับอุปกรณ์ต่าง ๆ ในอนาคต หลังจากแบ่งเสร็จแต่ละแผนกจะเหลือที่เผื่อขยาย > 10 ยกเว้น OPS ที่พอดีกับจำนวนที่คาดไว้ (เหลือ 3) เมื่อจำนวนเกินที่คาดไว้ในอนาคตจะทำการขยายเป็น /24 ได้ เพราะ IP ของ HQ ใช้ไปแค่ `10.10.0.0 – 10.10.1.63` (320 IP) จาก /20 ที่มีทั้งหมด 2^12 = 4,096 IP

### 2. VLAN

**2.1** การตั้ง VLAN จะตั้งโดยเลขเดียวกันหมายถึงหน้าที่เดียวกันทุกส่วน ไม่ว่าจะอยู่ที่ HQ หรือ BR (เช่น 10 = MGMT ทั้งสองที่) ทำให้ไม่เกิดความสับสนเวลาแก้ไข/บำรุงรักษา และจะตั้งเลข VLAN โดยเว้นทีละ 10 เพื่อเหลือที่ให้ VLAN ที่จะเกี่ยวข้องกับ VLAN นั้น ๆ ในอนาคต

**2.2** ยึดไว้เสมอว่า 1 VLAN = 1 Subnet = 1 broadcast domain เพื่อความสะอาดและปลอดภัยของข้อมูล เช่น broadcast ของ VLAN หนึ่งจะไม่ไปที่ VLAN อื่นโดยไม่ผ่าน gateway ทำให้สามารถตั้ง ACL ไว้ที่จุดเดียวได้ (ผลทดสอบ: ARP ของ FIN ไม่ไปถึง port ของ OPS: [04_arp_ops.pcapng](../tests/phase1/04_arp_ops.pcapng))

**2.3** ทำ inter-VLAN routing ที่ L3 switch เพื่อให้สามารถส่งข้อมูลระหว่าง VLAN ด้วย hardware ไม่จำเป็นต้องพึ่งพา CPU ของ router ภายนอก สำหรับ emulator การใช้ L3 switch ในการทำ inter-VLAN routing ช่วยลดปริมาณ traffic ที่ผ่าน router เมื่อมีผู้ใช้เยอะ (ใน [lab VLAN](https://github.com/PakinChaiprom/cisco-routing-labs/tree/main/vlan-intervlan) แบบ router-on-a-stick ping 1 ครั้งมี 4 frame บนสายไป router ส่วนแบบ SVI ไม่มีเลย)

**2.4** ตั้ง native VLAN ให้เป็น VLAN ที่ไม่มี access port ไหนเข้าได้บนสาย trunk ในที่นี้ใช้ VLAN 999 เพื่อกันการทำ VLAN hopping แบบ double tagging

**2.5** ตั้ง VLAN ไว้สำหรับ interface ที่ไม่มีการใช้งาน เพื่อถึงแม้ port ถูกเปิดใช้งานโดยไม่ตั้งใจ ก็จะอยู่ใน VLAN ที่ไม่มีการใช้งาน และไม่ตกไปที่ VLAN 1 ในที่นี้ใช้ VLAN 998

### 3. STP

**3.1** ใน Phase 1 ตั้งให้ DSW1 เป็น root สำหรับทุก VLAN โดยการ set priority เป็น 4096 เพราะ DSW1 เป็นที่อยู่ของ gateway ถ้าไม่ set priority root จะถูกเลือกจาก MAC address ที่ต่ำที่สุด ซึ่งอาจเป็น switch ตัวไหนก็ได้ เช่น access switch ทำให้ traffic ไปผ่านจุดที่เราไม่ต้องการ ([05_stp_dsw1.txt](../tests/phase1/05_stp_dsw1.txt)) ใน Phase 2 จะแบ่งหน้าที่ root กับ DSW2

### 4. DHCP

**4.1** เลือกวาง DHCP pool ไว้ที่ router เดียวทำให้จัดการได้ง่าย และกันปัญหาที่อาจเกิดขึ้น เช่น ใน Phase 2 เมื่อมีการต่อ DSW2 เข้ามาเพิ่ม ถ้าวาง DHCP ไว้ที่ DSW1 ถ้า DSW1 ล่ม DHCP จะล่มไปด้วย แต่ถ้าวางที่ router หลัก ถึง DSW1 ล่มก็ยังมี DSW2 ในการส่งต่อข้อมูล

**4.2** มี helper-address ชี้ไปที่ loopback ของ DHCP server บนทุก SVI ที่ต้องการ DHCP เนื่องจาก router ไม่ forward broadcast packet เหตุผลที่ helper-address ชี้ไปที่ loopback เพราะถ้าชี้ไปที่ interface ของ server ใน Phase 2 จะมีการต่อ DSW2 เข้ามาเพิ่ม และถ้าใช้ interface เดียวในการส่งข้อมูล ถ้ามีปัญหาที่ interface นั้นจะไม่สามารถไปใช้ทางสำรองที่เหลืออยู่ได้ ([02_dora.pcapng](../tests/phase1/02_dora.pcapng))

**4.3** ก่อนการสร้าง pool IP ของแต่ละแผนกต้อง exclude IP ที่ไม่ต้องการให้แจกจ่ายของ subnet นั้น ๆ ก่อน เพื่อกันการใช้ IP ซ้ำกัน และการแก้ excluded-address ภายหลังจะไม่ลบ binding ที่มีอยู่แล้ว binding ที่อยู่ในช่วงที่เพิ่ง exclude ต้องลบออกด้วย `clear ip dhcp binding` ([ปัญหาที่เจอใน Phase 1](../tests/phase1/README.md#problems-found-and-fixed))

**4.4** Guest ใช้ DNS ภายนอก เพื่อให้สามารถเขียน ACL block ได้ทั้งหมดในอนาคต และใช้ lease 4 ชม. เพราะ Guest มีการเข้าออกบ่อย เพื่อกันปัญหา IP หมด pool เนื่องจากมีการเข้าใช้งานค้างในระบบ

## Phase 2: ความทนทาน

ผลทดสอบและ capture: [tests/phase2](../tests/phase2/README.md)

### 5. Redundancy และการแบ่งงาน

**5.1** เพิ่ม DSW2 เพื่อให้แน่ใจว่าถ้า DSW ตัวใดตัวหนึ่งเสีย เครือข่าย HQ จะไม่ล่มทั้งหมด (REQ-04)

**5.2** แบ่ง VLAN ให้ DSW ทั้งสองตัว: DSW1 รับ VLAN 10, 20, 40, 50 และ DSW2 รับ VLAN 30 แบ่งตามจำนวนผู้ใช้รวมของแต่ละกลุ่ม (ประมาณ 109 กับ 120) เพื่อกระจาย traffic ไปทั้งสองตัว และให้ uplink ทั้งสองเส้นของ ASW1 ได้ใช้งาน

**5.3** ออกแบบให้ STP root และ HSRP active ของแต่ละ VLAN อยู่ที่ switch ตัวเดียวกัน ถ้าไม่ตรงกัน ASW1 จะ block uplink ที่ต่อตรงไปหา gateway แล้ว frame ต้องอ้อมผ่าน switch อีกตัวและ port-channel ([02_trunk.txt](../tests/phase2/02_trunk.txt): Fa1/0 forward VLAN 1, 10, 20, 40, 50, 999 และ Fa1/1 forward VLAN 30)

### 6. HSRP

**6.1** VIP = `.1` ตรงกับ gateway ที่ DHCP แจกอยู่แล้ว ไม่ต้องแก้ PC และ pool ส่วน `.2`/`.3` เป็น IP จริงของ DSW1/DSW2 ในแต่ละ VLAN

**6.2** Priority 110/100 และเปิด preempt บนทั้งสองตัว ตัวที่ต้องขึ้นมาแทนต้องมี preempt ถ้าไม่มี ต่อให้ track ลด priority ของตัว active ลงแล้ว ตัวสำรองก็จะไม่ขึ้นมาแทน และเพราะแต่ละตัวเป็น active ของบาง VLAN และเป็นสำรองของ VLAN อื่น จึงตั้ง preempt ทุก group บนทั้งสองตัว

**6.3** Track uplink แล้วลด priority ทีละ 20 เพราะตัว active ใช้ 110 และตัวสำรองใช้ค่าเริ่มต้น 100 ถ้าลดแค่ 10 จะเท่ากัน แล้วต้องตัดสินด้วย IP ที่สูงกว่า ซึ่งไม่ใช่สิ่งที่ต้องการ ลด 20 ทำให้เหลือ 90 ซึ่งต่ำกว่าตัวสำรองชัดเจน (กรณี 2: uplink ของ DSW1 ขาด DSW2 ขึ้นแทนโดยเสีย ping แค่ 1 ตัว)

**6.4** Timer: ลด timer จาก 3/10 เป็น 1/3 วินาทีทำให้ HSRP สลับเร็วขึ้น แต่ตอน Stop DSW1 ระบบยังหยุดประมาณ 48 วินาทีทั้งสองรอบ ใน simulator เมื่อ node ดับ port ที่ต่ออยู่ไม่ down ไปด้วย ASW1 จึงต้องรอ STP (Max Age + forward delay) ก่อนจะไปถึง DSW2 ได้ timer ของ STP จึงบังผลของ timer ของ HSRP ไว้
อีกปัญหาที่เจอตอนคืนค่า timer: ลบ `standby 20 timers` ทีละตัว แล้วทั้งสองตัวยังใช้ 1/3 ต่อ เพราะแต่ละตัวเรียนรู้ค่าจาก hello ของอีกตัว และตั้ง `standby 20 timers 3 10` ก็ไม่ได้ผล เพราะ IOS ไม่บันทึกค่าเริ่มต้น วิธีแก้คือ shutdown SVI Vlan20 ของทั้งสองตัว แล้วเปิดตัว active ก่อน ให้ group เริ่มใหม่ด้วยค่าเริ่มต้น

### 7. EtherChannel ระหว่าง DSW1–DSW2

**7.1** ใช้สาย 2 เส้น เพื่อไม่ให้สายเส้นเดียวขาดแล้วทางระหว่าง DSW ขาดไปด้วย และรวมเป็น EtherChannel เพื่อไม่ให้ STP block เส้นใดเส้นหนึ่ง (กรณี 3: สมาชิกขาด 1 เส้น path cost ของ Po1 เปลี่ยนจาก 12 เป็น 19 หรือ bandwidth 200 → 100 Mbps แต่จำนวน topology change เท่าเดิม STP ไม่คำนวณใหม่ และไม่เสีย ping เลย)

**7.2** ใช้ `mode on` เพราะ NM-16ESW ไม่มี LACP จากการทดสอบก่อนเริ่ม Phase 2 ถ้าปิด port ฝั่งเดียว traffic จะหายประมาณ 50% เพราะใน Dynamips อีกฝั่งยัง up อยู่และยังส่ง traffic ส่วนหนึ่งลงเส้นที่ใช้ไม่ได้ ถ้าเป็นอุปกรณ์จริงจะใช้ LACP

### 8. STP

**8.1** Root สำรอง priority 8192 ถ้า root หลักเสีย ตัวที่ขึ้นแทนต้องเป็น DSW อีกตัว (8192) ไม่ใช่ ASW1 (ค่าเริ่มต้น 32768)

**8.2** Uplink ของ ASW1 (สายที่ต่อไปหา distribution switch) ไม่เปิด PortFast เปิด PortFast และ BPDU Guard เฉพาะ port ที่ต่อ PC ถ้าเปิด PortFast บน uplink BPDU Guard แบบ global จะปิด port นั้นทันทีที่ได้รับ BPDU จาก DSW และถ้าไม่มี guard PortFast จะทำให้ uplink forward ก่อนที่ STP จะตัดสินว่าต้อง block port ไหน ซึ่งอาจเกิด loop ช่วงสั้น ๆ ในสามเหลี่ยม ASW1–DSW1–DSW2

### 9. Routing และ DHCP ใน Phase 2

**9.1** HQ-R มี static route ไป `10.10.0.0/20` สองเส้น ผ่าน `.2` (DSW1) และ `.6` (DSW2) ข้อจำกัดคือ static route ไม่รู้ว่า next hop ยังใช้ได้หรือไม่ถ้า interface ยังไม่ down เป็นเหตุผลหนึ่งที่ Phase 3 จะใช้ OSPF

**9.2** DHCP relay บน DSW ทั้งสองตัว broadcast ของ DHCP ใน VLAN หนึ่งไปถึง SVI ของทั้งสองตัว จึงอาจ relay ไปหา HQ-R สองชุด (ยังไม่ได้ capture ยืนยัน)

### 10. ข้อสรุปจากการทดสอบ failover

| กรณี | สิ่งที่เสีย | เวลาที่ระบบหยุด | สิ่งที่กำหนดเวลา |
|---|---|---|---|
| 1 | HSRP active ดับ (Stop DSW1) | ≈ 48 วินาที (HSRP 3/10 และ 1/3) | STP: Max Age 20 + forward delay 2 × 15 วินาที |
| 2 | Uplink ของตัว active ขาด | ≈ 2 วินาที (เสีย ping 1 ตัว) | HSRP: hello รอบถัดไปที่ priority ลดแล้ว |
| 3 | สมาชิก EtherChannel ขาด 1 เส้น | ไม่เสีย ping | Po1 ยัง up STP ไม่เปลี่ยน |
| 4 | Uplink ที่ forward ของ ASW1 ขาด | ≈ 30 วินาที | STP: forward delay 2 × 15 วินาที |
| 5 | DSW1 กลับมา | ≈ 28 วินาที (2 ใน 3 รอบ) | STP root ย้ายกลับ ตอน HSRP preempt ไม่เสีย packet |

HSRP และ EtherChannel สลับได้ภายใน 0–2 วินาที ส่วนที่หยุดนาน (28–48 วินาที) มาจาก STP 802.1D ทั้งหมด ถ้าเป็นอุปกรณ์จริงจะใช้ Rapid PVST+ เพื่อลดเวลาส่วนนี้เหลือไม่กี่วินาที และใช้ LACP เพื่อป้องกันกรณีที่สมาชิกของ EtherChannel เสียฝั่งเดียว

## Phase ต่อไป (ยังไม่ได้เขียน)

- ทำไมสาขามี DHCP pool ของตัวเอง (Phase 3)
- ทำไมใช้ OSPF ไม่ใช้ static route หรือ RIP (Phase 3)
- ทำไมวาง ACL ตรงนั้น และทำไมต้องมีบน DSW ทั้งสองตัว (Phase 4)
- ถ้าใช้อุปกรณ์จริงจะเปลี่ยนอะไรอีก (firewall แยก ฯลฯ)

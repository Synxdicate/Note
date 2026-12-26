---
updated: 2024-08-17
tags:
  - programming
---
2024-07-02

# Computer Architecture

โครงสร้างของระบบคอมพิวเตอร์ที่โปรเกรมเมอร์มองเห็นตัวเครื่อง เช่น ชุดคำสั่ง จำนวนของบิตที่ใช้ในการเก็บข้อมูลแต่ละประเภท กลไกในการรับส่งข้อมูล I/O ประกอบไปด้วย ตัวอย่างเช่น สถาปัตยกรรม Z80 จะไม่มีชุดคำสั่งจัดการเลขทศนิยม แต่สถาปัตยกรรม 80x86 มีให้ใช้
ถูกต้อง ประกอบไปด้วย
- รีจิสเตอร์ // หน่วยความจำใน CPU
- หน่วยความจํา (RAM)
- ชุดคําสั่ง (Instruction Set) ฯลฯ

- User Level : เป็นระดับที่ผู้ใช้งาน interact กับ computer
- High Level Language : ระดับ Programmer ใช้ compiler ทำการแปลภาษาระดับสูงไปเป็น machine code 
- Machine Code : ใช้ Binary Code เช่น 11101 แทนการบวก
- Hardware Control : ระดับของสัญญาณควบคุมที่มีผลต่อการส่งข้อมูลระหว่าง Registers
	- Microprogram เป็นภาษาระดับต่ำใช้ควบคุม hardware
- Functional Unit Level : ส่งข้อมูลระหว่าง Registers ที่หน่วยควบคุมย้ายเข้าออกจากหน่วยฟังชั่่น เช่น การบวก ลบ คูณ หาร รวมถึง register ภายใน CPU ALU และหน่วยความจำของเครื่อง
- Logic gate : ระดับ Hardware อาศัยสัญญาณนาฬิกา กระแสไฟฟ้า ความต้านทาน
## Memory
ความจำคือที่เก็บของข้อมูลแบบชั่วคราว (temporary)
1. Cache
2. Random Access Memory (RAM)
เนื้อหาเพิ่มเติม 001.Memory Fundamentals

### Cache

| level    |     |
| -------- | --- |
| L1 cache |     |
| L2 cache |     |
| L3 cache |     |
### RAM
ใหญ่กว่า cache

| Segment |     |
| ------- | --- |
| Stack   |     |
| Heap    |     |
| Data    |     |
| Text    |     |

## IO/Storage

## Instruction Set Architecture
- ตระกูล processor ที่สามารถรันไบนารีโค้ดเดียวกันถือเป็นสถาปัตยกรรมตัวเดียวกัน
- แต่บางครั้ง processor คนละตระกูลสามารถที่จะรันคำสั่งเดียวกันได้ เช่น IBM, Intel และ SUN สามารถ execute คำสั่งที่มาจากสถาปัตยกรรมที่หลากหลายได้

# Computer Organization
...
## Bus
กลุ่มของสายไฟที่ใช้ติดต่อระหว่างส่วนต่าง ๆ ของคอมพิวเตอร์ โดยจะมี 3 หน่วย
- Data Bus
- Address Bus
- Control Bus
# ref
<a href="https://www.youtube.com/watch?v=HxL3Uxib_Dw&list=PL7fB6_3v0nhx5vxUxCt-8aRB-0g__Cobl"># วิชา Com Org. - Ep1 : สถาปัตยกรรมคอมพิวเตอร์พื้นฐาน - อ.เอิญ สุริยะฉาย (KMUTNB)</a>
<a href="https://gojiraxnitrogen.medium.com/computer-architecture-and-organization-%E0%B8%AA%E0%B8%A3%E0%B8%B8%E0%B8%9B%E0%B8%84%E0%B9%88%E0%B8%94%E0%B9%86-626945eef84e"># Computer Architecture and Organization สรุปค่ดๆ</a>

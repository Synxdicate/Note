---
updated: 2024-07-01
tags:
  - security
---
2024-07-01

**วิศวกรรมผันกลับ** (reverse engineering) คือการวิเคราะห์เพื่อเข้าใจโครงสร้างการทำงานภายใน การออกแบบ คล้ายๆกับเราถอดประกอบอุปกรณ์ว่ามันทำงานยังไง
## X86 architecture
ตระกูลภาษา assembly ที่เข้ากันได้แบบย้อนหลัง(backward-compatible) ซึ่งให้ความเข้ากันได้ไปจนถึง microprocessor รุ่น Intel 8086 ภาษา assembly x86 ใช้เพื่อสร้าง object code สำหรับ processor 
ซีรีย์นั้น และใช้ mnemonic เพื่อแสดงคำสั่งที่ CPU ให้รันตามคำสั่งได้

x86 assembly จะมี 2 ไวยากรณ์ที่ใช้บ่อย : 
- Intel syntax ใช้ใน MS-DOS และ Windows
- AT&T ใช้กับ Unix โดยจะมีรูปแบบ `source, destination`
ความแตกต่างระหว่างสองไวยากรณ์นี้คือการจัดวางของตัวแปรและตำแหน่งของคำสั่ง เช่น คำสั่ง add ใน intel จะเป็น `add destination, source` ในขณะที่ AT&T จะเป็น `add source, destination`

## Bytes, Words, Double Word, Quad word
memory จะวัดเป็น bytes ซึ่ง 1 bytes เท่ากับ 8 bit. 2 bytes คือ 1 คำ และ 2 คำจะเรียกว่า double word. quad word คือ 8 bytes (64-bit)

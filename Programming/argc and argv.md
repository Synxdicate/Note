---
updated: 2024-11-23
tags:
  - programming
---
2024-07-01

ทั้ง `argc` และ `argv` เป็น argument ที่ส่งไปยัง `main()`
`argc` (ARGument Count) คือ จำนวนข้อมูลที่ถูกนำเข้าจาก command-line ซึ่งโดยปกติแล้ว ขนาดของ `argc` จะเริ่มต้นด้วย 1 เสมอคือ ชื่อของโปรแกรม (ถ้ามีการใส่ Argument เพิ่มก็บวกเพิ่มตามข้อมูลที่ใส่มา)

`argv` (ARGument Vector) คือ Array ที่เก็บข้อมูลตัวอักษรที่นำเข้าจาก command-line มีขนาดเท่ากับ `argc` ซึ่งที่ตำแหน่งแรก (0) จะเก็บชื่อของโปรแกรมไว้เสมอ (ถ้ามีการใส่ค่ามาผ่าน command-line ตำแหน่งถัด ๆ ไปก็คือตัวข้อมูลนั้น ๆ)

---
**Reference**

https://www.ibm.com/docs/de/i/7.4?topic=functions-main-function

https://stackoverflow.com/questions/3024197/what-does-int-argc-char-argv-mean

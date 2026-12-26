---
updated: 2024-08-17
tags:
  - networking
---
2024-07-02

เป็นตัวกลางระหว่าง client และ server แทนที่เราจะยิง request ตรงเข้า server เราจะเอา request ส่งไปหา proxy server จากนั้นนำไป process แล้ว result ออกมา

## ประเภท
1. **Transparent proxy** ไม่จำเป็นต้องติดตั้งปรับแต่งใดๆบนเครื่อง client มันจะทำงานอัตโนมัติโดยการส่งทุกค่าผ่านทาง port 80 ไปยัง proxy
2. **Anonymous proxy** จะไม่ส่งค่าต่างๆที่เป็นการยืนยันตัวตนของ client ไปยัง server ทำให้ server จะไม่เห็น [[IP address]]
3. **Highly Anonymous proxy** เหมือนกับข้อ 2 แต่จะไม่รู้ว่าใช้ proxy อยู่
4. **Public Proxy** สาธารณะใช้กันแพร่หลาย
## แบบ
1. Forward proxy เป็นตัวกลางในการสื่อสาร 
2. Reverse proxy รอรับ request จาก internet แล้ว forward เข้าไปยัง network ภายใน (intranet) นั้นทำให้ ระบบภายนอกไม่สามารถ connect เข้ามายังระบบภายในตรงๆได้ ถือเป็นการป้องกันการโจมตีจากภายนอกได้ด้วย

## ref
https://www.youtube.com/watch?v=SgeZxlNtsM0

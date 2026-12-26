---
updated: 2024-10-28
tags:
  - networking
---
2024-07-01

เวลาคอมพิวเตอร์คุยกัน ปกติเราจะคุ้นกับ IP address ที่เหมือนเป็นที่อยู่ของอุปกรณ์ ถ้าเปรียบ IP address เป็นบ้าน. Port ก็น่าจะเป็นห้องต่างๆในบ้าน เช่น ห้องนั่งเล่น

โดยปกติคอมพิวเตอร์เราจะรันหลายๆโปรแกรมเช่นถ้าเราจะรัน Web server และ Email Server เอาไว้ แต่ไม่มี port. ถ้าเครื่องอื่นๆต้องการเข้าถึง Web Server จะทำยังไงได้ล่ะ
139 : NetBIOS(_Network Basic Input Output System_) ให้อุปกรณ์สามารถสื่อสารภายใน LAN ได้. แอพพลิเคชั่นรันบน NetBIOS. ในทางเทคนิค port นี้จะเรียกว่า "NBT over TCP-IP"
พอร์ตนี้ไว้สำหรับแชร์ไฟล์และ printer 

445 : 'SMB over IP' SMB= server message block ถ้าในภาษาโมเดิร์นจะเรียกว่า  **Common Internet File System** โปรโตคอลที่ใช้สื่อสารระหว่าง client-server ใช้ในการแชร์การเข้าถึงไฟล์ เครื่องปริ้น พอร์ตซีเรียล
1880 : node-red

| Port | Service |
| ---- | ------- |
| 21   | ftp     |
| 22   | ssh     |
| 23   | telnet  |
| 25   | smtp    |
| 80   | http    |

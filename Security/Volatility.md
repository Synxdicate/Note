---
updated: 2024-12-08
tags:
  - security
---
2024-07-02

tool open-source memory forensics framework สำหรับ incident response และ malware analysis
ถ้าเจอไฟล์ .[[ELF]] ->
## Identification
```
vol.py -f [file] imageinfo
```
`imageinfo` สรุป mem ให้ข้อมูลอย่าง identify OS, service pack, hardware architecture(32|64 bit) แต่ยังมีข้อมูลอื่นๆเช่น DTB address และเวลาที่รวบรวมตัวอย่าง
```
vol.py -f [file] --profile=[profile] kdbgscan
```
## Command line
```
vol.py -f [file] --profile=[profile] {cmdline or consoles}
```

---
**Reference**
https://blog.onfvp.com/post/volatility-cheatsheet/

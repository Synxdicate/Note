---
updated: 2024-11-23
tags:
  - programming
---
2024-10-28

# Quick note
`-w` skip warning
`-S` assembly
`-fno-stack-protector` ปิด stack smashing detect
`-m32` 32-bit
`-O0`
- `O` optimization level
- `0` no optimization

# gcc
https://gcc.gnu.org/
### [Warning Messages and Error Messages](https://gcc.gnu.org/onlinedocs/gcc/Warnings-and-Errors.html#Warning-Messages-and-Error-Messages)
จะมี 2 แบบ 
1. **Error** จะแจ้งว่าโค้ดอ่านไม่ออก ให้ไปแก้โค้ดใหม่
2. **Warning** จะแจ้งว่าโค้ดมีปัญหาแต่หยวน ๆ กันได้ แต่ไปแก้โค้ดดีกว่า
o

# g++
`-fstack-protector-all` segfault จะแจ้งว่ามีไรแปก ๆ อยู่

---
updated: 2024-11-16
tags:
  - security
---
```
r2 -d -A <file>
```
`-d` debug mode
`-A` analyze all

```
s main; pdf
```
`s` - seek function 
`pdf` - Print Disassembly Function
```
db <address>
```
`db` - debug breakpoint
`dc` - debug continue

`pxw` print hexdump

`aa` analysize all
`afl` **A**nalyse **F**unctions **L**ist

`wopO <address>` find offset
## rabin2
`rabin2 -I <binary>` ข้อมูลของ binary เช่น arch, canary, nx, pic

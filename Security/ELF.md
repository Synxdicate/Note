---
updated: 2024-11-11
tags:
  - security
---
2024-07-01

**Executable and Linkable Format** เป็นรูปแบบที่ใช้เก็บ binaries, libraries และ core dump บนดิสใน linux

```
            +-------------------+
            | ELF header        |---+
+---------> +-------------------+   | e_shoff
|           |                   |<--+
| Section   | Section header 0  |
|           |                   |---+ sh_offset
| Header    +-------------------+   |
|           | Section header 1  |---|--+ sh_offset
| Table     +-------------------+   |  |
|           | Section header 2  |---|--|--+
+---------> +-------------------+   |  |  |
            | Section 0         |<--+  |  |
            +-------------------+      |  | sh_offset
            | Section 1         |<-----+  |
            +-------------------+         |
            | Section 2         |<--------+
            +-------------------+
```

ELF Header

---
**Reference**
https://0x434b.dev/dissecting-and-exploiting-elf-files/

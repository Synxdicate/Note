---
updated: 2024-11-27
tags:
  - programming
---
2024-11-05

or UB ก็คือได้ result มาแปก ๆ เกิดได้จาก
- out of bound r/w
- temporal memory
- **Signed integer overflow**
- Strict alias violations
tool
- Valgrind
- [AddressSanitizer](https://github.com/google/sanitizers/wiki/AddressSanitizer)
- [UBSan](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
- [ThreadSanitizer](https://clang.llvm.org/docs/ThreadSanitizer.html)
- [MemorySanitizer](https://clang.llvm.org/docs/MemorySanitizer.html)

```shell
clang -fsanitize=undefined test.c
```

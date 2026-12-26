---
updated: 2024-09-29
tags:
  - programming
---
2024-09-29

exceptions ไม่ใช่ syntax error แต่เป็นเรื่องของ logic of program
พยายามเปิดไฟล์แต่ไม่มีไฟล์`FileNotFoundError`
หารด้วย 0 `ZeroDivisionError`
ไม่มี module `ImportError`
`ValueError`
```python
print(dir(locals()['__builtins__']))
```
แสดง built-in function และ variable โดย:
`locals()` return dictionary ที่มี local variables

---
**Reference**
https://medium.com/c0d1um/python-try-except-%E0%B8%AD%E0%B8%A2%E0%B9%88%E0%B8%B2%E0%B8%84%E0%B8%B4%E0%B8%94%E0%B8%A7%E0%B9%88%E0%B8%B2%E0%B9%84%E0%B8%A1%E0%B9%88%E0%B8%AA%E0%B8%B3%E0%B8%84%E0%B8%B1%E0%B8%8D-6aa80e6920d4

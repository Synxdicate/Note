---
updated: 2024-10-28
tags:
  - programming
---
2024-10-28

## unsigned int
เป็น data type เก็บค่า non-negative value ที่คล้ายกับ int แต่ไม่ใช่ int โดย unsigned int จะมีขนาดแค่ 4 bytes (32-bit) 
**value range**
0-4,294,967,295
แต่เราสามารถใช้ `sizeof` เพื่อดูขนาดได้

```c
unsigned int a;
printf("%u",a);
```

### overflow 
หรือ **wraps around** ถ้าค่า maximum ของ `unsigned int` เพิ่มมาอีก 1 หรือ 4294967295+1 มันจะย้อนกลับไปที่ 0 แทน
```c
#include <stdio.h>
int main(){
        unsigned int a=4294967296;
        printf("%u",a);
}
/*result = 0*/
```

```c
#include <stdio.h>
int main(){
        unsigned int a=-1;
        printf("%u",a);
}
/*result = 4294967295 หรือก็คือค่า max*/
```

## QnA
q: แล้วมันใช้เพื่ออะไร
ใช้คำนวณเลขมาก ๆ อย่างการ **_counting, indexing_**, and **_representing memory addresses_** และใช้ใน bitwise operations เมื่อทำงานกับ binary data
q: ใช้ในกรณีไหน
ใช้เมื่อเลขเป็นจำนวนเต็มบวก
q: ถ้าข้อมูลเกินมันจะทำไง
จะทำการ wrap around ไปที่ 0 เมื่อเกินค่า maximum ของ unsigned

---
**Reference**
https://www.javatpoint.com/unsigned-int-in-c

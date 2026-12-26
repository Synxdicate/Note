---
updated: 2024-11-17
tags:
  - programming
---
2024-11-03

หรือก็คือ core dump, segfault
เกิดจากเข้าถึง memory ที่ยังไม่ได้จัดสรร เกิดจากเข้าถึง array นอกขอบเขต, ใช้ pointer ที่ uninitialize

ใน c memory แบ่งได้ 2 ส่วน : heap กับ stack. stack ใช้เก็บ local variables, function parameter, return address ส่วน heap ใช้ allocate memory dynamically จะใช้ฟังก์ชัน `malloc()` และ `calloc()`

1. mod Read-only memory
2. Dereferencing null pointer
3. access memory that it does not own

**mod string literal**
```c
#include <stdio.h>
int main(){
        char* str;
        str = "hello";
        *(str+1)='n';
        return 0;
}
```
**stack overflow**
```c
#include <stdio.h>
int main(){
        int array[200000000000];
        return 0;
}
```
**buffer overflow**
```c
#include <stdio.h>
#include <string.h>
void a(char* input){
        char buffer[8];
        strcpy(buffer, input);
        printf("%s\n", buffer);
}
int main(){
        char input[] = "hello, world!";
        a(input);
        return 0;
}
```

**Out-of-Bounds Memory Access**
```c
#include <stdio.h>
int main(){
        int array[2];
        array[3]=10;
        return 0;
}
```
**Dereferencing null pointer**
```c
#include <stdio.h>
int main(){
	int* ptr = NULL;
	*ptr = 10;
	return 0;
}
```
# Conclusion
1. Initialize Pointers
2. Memory Management Discipline
3. Array Bounds checking
4. Thorough Testing

SIGSEGV (segmentation Violation)

# tool
valgrind
```shell
valgrind <file>
```

---
**Reference**

[Segmenttation fault in c](https://medium.com/@mohamedsamer1532/understanding-segmentation-fault-in-c-causes-and-solutions-ed3d1c159d76)
[article](https://www.rose-hulman.edu/class/csse/csse132/1819a/debugging-segfaults.html)

---
updated: 2024-12-03
tags:
  - programming
---
2024-07-01

definition:
<center><b>points to a data type</b></center>
ใช้เก็บ memory address
declaration:
```c
int* n; //points to a int
char* c; //points to a char 
float* f; //points to a float 
```
initializing:
```c
int num = 42;
int* ptr = &num;
```
dereferencing:
```c
int val = *ptr;
*ptr = 100;
```
> dereference ใช้ในการ access ไม่ก็แก้ไขค่าที่เก็บไว้ใน address โดยจะใช้ `*`

**void pointer** เก็บ data type อะไรก็ได้แต่dereferenceตรงๆไม่ได้ถ้าไม่ได้ทำcasting
```c
int a = 10;
void* p = &a;
printf("%d",*((int*)p) );
```
pointer arithmetic:
```c
int arr[5] = {1,2,3,4,5};
int* ptr = arr; //point ไปยัง arr[0]
printf("%d\n", *ptr);
ptr++; //arr[1]
printf("%d\n", *ptr);
ptr+=2; //arr[3]
printf("%d\n", *ptr);
```
## pointer and array
คล้ายกับ pointer แต่ก็ไม่เชิงประมาณว่า same same but different
array จะเป็น *constant pointer* ไม่สามารถแก้ไขได้ ทางกลับกัน pointer สามารถ reassignedที่จะpointไปยังaddressอื่นได้ 

**pointer notation and array indexing**:
```c
int arr[5] = {1,2,3,4,5};
int* ptr = arr;
for(int i=0;i<5;i++){
    printf("%d ",arr[i]);
}
printf("\n");
for(int i=0;i<5;i++){
    printf("%d ",*(ptr+i));
}
return 0;
```

## [[Dynamic Memory Allocation]]
program ส่ง request ให้จอง memory ตอน runtime

**malloc**
```c
int* mem = (int*)malloc(10*sizeof(int));
```
**calloc**
```c
int* mem = (int*)calloc(10,sizeof(int));
```
**realloc**
```c
mem = (int*)realloc()
```
**free**
```c
free(mem)
```
สิ่งที่ควรทำ Memory Management
- **Check Allocation Success**
- **Avoid Memory Leaks**
- **Prevent Dangling Pointer**

**double pointer**
point ไปที่ pointer อีกตัว ใช้กับfunctionที่ต้องการmodify ไม่ก็พวก multi level
```c
int var = 5;
int* ptr = &var;
int** dptr = &ptr;
printf("%d",**dptr);
```

**Function Pointer**
เก็บ address ของฟังก์ชัน
```c
int add(int a,int b){
    return a+b;
}
int main(){
    int x = 5, y = 5;
    int (*ptr)(int,int);
    ptr = &add;
    int sum = (*ptr)(x,y);
    printf("%d",sum);
}
```
**callback function**
>เรื่องนี้ยังไม่เก็ท
```c
#include <stdio.h>
#include <stdlib.h>
int compare(const void *a, const void *b)
{
    int int_a = *((int *)a);
    int int_b = *((int *)b);
    return (int_a - int_b);
}

int main(int argc, char *argv[])
{
    int arr[] = {5, 2, 9, 1, 5, 6};
    int size = sizeof(arr) / sizeof(arr[0]);

    // qsort uses a callback function for comparison
    qsort(arr, size, sizeof(int), compare);

    // Print sorted array
    for (int i = 0; i < size; i++) {
        printf("%d ", arr[i]);
    }

    return 0;
}

```
structure
```c
#include <stdio.h>
#include <string.h>
typedef struct {
    int age;
    char name[25];
} Person;
int main(){
    Person p = {19, "alice"};
    Person *ptr = &p;
    printf("%d\n", ptr->age);
    //(*ptr).name = "bob";
    // can't assigned direcly
    strcpy((*ptr).name,"bob");
    printf("%s\n", ptr->name);
}
```

# modern c
## C11
- **static assertions (`_Static_assert`)**

- **Aligned Allocation (`aligned_alloc`)**
## C99
keyword `restrict` : 
type safety
```c
int var = 10;
const int *p1 = &var;
int *volatile p2 = &var;
```

---
**Reference**
https://x.com/7etsuo/status/1834554218386194464
https://stackoverflow.com/questions/840501/how-do-function-pointers-in-c-work

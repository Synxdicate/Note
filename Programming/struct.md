---
updated: 2024-11-23
tags:
  - programming
---
2024-07-01

เป็น structure ที่ผู้ใช้กำหนดช่วยให้จัดกลุ่มกันเป็นก้อน ๆ ต่างจาก class ที่จะมี Attribute และ method ซึ่ง struct ช่วยในการจัดระเบียบข้อมูลที่เกี่ยวข้องกันจำนวนมากในแบบที่เข้าถึงและจัดการง่าย โดยแต่ละรายการใน struct จะเรียกว่า `member`หรือ`element`
```cpp
#include <iostream>
#include <vector>
#include <string>

struct Student {
    std::string name;
    int age;
    float gpa;
};

int main() {
    Student student1;
    student1.age = 20;
    student1.gpa = 3.56;
    student1.name = "Alice";

    std::cout << student1.age << "\n";
    std::cout << student1.gpa << "\n";
    std::cout << student1.name << "\n";  

    std::vector<int> vec;
    vec.push_back(10);
    vec.push_back(20);
    vec.push_back(40);
    for (int i = 0; i < vec.size(); i++) {
        std::cout << vec[i] << " ";
    }
}
```

```cpp
#include <iostream>
#include <vector>
#include <string>

struct Student {
    std::string name;
    int age;
    float gpa;
};

int main() {
    Student student[3];
    student[0] = {"adam", 12, 3.55};
    student[1] = {"bob", 15, 4};
    student[2] = {"john", 13, 2.96};

    for(int i = 0;i < 3; i++){
        std::cout << "Student #" << i+1 << "\n";
        std::cout << "Name: " << student[i].name << "\n";
        std::cout << "Age: " << student[i].age << "\n";
        std::cout << "GPA: " << student[i].gpa << "\n\n";
    }

    std::vector<int> vec;
    vec.push_back(10);
    vec.push_back(20);
    vec.push_back(40);
    for (int i = 0; i < vec.size(); i++) {
        std::cout << vec[i] << " ";
    }
}
```

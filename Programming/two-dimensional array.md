---
updated: 2024-06-25
tags:
  - programming
---
หรือก็คือ matrix 
## การสร้าง:

# การบวก matrix
```cpp
#include <iostream>
using namespace std;
int main() {
    int a,b;cin>>a>>b;
    int matrix1[a][b];
    int matrix2[a][b];
    for(int i=0;i<a;i++){
        for(int j=0;j<b;j++){
            cin>>matrix1[i][j];
        }
    }
    for(int i=0;i<a;i++){
        for(int j=0;j<b;j++){
            cin>>matrix2[i][j];
        }
    }
    for(int i=0;i<a;i++){
        for(int j=0;j<b;j++){
            cout<<matrix1[i][j]+matrix2[i][j]<<" ";
        }
        cout<<endl;
    }
}
```

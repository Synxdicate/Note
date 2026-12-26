---
updated: 2024-11-17
tags:
  - programming
---
2024-11-17

ไม่เหมือนกับ [[Stack]] every program can request and release can be access and modified from anywhere
dynamic memory
`stdlib.h`
- `malloc()`
prototype: `void* malloc(size_t size)`
```
  malloc(size_t n)
  Returns a pointer to a newly allocated chunk of at least n
  bytes, or null if no space is available. Additionally, on 
  failure, errno is set to ENOMEM on ANSI C systems.

  If n is zero, malloc returns a minimum-sized chunk. (The
  minimum size is 16 bytes on most 32bit systems, and 24 or 32
  bytes on 64bit systems.)  On most systems, size_t is an unsigned
  type, so calls with negative arguments are interpreted as
  requests for huge amounts of space, which will often fail. The
  maximum supported value of n differs across systems, but is in
  all cases less than the maximum representable value of a
  size_t.
```

- `free()`
prototype: `void free(void* ptr)`
```
  Releases the chunk of memory pointed to by p, that had been
  previously allocated using malloc or a related routine such as
  realloc. It has no effect if p is null. It can have arbitrary
  (i.e., bad!) effects if p has already been freed.

  Unless disabled (using mallopt), freeing very large spaces will
  when possible, automatically trigger operations that give
  back unused memory to the system, thus reducing program
  footprint.
```

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
int main(){
        char* buffer = (char*) malloc(10);
        strcpy(buffer, "hello");
        printf("%s\n", buffer);
        free(buffer);
}
```
ทั้ง 2 ฟังก์ชันจะเรียกใช้ system calls `sbrk` และ `mmap` syscall

malloc_chunk

PROS:
- Dynamic size
- Large memory allocations
- Fast accessing times if used correctly
CONS: 
performance penalties
- allocations require searching available sub-regions within the heap
- allocation may require a System Call
Runtime errors
- Memory leaks
- Null pointers dereferences
- Dangling pointer

- fragmentation

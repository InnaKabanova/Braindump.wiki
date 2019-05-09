There is a thing I always fail to remember and thus make the same stupid mistake every time I mess with raw pointers (don't ask me _why_ I do that). 

**When passing a pointer to the function, the pointer itself is actually copied. In the scope of the called function (foo), you work with a copy of the original pointer you have in the scope of the callee (main):**

```c
#include <stdio.h>

int foo(char* arg_ptr) 
{
    printf("foo | arg_ptr's address: %p, arg_ptr's contents: %p\n", 
    (void*)&arg_ptr, (void*)arg_ptr);
}

int main()
{
    char a = 'a';
    char* a_ptr = &a;
    printf("main | a_ptr's address: %p, a_ptr's contents: %p\n", (void*)&a_ptr,
    (void*)a_ptr);
    foo(a_ptr);
}
```
Output:
```
main | a_ptr's address: 0x7ffeffbccc38, a_ptr's contents: 0x7ffeffbccc37                                                                                                     
foo | arg_ptr's address: 0x7ffeffbccc18, arg_ptr's contents: 0x7ffeffbccc37
```

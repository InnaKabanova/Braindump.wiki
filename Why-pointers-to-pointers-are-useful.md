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
And here's how the fact above is applicable to obtaining dynamically allocated memory from a function via an inout parameter:
```c
#include <stdio.h>
#include <string.h>

int foo(char** arg_ptr)
{
    /*

    If I want arg_ptr from main to point to a buffer which is allocated in foo,
    I need a pointer to pointer:

    char** arg_ptr --> char* a_ptr --> [buffer]

    arg_ptr will be created on foo's stack and initialized with a_ptr's address.

    */
    printf("foo | arg_ptr's address: %p, arg_ptr's contents: %p\n", 
    (void*)&arg_ptr, (void*)arg_ptr);
    
    /*
        As we have a_ptr's address, we write something into that address location.
        In our case, we want a_ptr to hold the address of a first char in an 
        allocated buffer.
    */
    const char* fox = "a fox is sly";
    int fox_len = strlen(fox) + 1; // (?)
    *arg_ptr = (char*)malloc(sizeof(char) * fox_len);
    strncpy(*arg_ptr, fox, fox_len);
}

int main()
{
    char* a_ptr = NULL;
    printf("main | a_ptr's address: %p, a_ptr's contents: %p\n", (void*)&a_ptr,
    (void*)a_ptr);
    foo(&a_ptr); // The argument will be initialized with a_ptr's address
    printf("main | dynamic string from foo: '%s'\n", a_ptr);
    free(a_ptr);
}

// (?) strlen doesn't count null terminators, but we want it to be copied to 
// prevent illegal reads past the buffer when printf-ing.
```
Output:
```
main | a_ptr's address: 0x7ffe7516a248, a_ptr's contents: (nil)                                                                                                              
foo | arg_ptr's address: 0x7ffe7516a228, arg_ptr's contents: 0x7ffe7516a248                                                                                                  
main | dynamic string from foo: 'a fox is sly' 
```
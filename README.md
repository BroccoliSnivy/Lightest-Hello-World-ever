#### **Minimalist C Hello World**

A "Code-Golf" style implementation of a C string output.

**The Components:**

* `main()`: A main function to initiate the main loop.
* `puts()`: Used `puts()` instead of `printf()` since `printf()` is a heavy function that is also responsible for `%d`, `%s` and other variables handling.
* `"hello"`: The obvious string that needs to be printed.
* **Implicit Linkage**: No `#include <stdio.h>` is used; the compiler links to `libc` automatically.

**To Run:**

```bash
gcc small.c -o small && ./small
```

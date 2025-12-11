First, you would create a non-returning function called main (main runs first)

```C+
fn main() {}
```

Then, because you are using IO, you would import the stdio library.

```C+
import stdio

fn main() {}
```

Finally, inside the main function, you would add a print statement that prints "Hello, World!"

```C+
import stdio

fn main() {
    print("Hello, World")
}
```

This would have the output:

```Output
Hello, World!
```

This is what it would look like in C:

```C
#include <stdio.h>

void main() {
    printf("Hello, World!");
}
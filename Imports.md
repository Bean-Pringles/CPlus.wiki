You can import and library in C into C+ by doing:

```C+
import [library name]
```

For example, the stdio library import in C is:

```C
#include <stdio.h>
```
But in C+, it is:

```C+
import stdio
```

The compiler takes the import, switches "import" for "#include" and adds "<" onto the beginning of the import and  ".h>" on to the back.
Functions are declared with the keyword "fn"

There are two types, returning and non-returning.

## Returning:

Returning functions have a "-> <return var type>" at the end, so they look like:

```C+
fn testFunc() -> int {}
```

These functions are compiled into an "int" function in C, looking like:

```C
int testFunc() {}
```

## Non-returning:

Returning functions do not have a "->" and are compiled down to "void"

```C+
fn testFunc() {}
```

These functions in C are:

```C
void testFunc() {}
```
# Java Quirks

Native strings go to the string pool meaning a and b point to the same identity.

```java
class Main {
    public static void main(String[] args) {
        String a = "abc";
        String b = "abc";
        String c = new String("abc");
        int d = 0;
        System.out.println(System.identityHashCode(a));
        System.out.println(System.identityHashCode(b));
        System.out.println(System.identityHashCode(c));
        System.out.println(System.identityHashCode(d));
    }
}
```

## Spaces

Stack Space - stack of function calls
Heap Object Space - space for everything
Heap Static Space - idk

## Types

reference type - a type based on a pointer, generally mutable, can be passed by reference (essentially stored as an object like `Integer`)

`String` is a reference type.

Two objects are equal according to `.equals` iff their `hashCode` is equal.

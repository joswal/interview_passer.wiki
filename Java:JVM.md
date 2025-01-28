This is for JVM Related questions in Java

#### Question 1
 `Where Is Garbage Collection Performed?`

Answer
```
Heap Memory:
Garbage collection is performed in the heap memory, which is used for allocating and deallocating objects dynamically. When objects are no longer reachable from any thread or reference, the garbage collector removes them to free up memory. This ensures efficient memory usage and avoids memory leaks.
Garbage collection does not occur in the stack memory because the stack operates on a well-defined scope where memory is automatically freed as methods return and local variables go out of scope.
```

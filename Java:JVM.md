This is for JVM Related questions in Java

1. <details>
     <summary> Where Is Garbage Collection Performed? </summary>

     **Answer:**

    **Heap Memory:**
    Garbage collection is performed in the heap memory, which is used for allocating and deallocating objects dynamically. When objects are no longer reachable from any thread or reference, the garbage collector removes them to free up memory. This ensures efficient memory usage and avoids memory leaks.
    Garbage collection does not occur in the stack memory because the stack operates on a well-defined scope where memory is automatically freed as methods return and local variables go out of scope.

    Regions of the Heap for Garbage Collection:
     - **Young Generation:** Contains newly created objects. Most objects are short-lived and collected in the Minor GC.
     - **Old Generation (Tenured):** Contains objects that have survived multiple garbage collection cycles. The Major GC targets this region.
     - **Metaspace:** Stores class metadata, not directly managed by the garbage collector, but unused class metadata can still be unloaded.
   </details>


This is for JVM and General Language Related questions in Java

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

1. <details>
     <summary> Which compilers does the JVM use and is Java compiled or interpreted? </summary>

     **Answer:**

    The Java Virtual Machine (JVM) is a key component in the execution of Java programs, but it doesn't directly compile Java code. The process of executing Java programs involves multiple steps, and Java uses a combination of compilation and interpretation.

    Java follows a two-step process for compiling and executing code:
     - **javac:** This is the primary compiler used in Java to compile source code (.java files) into bytecode (.class files).
     - **JVM (Interpreter + JIT Compiler):** After compiling the bytecode, the JVM may interpret the bytecode initially or/and then use a JIT compiler (e.g., HotSpot in the Oracle JVM) to convert bytecode into machine code for faster execution.

1. <details>
     <summary> What is the difference between heap and stack memory? </summary>

     **Answer:**

    The Heap is the larger memory used for dynamic memory allocation and is managed by the JVM, Objects and class instances are stored here while the stack is the smaller memory used for static memory allocation, mainly for method execution and local variables and managed by a LIFO system. 

    The major differences are:
     - A Heap is shared across all threads while a thread has its own stack.
     - The Heap stores objects, class instances, and arrays while the stack stores primitive data types, method call information, and references to objects in the heap
     - The Heap exists as long as the application runs while the stack is only allocated during the execution of the thread.
     - The Heap is slower due to the need for global access and garbage collection while the stack is faster since it's localized to a single thread.
     - Objects in the Heap are subject to garbage collection while the stack is automatically deallocated when the method has been completely exceeded.
     - Thread safety and concurrency issues could apply in the Heap and need to be handled while the stack is thread specific.
     - The Heap throws OutOfMemoryError when the heap is exhausted while the stack throws StackOverflowError when the stack exceeds its size limit.


1. <details>
     <summary> What are primitives and where are they stored? </summary>

     **Answer:**
     Primitives are basic data types that are not objects and simply represent values. There are 8 primitive data types in Java and they are int, byte, float, double, short, long, char, and boolean. They cannot be null and so must have a default value.
     
     Primitives are stored in the stack as they are local variables, mostly used in the method calls. they are only stored in the heap when declared as `static final` and bound to the class
   </details>



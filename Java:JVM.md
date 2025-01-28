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

2. <details>
     <summary> Which compilers does the JVM use and is Java compiled or interpreted? </summary>

     **Answer:**

    The Java Virtual Machine (JVM) is a key component in the execution of Java programs, but it doesn't directly compile Java code. The process of executing Java programs involves multiple steps, and Java uses a combination of compilation and interpretation.

    Java is both compiled and interpreted as it follows a two-step process for compiling and executing code:
     - **javac:** This is the primary compiler used in Java to compile source code (.java files) into bytecode (.class files).
     - **JVM (Interpreter + JIT Compiler):** After compiling the bytecode, the JVM may interpret the bytecode initially or/and then use a JIT compiler (e.g., HotSpot in the Oracle JVM) to convert bytecode into machine code for faster execution.

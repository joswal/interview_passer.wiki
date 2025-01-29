This is for Programming Questions related to Concurrency and Performance Management

1. <details>
     <summary> What are ACID principles? </summary>

     **Answer:**

    The ACID principles are a set of properties that guarantee the reliability and consistency of transactions in database systems. ACID stands for the following:
     - **Atomicity:** Atomicity ensures that a transaction is treated as a single, indivisible unit of work. Either all the operations within a transaction are successfully completed, or none of them are. If any part of a transaction fails, the entire transaction is rolled back, and the database is left unchanged.
     - **Consistency:**  Consistency ensures that a transaction brings the database from one valid state to another. It means that a transaction should adhere to all the integrity constraints defined on the database schema. The consistency principle ensures that data is valid and accurately reflects the business rules of the application.
     - **Isolation:** Isolation ensures that concurrent transactions do not interfere with each other. Each transaction should execute as if it were the only transaction running on the system. Isolation prevents issues like data inconsistency, dirty reads, non-repeatable reads, and phantom reads. Various isolation levels, such as Read Uncommitted, Read Committed, Repeatable Read, and Serializable, define the trade-off between concurrency and consistency.
     - **Durability:**  Durability guarantees that once a transaction is committed, its changes are permanently saved and will survive any subsequent system failures such as power outages, crashes, or restarts.
   </details>

1. <details>
     <summary> What is concurrency in programming? </summary>

     **Answer:**

    Concurrency in programming refers to the ability of a system or program to execute multiple tasks or processes simultaneously, it is particularly important in systems that deal with parallel operations, such as multi-user applications, server systems, or systems that perform computationally intensive tasks. By leveraging concurrency, different tasks can execute independently, or in an overlapping manner, enabling better utilization of available resources and faster execution.

    Concurrency can be achieved through various techniques, including:
     - **Threads:** A thread refers to a sequence of instructions or lightweight process that can be executed independently by a program. Each thread has its own set of instructions, program counters, and stack, enabling it to execute independently. Multiple threads within a program can share the same memory space, allowing them to access and modify the same data and therefore can be used for implementing multithreaded operations for parallel processing.
     - **Processes:** Processes are separate instances of a program that run independently and have their own memory space. Multiple processes can run concurrently, allowing different programs or tasks to execute simultaneously.
     - **Asynchronous programming:** Asynchronous programming enables tasks to be executed concurrently without blocking the main program's execution. It utilizes mechanisms such as callbacks, promises, or async/await to schedule and coordinate tasks in a non-blocking manner.


1. <details>
     <summary> What are the issues introduced by concurrency? </summary>

     **Answer:**

    Concurrency introduces complexity, and developers need to carefully manage and coordinate concurrent operations to ensure correctness and avoid potential issues.

    Concurrency introduces certain challenges and considerations, such as:
     - **Shared resources:** When multiple tasks or threads access shared resources, such as variables, data structures, or files, proper synchronization mechanisms (e.g., locks, semaphores) need to be employed to ensure data integrity and prevent race conditions.
     - **Coordination and communication:** Concurrent tasks often need to communicate and synchronize their actions. Proper synchronization techniques, such as message passing, shared memory, or higher-level abstractions like locks or barriers, are required to coordinate and exchange data between concurrent tasks.
     - **Deadlocks and race conditions:** Incorrect synchronization or resource management can lead to issues like deadlocks (where two or more tasks are blocked indefinitely) or race conditions (where the output of concurrent tasks depends on the order of execution and can lead to unpredictable results).

2. <details>
     <summary> Is task parallelization a gurantee for faster processing? </summary>

     **Answer:**

    Task parallelization can often lead to faster processing, but it is not guaranteed. Whether it results in faster performance depends on several factors:
     - **Task Characteristics:** 
       - Independence of Tasks: If tasks are truly independent (no shared state or dependencies), parallelization is more likely to be effective.    
       - Granularity: If tasks are too small or simple, the overhead of splitting them into parallel threads/processes and managing them may outweigh the speed-up.
       - Synchronization: Tasks that frequently need to synchronize (e.g., accessing shared data or resources) can introduce bottlenecks, reducing the benefits of parallelization.
     - **Hardware Constraints:** 
       - Number of Processors/Cores: The degree of parallelization is limited by the number of available CPU cores or GPUs. If you have more tasks than cores, some tasks will still need to wait.
       - Memory Bandwidth: If parallel tasks compete for limited memory bandwidth, performance may degrade.
       - I/O Bound Workloads: For tasks involving disk or network I/O, hardware bottlenecks (e.g., read/write speeds) can limit gains from parallelization.
     - **Software Factors:** 
       - Programming Model: The choice of framework, libraries, or tools affects the overhead of managing parallel tasks.
       - Overhead of Context Switching: Creating and managing threads/processes has an overhead. Too many threads can lead to excessive context switching, negating speed gains.
       - Lock Contention: When tasks need to access shared resources, contention for locks can slow processing.
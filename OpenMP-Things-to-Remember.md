# OpenMP
OpenMP (Open Multi-Processing) is API that supports shared-memory multiprocessing programming in C, C++, and Fortran. It's designed to simplify parallel programming on shared-memory architectures, allowing developers to write programs that leverage multiple threads to execute tasks concurrently.
It provides directives, library functions, and environment variables that enable developers to express parallelism in their programs easily.
Advantages of OpenMP include ease of use, portability across various compilers and platforms, and the ability to leverage shared-memory parallelism. However, limitations may arise in scenarios where fine-grained control over threads or when communication between distributed-memory systems is necessary, which might be better addressed by other parallel programming models like MPI.

# Parallel Programming
Parallel programming involves breaking down a task into smaller parts that can be executed simultaneously to improve performance by utilizing multiple processing units. In contrast, sequential programming executes tasks one after the other, utilizing a single processing unit. Parallel programming aims to achieve faster execution by distributing work across multiple resources concurrently.

# Process and Thread
A process is an independent unit of execution in an operating system. It contains its own memory space, resources, and state. Processes are managed by the operating system's scheduler and can communicate with each other using inter-process communication (IPC).
A thread is a subset of a process and represents an independent flow of execution within the process. Threads within a process share the same memory space, allowing them to access shared data directly. Threads are lighter-weight than processes and can communicate more efficiently via shared memory.

# Race Condition
A race condition occurs in parallel programming when multiple threads access shared data concurrently, resulting in unpredictable behavior due to non-deterministic execution order. OpenMP provides synchronization mechanisms like critical sections (#pragma omp critical) and atomic operations to prevent race conditions by serializing access to shared resources.



# OpenMP Directives
```#pragma omp parallel sections```: This directive starts a parallel sections block. It signifies that the following code contains multiple sections, each of which can be executed in parallel by different threads. When encountering this directive, a team of threads is created, and each thread will execute one or more sections within the block.

```#pragma omp section```: This directive is used within a parallel sections block to define individual sections of code that can be executed concurrently by different threads. Each #pragma omp section directive represents a distinct code block that can run in parallel with other sections within the parallel sections block.

```#pragma omp parallel```: This directive creates a team of threads for parallel execution. When encountered, a group of threads is formed, and each thread in the team will execute the subsequent code enclosed within the parallel block.

```#pragma omp for```: This directive is nested within the #pragma omp parallel block and signifies a parallel for-loop construct. It distributes the iterations of the loop among the available threads in the team.

```schedule(dynamic)```: This clause specifies the scheduling policy for loop iterations. In this case, dynamic scheduling means that loop iterations are dynamically distributed among threads at runtime. As iterations complete, new ones are assigned dynamically to threads that have finished their work.

```#pragma omp critical```: This directive marks a critical section, allowing only one thread to execute the enclosed code block at any given time. While one thread is executing the critical section, other threads attempting to enter the same critical section will be forced to wait until the executing thread exits the critical region.
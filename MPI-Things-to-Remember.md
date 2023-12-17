# MPI

MPI (Message Passing Interface) is a standardized library/API designed for parallel programming in distributed-memory systems. Its core purpose lies in enabling communication and coordination among multiple processes running concurrently on different processors or nodes within a parallel computing environment.

This communication framework facilitates the exchange of data between processes, allowing them to send and receive messages. MPI empowers processes to collaborate, synchronize, share data, and collectively address computational challenges within a distributed system.

This interface offers a comprehensive suite of functions catering to both point-to-point and collective communication. Point-to-point communication allows direct messaging between specific processes, while collective communication involves groups of processes and includes operations like broadcasting, data reduction, scattering, and gathering.

# Variables and Functions 

```world_rank world_size```: These variables (world_rank and world_size) are declared to store information about the MPI processes. world_rank will store the rank of the current process within the communicator (MPI_COMM_WORLD), and world_size will store the total number of processes in the communicator.

```MPI_Init(NULL, NULL)```: This function initializes the MPI environment. It must be called before any other MPI function. MPI_Init takes two arguments, but in this case, both are set to NULL, indicating that the program is using the default settings for initialization.

```MPI_Comm_rank(MPI_COMM_WORLD, &world_rank)```: This function retrieves the rank of the current process within the communicator MPI_COMM_WORLD and stores it in the variable world_rank. Each MPI process is identified by a unique rank within a communicator.

```MPI_Comm_size(MPI_COMM_WORLD, &world_size)```: This function retrieves the total number of processes within the communicator MPI_COMM_WORLD and stores it in the variable world_size. This value indicates the total number of processes participating in the MPI program.

```MPI_Finalize()```: It finalizes the MPI environment and should be called at the end of every MPI program, just before the program exits. 

``` c
MPI_Send(&send_data, 1, MPI_INT, 1, 0, MPI_COMM_WORLD);
```
* &send_data: This is the address of the data to be sent. In this case, it's the address of the variable send_data.
* 1: This parameter specifies the count of items being sent. In this case, it's set to 1, indicating that a single integer (MPI_INT) is being sent.
* MPI_INT: It specifies the data type of the items being sent. Here, it's an integer (MPI_INT).
* 1: This is the rank of the destination process to which the data is being sent. In this example, it's sending data to the process with rank 1.
* 0: This is a tag value used to differentiate between different messages. It's an integer value used by the sender and receiver to identify specific messages. In this case, the tag is set to 0.
* MPI_COMM_WORLD: This is the communicator that defines the group of processes over which communication occurs. MPI_COMM_WORLD represents the default communicator that includes all processes.

``` c
MPI_Recv(&recv_data, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```
* &recv_data: This is the address where the received data will be stored. In this case, it's the address of the variable recv_data where the received integer will be stored.
* 1: This parameter specifies the count of items being received. In this case, it's set to 1, indicating that a single integer (MPI_INT) is expected to be received.
* MPI_INT: It specifies the data type of the items being received. Here, it's an integer (MPI_INT).
* 0: This is the rank of the sending process from which data is expected to be received. In this example, it's expecting data from the process with rank 0.
* 0: This is a tag value used to differentiate between different messages. It's an integer value used by the sender and receiver to identify specific messages. In this case, the tag is set to 0, matching the tag used in the MPI_Send call.
* MPI_COMM_WORLD: This is the communicator that defines the group of processes over which communication occurs. MPI_COMM_WORLD represents the default communicator that includes all processes.
* MPI_STATUS_IGNORE: This argument indicates that the status of the received message will be ignored. It is used when the user does not need information about the status of the received message. The received message's status information, such as source, tag, error codes, etc., won't be explicitly checked or used in this case.

``` c
MPI_Ssend(&number, 1, MPI_INT, 1, 0, MPI_COMM_WORLD);
```
* &number: This is the address of the data (in this case, an integer) to be sent. It's the address of the variable number.
* 1: This parameter specifies the count of items being sent. Here, it's set to 1, indicating that a single integer (MPI_INT) is being sent.
* MPI_INT: It specifies the data type of the items being sent. In this case, it's an integer (MPI_INT).
* 1: This is the rank of the destination process to which the data is being sent. It indicates that the data is sent to the process with rank 1.
* 0: This is a tag value used to differentiate between different messages. It's an integer value used by the sender and receiver to identify specific messages. In this case, the tag is set to 0.
* MPI_COMM_WORLD: This is the communicator that defines the group of processes over which communication occurs. MPI_COMM_WORLD represents the default communicator that includes all processes.

MPI_Ssend stands for "synchronous send" and is similar to MPI_Send with the difference that MPI_Ssend is a blocking call that ensures the sent message is received by the destination before the function returns. It waits until the receiver process confirms that it has received the message.

``` c
MPI_Isend(&number, 1, MPI_INT, 1, 0, MPI_COMM_WORLD, &send_request);
```
* &number: This is the address of the data (in this case, an integer) to be sent. It's the address of the variable number.
* 1: This parameter specifies the count of items being sent. Here, it's set to 1, indicating that a single integer (MPI_INT) is being sent.
* MPI_INT: It specifies the data type of the items being sent. In this case, it's an integer (MPI_INT).
* 1: This is the rank of the destination process to which the data is being sent. It indicates that the data is sent to the process with rank 1.
* 0: This is a tag value used to differentiate between different messages. It's an integer value used by the sender and receiver to identify specific messages. In this case, the tag is set to 0.
* MPI_COMM_WORLD: This is the communicator that defines the group of processes over which communication occurs. MPI_COMM_WORLD represents the default communicator that includes all processes.
* &send_request: This is a pointer to an MPI_Request variable, which is used to manage the asynchronous communication request. After the MPI_Isend call, send_request will contain information about the communication request that can be used later to check the status or wait for its completion.

MPI_Isend initiates a non-blocking send operation. It returns immediately after initiating the send operation, allowing the program to continue execution without waiting for the completion of the send.

``` c
MPI_Irecv(&number, 1, MPI_INT, 1, 0, MPI_COMM_WORLD, &recv_request);
```
* &number: This is the address where the received data (in this case, an integer) will be stored. It's the address of the variable number where the received integer will be stored.
* 1: This parameter specifies the count of items being received. Here, it's set to 1, indicating that a single integer (MPI_INT) is expected to be received.
* MPI_INT: It specifies the data type of the items being received. In this case, it's an integer (MPI_INT).
* 1: This is the rank of the sending process from which data is expected to be received. It indicates that the data is expected from the process with rank 1.
* 0: This is a tag value used to differentiate between different messages. It's an integer value used by the sender and receiver to identify specific messages. In this case, the tag is set to 0.
* MPI_COMM_WORLD: This is the communicator that defines the group of processes over which communication occurs. MPI_COMM_WORLD represents the default communicator that includes all processes.
* &recv_request: This is a pointer to an MPI_Request variable that will manage the asynchronous receive operation. After the MPI_Irecv call, recv_request will contain information about the receive request that can be used later to check the status or wait for its completion.

MPI_Irecv initiates a non-blocking receive operation, meaning it returns immediately after initiating the receive operation, allowing the program to continue execution without waiting for the data to be received.

``` c
MPI_Wait(&recv_request, &status);
```
* &recv_request: This is a pointer to the MPI_Request variable that manages the asynchronous receive operation. MPI_Wait blocks the execution of the program until the receive operation associated with recv_request is completed.
* &status: This is a pointer to an MPI_Status variable where the status information of the completed receive operation will be stored. MPI_Status holds information such as source, tag, error codes, and other details about the communication.

MPI_Wait is used to synchronize the program, making it wait until the specific non-blocking communication operation (in this case, receive operation) completes successfully.

``` c
MPI_Sendrecv(
    &send_number, 1, MPI_INT, target_rank, 0,
    &recv_number, 1, MPI_INT, source_rank, 0,
    MPI_COMM_WORLD, MPI_STATUS_IGNORE
);
```
* &send_number: This is the address of the data (in this case, an integer) to be sent. It's the address of the variable send_number.
* 1: This parameter specifies the count of items being sent. Here, it's set to 1, indicating that a single integer (MPI_INT) is being sent.
* MPI_INT: It specifies the data type of the items being sent and received. In this case, it's an integer (MPI_INT).
* target_rank: This is the rank of the destination process to which the data is being sent.
* 0: This is a tag value used to differentiate between different messages. It's an integer value used by the sender and receiver to identify specific messages. In this case, the tag is set to 0 for both the send and receive operations.
* &recv_number: This is the address where the received data (an integer) will be stored. It's the address of the variable recv_number where the received integer will be stored.
* source_rank: This is the rank of the sending process from which data is expected to be received.
* MPI_COMM_WORLD: This is the communicator that defines the group of processes over which communication occurs. MPI_COMM_WORLD represents the default communicator that includes all processes.
* MPI_STATUS_IGNORE: This argument indicates that the status of the received message will be ignored. It is used when the user does not need information about the status of the received message.

MPI_Sendrecv allows a process to both send data to a specific target process (target_rank) and simultaneously receive data from another source process (source_rank) in a single function call. This function is a blocking call, meaning it will not return until both the send and receive operations have been completed successfully. The sent data (send_number) will be received by the target process, and the received data will be stored in recv_number from the specified source process.

``` c
MPI_Barrier(MPI_COMM_WORLD);
```

The MPI_Barrier function in MPI is a synchronization routine that forces all processes in a communicator to wait until all processes have reached the barrier before allowing any of them to proceed. Here's an explanation of the MPI_Barrier function call:

* MPI_COMM_WORLD: This is the communicator that defines the group of processes that will synchronize at the barrier. MPI_COMM_WORLD represents the default communicator that includes all processes.

``` c
MPI_Bcast(buff, 2, MPI_INT, root, MPI_COMM_WORLD);
```

The MPI_Bcast function in MPI is used to broadcast data from a single process (the root) to all other processes within a communicator. Here's an explanation of the parameters used in the MPI_Bcast function call:

* buff: This is the address of the data buffer to be broadcast. It can be an array or any memory location containing the data to be broadcast.
* 2: This parameter specifies the count of items being broadcast. Here, it's set to 2, indicating that two integers (MPI_INT) are being broadcast.
* MPI_INT: It specifies the data type of the items being broadcast. In this case, it's an integer (MPI_INT).
* root: This is the rank of the process that is sending the data (the root process). The data from the root process will be broadcast to all other processes in the communicator.
* MPI_COMM_WORLD: This is the communicator that defines the group of processes over which communication occurs. MPI_COMM_WORLD represents the default communicator that includes all processes.

``` c
MPI_Gather(&send_data, 1, MPI_INT, recv_data, 1, MPI_INT, 0, MPI_COMM_WORLD);
```

The MPI_Gather function in MPI is used to gather data from all processes in a communicator and store the collected data into an array on a designated root process. Here's an explanation of the parameters used in the MPI_Gather function call:

* &send_data: This is the address of the data to be sent by each process. It's typically a single element or a portion of the data to be gathered.
* 1: This parameter specifies the count of items being sent by each process. Here, it's set to 1, indicating that each process sends a single integer (MPI_INT).
* MPI_INT: It specifies the data type of the items being sent by each process. In this case, it's an integer (MPI_INT).
* recv_data: This is the address of the receive buffer on the root process where the gathered data from all processes will be stored. It should be an array that can hold data from all processes.
* 1: This parameter specifies the count of items to be received from each process. Here, it's set to 1, indicating that each process contributes one integer to the gather operation.
* MPI_INT: It specifies the data type of the items being received and stored in the recv_data array on the root process.
* 0: This is the rank of the root process that will gather the data. The gathered data from all other processes will be collected and stored in the recv_data array on the root process (rank 0).
* MPI_COMM_WORLD: This is the communicator that defines the group of processes over which communication occurs. MPI_COMM_WORLD represents the default communicator that includes all processes.

```c
MPI_Scatter(send_data, 1, MPI_INT, &recv_data, 1, MPI_INT, 0, MPI_COMM_WORLD);
```

The MPI_Scatter function in MPI is used to distribute data from the root process to all other processes in a communicator. Here's an explanation of the parameters used in the MPI_Scatter function call:

* send_data: This is the address of the data buffer on the root process. It contains the data to be distributed among all processes.
* 1: This parameter specifies the count of items to be sent to each process. In this case, it's set to 1, indicating that each process will receive one integer (MPI_INT) from the send_data buffer.
* MPI_INT: It specifies the data type of the items being sent by the root process. In this case, it's an integer (MPI_INT).
* &recv_data: This is the address of the receive buffer on each process where the received data will be stored. It should be a single variable or array element capable of storing the received data.
* 1: This parameter specifies the count of items to be received by each process. Here, it's set to 1, indicating that each process will receive one integer (MPI_INT) from the root process.
* MPI_INT: It specifies the data type of the items being received by each process. In this case, it's an integer (MPI_INT).
* 0: This is the rank of the root process that distributes the data. The root process (rank 0) scatters the data to all other processes in the communicator (MPI_COMM_WORLD).
* MPI_COMM_WORLD: This is the communicator that defines the group of processes over which communication occurs. MPI_COMM_WORLD represents the default communicator that includes all processes.

### MPI_Reduce
The MPI_Reduce function in MPI is used for reducing data from all processes into a single result on the root process within a communicator. Here are explanations of the MPI_Reduce function calls with different operations:

1. MPI_Reduce for Maximum Value

``` c
MPI_Reduce(&send_value, &recv_max, 1, MPI_INT, MPI_MAX, 0, MPI_COMM_WORLD);
```

* &send_value: This is the address of the data that each process wants to contribute to the reduction operation. Each process sends its local send_value.
* &recv_max: This is the address of the variable where the maximum value obtained from the reduction will be stored on the root process (rank 0).
* 1: This parameter specifies the count of items being reduced. Here, it's set to 1, indicating a single integer (MPI_INT) to be reduced.
* MPI_INT: It specifies the data type of the items being reduced. In this case, it's an integer (MPI_INT).
* MPI_MAX: This is the reduction operation, which calculates the maximum value among all contributions.
* 0: This is the rank of the root process where the result of the reduction operation will be stored.
* MPI_COMM_WORLD: This is the communicator that defines the group of processes participating in the reduction operation.

2. MPI_Reduce for Minimum Value

``` c
MPI_Reduce(&send_value, &recv_min, 1, MPI_INT, MPI_MIN, 0, MPI_COMM_WORLD);
```
Similar to MPI_MAX, but it uses MPI_MIN as the reduction operation to calculate the minimum value among all contributions.

3. MPI_Reduce for Summation

``` c
MPI_Reduce(&send_value, &recv_sum, 1, MPI_INT, MPI_SUM, 0, MPI_COMM_WORLD);
```

* MPI_SUM: This is the reduction operation that calculates the sum of all contributions.

4. MPI_Reduce for Product

``` c
MPI_Reduce(&send_value, &recv_prod, 1, MPI_INT, MPI_PROD, 0, MPI_COMM_WORLD);
```

* MPI_PROD: This is the reduction operation that calculates the product of all contributions.

### MPI_Allreduce
The MPI_Allreduce function in MPI combines data from all processes within a communicator and distributes the result to all processes. Here's an explanation of the MPI_Allreduce function calls with different operations:

1. MPI_Allreduce for Maximum Value

``` c
MPI_Allreduce(&send_value, &recv_max, 1, MPI_INT, MPI_MAX, MPI_COMM_WORLD);
```

* &send_value: This is the address of the data that each process contributes to the reduction operation. Each process sends its local send_value.
* &recv_max: This is the address of the variable where the maximum value obtained from the reduction will be stored on each process after the operation.
* 1: This parameter specifies the count of items being reduced. Here, it's set to 1, indicating a single integer (MPI_INT) to be reduced.
* MPI_INT: It specifies the data type of the items being reduced. In this case, it's an integer (MPI_INT).
* MPI_MAX: This is the reduction operation, which calculates the maximum value among all contributions from all processes.
* MPI_COMM_WORLD: This is the communicator that defines the group of processes participating in the reduction operation.

2. MPI_Allreduce for Minimum Value

```c 
MPI_Allreduce(&send_value, &recv_min, 1, MPI_INT, MPI_MIN, MPI_COMM_WORLD);
```

Similar to MPI_MAX, but it uses MPI_MIN as the reduction operation to calculate the minimum value among all contributions from all processes.

3. MPI_Allreduce for Summation

```c
MPI_Allreduce(&send_value, &recv_sum, 1, MPI_INT, MPI_SUM, MPI_COMM_WORLD);
```

* MPI_SUM: This is the reduction operation that calculates the sum of all contributions from all processes.

4. MPI_Allreduce for Product

```c
MPI_Allreduce(&send_value, &recv_prod, 1, MPI_INT, MPI_PROD, MPI_COMM_WORLD);
```

* MPI_PROD: This is the reduction operation that calculates the product of all contributions from all processes.

### Sending and Receiving Array

```c
MPI_Send(send_data, ARRAY_SIZE, MPI_AINT, 1, 0, MPI_COMM_WORLD);
MPI_Recv(recv_data, ARRAY_SIZE, MPI_AINT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

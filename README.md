🚀 Overview
This project is a high-performance, multi-threaded TCP server built in C++ from the ground up using low-level Linux system calls (socket, bind, listen). It serves as a proof-of-concept for handling concurrent client connections and real-time message broadcasting.

🛠 Features
Concurrency: Utilizes std::thread to handle multiple client connections simultaneously without blocking.

Protocol Design: Implements a custom message-framing protocol to ensure data integrity during transmission.

Systems Programming: Directly interacts with the Linux kernel using POSIX socket APIs.

Scalability: Designed with a modular architecture to allow future migration to epoll for massive connection scaling.


🏗 Architecture
```mermaid
graph TD
    Client[Client Machine] -->|TCP Connection| Server[TCP Chat Server]
    Server -->|Broadcast| Client1[Client 1]
    Server -->|Broadcast| Client2[Client 2]



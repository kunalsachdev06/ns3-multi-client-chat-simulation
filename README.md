# Multi Client Chatting Simulation using ns-3

## Overview

This project demonstrates **multi-client chatting using UDP communication in the ns-3 network simulator**.
Multiple clients send messages to a server, the server processes the messages and sends acknowledgments back to the clients.

The simulation also measures **basic network performance parameters such as packet size, latency, and packet reception**.

---

## Objective

* Simulate communication between **multiple clients and a server**
* Implement **UDP socket communication**
* Perform **server-side processing of client messages**
* Display server responses on the client side
* Observe **network performance metrics**

---

## Network Topology

```
Client A ----\
               \ 
                ---- Server
               /
Client B ----/
```

### Node Description

| Node   | Role     |
| ------ | -------- |
| Node 0 | Server   |
| Node 1 | Client A |
| Node 2 | Client B |

---

## Network Configuration

| Parameter       | Value      |
| --------------- | ---------- |
| Data Rate       | 5 Mbps     |
| Channel Delay   | 2 ms       |
| Protocol        | UDP        |
| Simulation Time | 15 seconds |

---

## Features

* Multi-client communication
* Server receives packets from multiple clients
* Server processes packet data
* Server sends ACK response
* Clients display server response
* Network performance observation

---

## Server Functionality

The server performs the following operations:

1. Receives messages from clients
2. Calculates packet information:

   * Packet size
   * Time of reception
3. Sends an acknowledgment message back to the client

Example response:

```
ACK | Time: 3.002 s | Size: 19 bytes
```

---

## Client Functionality

Each client:

1. Sends messages periodically to the server
2. Waits for a response
3. Displays the acknowledgment received from the server

Example client message:

```
Hello from CLIENT_A
```

---

## Performance Measurements

The simulation observes the following metrics:

### 1. Latency

The time when the server receives the packet.

```
Latency = Packet Receive Time
```

### 2. Packet Size

Displayed in the server acknowledgment.

Example:

```
Size: 19 bytes
```

### 3. Packet Delivery

Successful packet reception is shown in the server logs.

Example:

```
Server received message from 10.1.1.1
```

---

## How to Run the Simulation

### Step 1: Navigate to ns-3 directory

```
cd ns-3-dev
```

### Step 2: Run the simulation

```
./ns3 run scratch/multi-client-chat
```

---

## Example Output

```
---- Simulation Started ----

Server received message from 10.1.1.1
Server received message from 10.2.1.1

[CLIENT_A] Received -> ACK | Time: 0.0020784 s | Size: 19 bytes
[CLIENT_B] Received -> ACK | Time: 0.0020784 s | Size: 19 bytes

Server received message from 10.1.1.1
[CLIENT_A] Received -> ACK | Time: 3.00208 s | Size: 19 bytes

Server received message from 10.2.1.1
[CLIENT_B] Received -> ACK | Time: 5.00208 s | Size: 19 bytes

---- Simulation Finished ----
```

---

## Files Included

```
multi-client-chat.cc   -> ns-3 simulation source code
output.png             -> simulation output screenshot
README.md              -> project documentation
```

---

## Tools Used

* ns-3 Network Simulator
* C++
* Linux Terminal

---

## Conclusion

This simulation demonstrates how **multiple clients can communicate with a server using UDP sockets in ns-3**.
The server processes incoming messages and returns acknowledgments, allowing observation of **network performance metrics such as latency and packet size**.

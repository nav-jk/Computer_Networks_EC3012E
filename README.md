# UDP Socket Programming in C (Client–Server)

This repository contains a simple implementation of UDP socket programming in C using a client–server model.

- **server.c** → UDP Server
- **client.c** → UDP Client

The server listens on port 8080 and responds to messages sent by the client.

## 📌 Requirements

This project requires a Linux-based operating system, such as:

- Ubuntu
- Debian
- Fedora
- Arch Linux
- Kali Linux
- WSL (Windows Subsystem for Linux)

### Software Requirements

- GCC Compiler
- GNU Make (optional)
- Terminal access

### Install GCC (if not installed)

#### Debian/Ubuntu:
```bash
dsudo apt update
dsudo apt install build-essential
```

#### Fedora:
```bash
dsudo dnf install gcc
```

## 📂 Project Structure
```
.
├── server.c
├── client.c
└── README.md 
```
## ⚙️ How to Compile
Open a terminal in the project directory and run:
### Compile Server
```
gcc server.c -o server
```
### Compile Client
```
gcc client.c -o client 
```
This will generate two executable files: `server` and `client`.
## ▶️ How to Run  
### Step 1: Start the Server 
```bash ./server ```
the server will start and wait for a message from the client.
### Step 2: Run the Client (In a New Terminal) 
```bash ./client ```
available output:
```
> **Server Output:**
> Hello message sent.
> Hello from server.
> **Client Output:**
> Hello message sent.
```
The expected output is shown above.
## 🌐 How It Works 
Here's an overview of how the communication occurs:
a. The server creates a UDP socket.
b. It binds to port 8080.
c. The client sends a message using `sendto()`.
d. The server receives it using `recvfrom()`.
e. The server sends a response back to the client.
highlights of key system calls used include:
definition of functions: `socket()`, `bind()`, `sendto()`, `recvfrom()`.
## ⚠️ Important Notes 
To ensure proper operation:
a. Both programs must use the same PORT number.
b. Ensure port 8080 is not already in use.
c. If testing on the same machine, communication happens via localhost.
d. Firewall rules may block UDP traffic on some systems.

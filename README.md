# Concurrent TCP Chat Server in Rust

## Overview
This project implements a multi-client chat server using TCP sockets and concurrent connection handling.  
It simulates a basic real-time communication service similar to messaging backends, focusing on network behaviour, session management and robustness against disconnections.

The objective was to understand how application-layer protocols operate over TCP and how servers handle multiple simultaneous clients.

---

## Features
- Multi-user connection handling
- Real-time message broadcasting
- User authentication
- Session management
- Graceful disconnection handling
- Error handling for network failures

---

## Architecture
Client–Server architecture over TCP sockets.

Each client connects to the server, authenticates and joins a shared communication channel.  
The server manages active sessions and distributes incoming messages to all connected users.

---

## Technologies
- Rust
- TCP sockets
- Multithreading / concurrency
- Client-server architecture

---

## How to Run

### Start server
```bash
cargo run --bin server

Chat Client in Java
A lightweight, terminal-based network application that acts as the client side of a 1-to-1 TCP connection. This project utilizes Java's native Socket API to connect to a running server and engage in synchronous, bidirectional text communication.

Features
TCP Client Connection: Establishes a socket connection to a specific host (localhost) and port (5000).

Console-Driven Input: Captures user keystrokes from standard input (System.in) using a BufferedReader and forwards them across the network.

Synchronous Flow: Follows a strict, turn-based messaging cycle (Client writes -> Client waits for server reply -> Server replies -> Client writes again).

Tech Stack & Prerequisites
Language: Java (JDK 8 or higher)

Networking Protocol: TCP (Transmission Control Protocol)

Target Port: 5000

Target Server: Requires a running TCP server (like ChatServer.java) to establish a connection.

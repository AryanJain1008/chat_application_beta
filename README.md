# Chat_Application
Chat Application
Overview

This project is a real-time chat application developed using Java. It utilizes Socket Programming to establish communication between a client and a server. The application includes a graphical user interface (GUI) built using Java Swing, enabling users to exchange messages over a network in real time.

Features
Real-time bidirectional communication between client and server
Graphical user interface using Java Swing
Message display with timestamps
Scrollable chat window with automatic scrolling functionality
Multithreaded implementation to handle concurrent message transmission and reception
Technologies Used
Java
Java Swing (GUI)
Socket Programming
Multithreading
Working Principle

The server application listens on a specified port and waits for incoming client connections. The client connects to the server using the appropriate IP address and port number. Once the connection is established, both the client and server can send and receive messages simultaneously using input and output streams. Multithreading is employed to ensure that message reception does not block the user interface.

Execution Instructions
Run the server program (Server.java) to initiate the server and wait for incoming connections.
Run the client program (Client.java) to establish a connection with the server.
Once connected, users can exchange messages in real time through the interface.
Future Enhancements
Support for multiple clients
Improved graphical user interface
File sharing capabilities
User authentication and encryption for secure communication
Author

Aryan Jain

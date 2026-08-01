# 💬 Real-Time Chat Application (Java)

A **Java-based Real-Time Chat Application** that enables multiple users to communicate instantly using **Socket Programming** and **Multithreading**. This project follows a client-server architecture and allows users to send and receive messages in real time.

## 📌 Project Overview

This application demonstrates how real-time communication works using Java networking concepts. A server manages multiple clients, and connected users can exchange messages instantly through TCP socket connections.

The complete application is implemented in a **single Java file** for easy understanding and execution.

## 🚀 Features

- Real-time text messaging
- Client-server communication
- Multiple client support
- Server manages connected users
- User join notifications
- User disconnect handling
- Multithreading for simultaneous communication
- Console-based chat interface

## 🛠️ Technologies Used

- Java
- Socket Programming
- TCP/IP Networking
- Multithreading
- Java Input/Output Streams
- Git & GitHub

## 📂 Project Structure

```
RealTimeChatApplication/
│
├── RealTimeChatApplication.java
├── README.md
└── .gitignore
```

## 🏗️ Application Components

### Server
- Creates a server socket
- Accepts client connections
- Manages connected users
- Broadcasts messages

### Client
- Connects to the chat server
- Sends messages
- Receives messages from other users

### Client Handler
- Handles individual client communication
- Runs each client in a separate thread

## ▶️ How to Run

### 1. Clone Repository

```bash
git clone https://github.com/your-username/real-time-chat-application-java.git
```

### 2. Compile the Program

```bash
javac RealTimeChatApplication.java
```

### 3. Start Server

Run the program:

```bash
java RealTimeChatApplication
```

Select:

```
1. Start Server
```

### 4. Connect Clients

Open new terminals and run:

```bash
java RealTimeChatApplication
```

Select:

```
2. Join Chat
```

Run multiple clients to test real-time communication.

## 💻 Sample Output

### Server

```
===== Real Time Chat Application =====

Choose option: 1

Chat Server Started...
Waiting for clients...

New user connected
```

### Client

```
Choose option: 2

Enter your name:
Rahul

Rahul joined the chat

Hello everyone!
```

Another user receives:

```
Rahul: Hello everyone!
```

## 🔮 Future Enhancements

- Graphical User Interface using JavaFX/Swing
- User login and registration
- Private one-to-one messaging
- File sharing
- Image sharing
- Message encryption
- Chat history storage
- Database integration
- Spring Boot WebSocket implementation
- Mobile application support

## 🎯 Learning Outcomes

This project demonstrates:

- Java networking concepts
- Socket programming
- Client-server architecture
- Multithreading
- Real-time communication design
- Input/output stream handling

## 🤝 Contributing

Contributions are welcome. Feel free to fork this repository and submit improvements.

## 📄 License

This project is licensed under the MIT License.

## 👨‍💻 Author

keerthi

⭐ If you find this project useful, consider giving it a star on GitHub!

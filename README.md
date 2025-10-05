# 💬 Python Chat Application (Client–Server with File Sharing & Database)

This project is a **multi-client chat application** built with **Python sockets**, supporting **real-time messaging**, **file transfer**, and **user tracking with SQLite**.  
It consists of three main modules: `server.py`, `client.py`, and `database.py`.

---

## ⚙️ Features

### 🧠 Core Functionality
- Multi-client chat system using **TCP sockets**
- Real-time message broadcasting
- File transfer between clients
- Automatic saving of all messages and users to **SQLite database**
- Online/offline user tracking
- Thread-safe communication using locks
- Detailed debug and error handling

---

## 🗃️ Components

### 🖥️ `server.py`
- Handles client connections and message broadcasting  
- Receives and redistributes files to all connected clients  
- Logs all messages and files into the database  
- Tracks user online/offline status  

### 💾 `database.py`
- Initializes and manages a **SQLite** database (`chat.db`)  
- Stores:
  - User information (username, IP, port, status)
  - Messages and file transfers (with timestamps)
- Provides helper functions:
  - `add_or_update_user()`
  - `set_user_offline()`
  - `save_message()`
  - `get_online_users()`

### 💻 `client.py`
- Connects to the server and communicates via sockets  
- Allows users to:
  - Send and receive text messages  
  - Upload and download files  
  - Receive system messages and errors  
- Supports commands like:
  - `exit` → disconnect  
  - `sendfile <filename>` → send a file to all users  

---

## 🚀 How to Run

### 🧩 Step 1 — Start the Server
```bash
python server.py
```

The server will automatically initialize the SQLite database (`chat.db`) and start listening for clients.

### 🧩 Step 2 — Run the Client
```bash
python client.py
```

- Enter your username when prompted.  
- You can then chat or send files.  
- Example:
  ```
  Hello everyone!
  sendfile photo.png
  ```

---

## 🧰 Requirements
Install the dependencies (only standard Python libraries are needed):
```bash
pip install sqlite3
```
*(Note: `socket`, `threading`, `os`, `json`, and `datetime` are built-in Python libraries.)*

---

## 📂 Project Structure
```
📁 chat-app/
│
├── server.py      # Chat server handling connections and file transfer
├── client.py      # Chat client interface
├── database.py    # SQLite database management
└── chat.db        # Auto-generated SQLite database
```

---

## 📊 Database Schema

### 🧍 Users Table
| Column      | Type    | Description               |
|--------------|----------|---------------------------|
| username     | TEXT PK  | Unique username           |
| ip_address   | TEXT     | Client IP address         |
| port         | INTEGER  | Client port number        |
| status       | TEXT     | 'online' or 'offline'     |

### 💬 Messages Table
| Column       | Type    | Description                 |
|---------------|----------|-----------------------------|
| id            | INTEGER  | Auto-incremented ID         |
| sender_id     | TEXT     | Sender’s username           |
| content       | TEXT     | Message or file info        |
| timestamp     | TEXT     | Time message was sent       |
| receiver_ids  | TEXT     | JSON list of recipients     |

---

## 👤 Author
**Amir Mohammad Zafari**

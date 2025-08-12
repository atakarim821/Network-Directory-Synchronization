# Networked Directory Synchronization (Server–Client)

## 📌 Overview
This project implements a **networked directory synchronization application** using **TCP sockets** and **multithreading** in C, with Linux’s **inotify API** for monitoring file system changes.  
It consists of:
- **Server Component** (`server.c`)  
- **Client Component** (`client.c`)  

The server monitors a designated **sync directory** and broadcasts updates to multiple connected clients.  
Each client maintains a **mirrored local directory** while excluding file types listed in its **ignore list**.

---

## 🛠 Features
- **Directory monitoring** with Linux’s `inotify` API.
- **Recursive watching** of all subdirectories.
- Detects **file and directory creation, deletion, and movement** (not modifications).
- **Multi-client support** (up to `max_clients` as specified in command line).
- **Ignore list support** – clients specify file extensions to exclude from syncing.
- **File transfer** over TCP to keep client directories up-to-date.
- **Multithreaded design** for handling directory watching and client communication concurrently.

---

## 📂 Project Structure
```
.
├── client.c          # Client-side implementation
├── server.c          # Server-side implementation
├── ignore.txt        # Sample ignore list file (.mp4,.exe,.zip)
├── C1/               # Sample client sync directory
│   ├── ping.c
│   └── testing/
├── S1/               # Sample server sync directory
│   ├── assignment1/ex3/output.txt
│   ├── ping.c
│   ├── pingpong.c
│   ├── test/hello.c
│   ├── test.exe
│   └── testing/
```

---

## 🚀 Usage

### **1️⃣ Compile**
```bash
gcc server.c -o syncserver -pthread
gcc client.c -o syncclient -pthread
```

---

### **2️⃣ Run Server**
```bash
./syncserver path_to_local_directory port max_clients
```
**Example:**
```bash
./syncserver ./S1 8080 5
```
- `path_to_local_directory` → Server sync folder.
- `port` → TCP port for listening.
- `max_clients` → Maximum number of clients allowed.

---

### **3️⃣ Run Client**
```bash
./syncclient path_to_local_directory path_to_ignore_list_file
```
**Example:**
```bash
./syncclient ./C1 ./ignore.txt
```
- `path_to_local_directory` → Client’s local sync folder.
- `path_to_ignore_list_file` → Text file containing comma-separated extensions to ignore (e.g., `.mp4,.exe`).

---

## 🖥 Example Workflow
1. **Server** starts watching `S1/` directory.  
2. **Client** connects with its ignore list.  
3. **User** creates a new file in `S1/test/hello.c`.  
4. Server detects the creation and sends the file to all connected clients (unless ignored).  
5. Clients update their `C1/` directories accordingly.

---

## 📌 Notes
- Only **terminal operations** (`mv`, `cp`, `rm`) should be used to create, move, or delete files in the sync directory during testing.
- **File modifications** are not tracked in this assignment.

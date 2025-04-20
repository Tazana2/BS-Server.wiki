### Content:
[[Server Documentation]]

---

## 📁 Project Structure

```
src/
├── game_logic/        # Game logic: attacks, boards, ships
├── game_models/       # Data models: players and registry
├── networking/        # Networking and communication protocol
│   └── protocol/      # BSProtocol implementation
├── utils/             # Auxiliary functions (logs, strings)
├── main.c             # Entry point
└── Makefile           # Build automation
```

---

## ⚙️ Compilation

Make sure `gcc` is installed. Then, from the `src/` directory:

```bash
make
```

This will create the `server` executable.

---

## 🚀 Running

```bash
./server <ip> <port> <path_to_log_file>
```

The server will start listening for connections on the IP and port and will describe all the server actions in the log file.

---
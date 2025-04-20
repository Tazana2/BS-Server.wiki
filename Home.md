## 📝 Content
- [Protocol Documentation](https://github.com/Tazana2/BS-Server/wiki/BSProtocol-Documentation)
- [Server Documentation](https://github.com/Tazana2/BS-Server/wiki/BSProtocol-Documentation)
- [Project Structure](#-project-structure)

---
## 📁 Project Structure

```
src/
├── game_logic/        # Game rules (attacks, boards, ships)
├── game_models/       # Player structures and hashtable management
├── networking/        # Connection setup, sockets, polling
│   └── protocol/      # BSProtocol implementation
├── utils/             # Utilities (logging, string helpers)
├── main.c             # Entry point
└── Makefile           # Build configuration
```
## Introduction

This document provides a comprehensive overview of the Battleship Server component developed in C, designed to manage multiplayer Battleship matches through a custom protocol known as [BSProtocol](https://github.com/Tazana2/BS-Server/wiki/BSProtocol-Documentation). This server is responsible for handling player connections, coordinating game sessions, and enforcing the rules and communication structure defined by the protocol.

The Battleship Server was developed as part of a university project, where reliability, modularity, and clarity were key goals. The implementation follows structured programming practices and separates responsibilities into different components for networking, user management, game logic, and protocol interpretation. This modular approach simplifies maintenance and promotes code reuse.

This document serves as a technical reference for the server’s architecture, functionality, dependencies, and its role within the Battleship ecosystem. While it assumes familiarity with C programming, it aims to be accessible to developers looking to understand or extend the system.

## Scope

The server is designed to:
1. Handle multiple simultaneous client connections using the poll() system call for efficient I/O multiplexing.
2. Interpret and respond to BSProtocol messages from clients.
3. Manage player sessions, authentication, and logout.
4. Coordinate and enforce the game flow including invitations, ship placement, attack handling, turn management, and game termination.
5. Maintain game state in memory.
6. Log server activity to an external file for debugging and auditing.

The server does not:
1. Persist user or game data across sessions.
2. Provide graphical output.
3. Implement advanced security features like encryption.

## System requirements

### Compatible Operating Systems

The server has been developed and tested exclusively on `Linux` operating systems. Its functionality on other environments such as Windows or macOS is not guaranteed, although its portable nature and use of standard libraries may allow adaptations with minimal modifications.

### Programming Language Used

The server has been implemented in the C programming language.

### Dependencies

* Standard C libraries: `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`, `<poll.h>`, `<sys/socket.h>`, `<netinet/in.h>`, `<arpa/inet.h>`

### Build Tools

* GCC or Clang (tested with gcc)
* Make

## Compilation

To compile the project, run:

```bash
make
```

Or compile manually:

```bash
gcc -o server src/server.c \
    src/request_handler.c \
    src/networking/protocol/BSProtocol.c \
    src/networking/socket_utils.c \
    src/game_logic/game.c \
    src/game_models/player.c \
    src/game_models/hashtable.c \
    -Iinclude -Wall -Wextra
```

## Running the Server

To launch the server, use the following syntax:

```bash
./server <ip> <port> <path_to_log_file>
```

Example:

```bash
./server 127.0.0.1 8080 server_log.txt
```

The server will bind to the provided IP and port, accept incoming client connections, and store logs in the specified file.

## Responsibilities

### Connection Handling

* Accepts multiple client connections using non-blocking sockets and poll().

* Each connection is managed through a file descriptor.

* Disconnects invalid clients.

### Request Dispatching

* Parses incoming messages with `parse_message()`.

* Delegates message handling to `handle_request()` in request_handler.c.

* Each request is processed depending on its message type: login, logout, invite, attack, etc.

### User and Game Management

* Players are stored in a hashtable structure (game_models/).

* Each player maintains their game state.

* Games are initiated by mutual agreement through invitations.

* The server enforces turn-based interaction.

### Logging

* All relevant events are logged to the provided log file.

* Includes connections, disconnections, requests, errors, and game results.

## Design Principles

* Modular code organization.

* Clear separation of responsibilities.

* Centralized protocol parsing and serialization.

* Stateless communication design where the server orchestrates game logic.

## Limitations

* No data persistence: Server resets user and game data on each restart.

* No TLS or encryption.

* Only supports 1 vs 1 matches.

* Built and tested exclusively on Linux.

## Future Improvements

* Add persistent storage using files or a database.

* Support for encrypted connections (e.g., OpenSSL).

* Implement a timeout system for inactive players.

* Add unit tests and code coverage analysis.

* Introduce admin commands for monitoring and managing users.

## Conclusion

The Battleship Server is a robust, educational project that demonstrates the integration of network communication, custom protocol handling, and modular system architecture using C. It successfully enables multiplayer interaction through a structured, well-defined flow of messages while promoting best practices in software design and documentation. The modular nature of the server makes it suitable for enhancements and learning purposes in network programming.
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

## Communication Flow

This is the normal communication flow within the server using the protocol, illustrated through a sequence diagram. This diagram visualizes the interactions step-by-step and does not contemplate error scenarios, which are discussed in the next section.

#### Sequence Diagram

![Diagrama de secuencia](https://github.com/user-attachments/assets/454b0783-6cfd-45e2-904e-14b749a58b3f)

In the sequence diagram you can see how communication works between two users who want to play a game. Key events such as user login (LOGIN), invitation sending (INVITE_SEND), game start (GAME_START), and attack exchanges (ATTACK / ATTACK_RESULT) are represented. This diagram provides a clear visualization of the order of actions and how turn-taking is managed between players through the server.

#### State Diagram
![Diagrama de estados](https://github.com/user-attachments/assets/5665c803-842b-42a4-9005-f78a72038dbd)

This state diagram shows the different states a player goes through while interacting with the protocol (although the server does not have a record of these states, this is just for explaining the process), from connecting to the server to completing a game. States include Disconnected, Connected, Waiting for Invitation, In Game, and Game Over. Transitions between states are triggered by specific protocol events such as receiving an invitation or ending a match. This model helps to understand the logical flow of the game and how the protocol governs each user’s behavior.

#### Component Diagram

![Diagrama de componentes](https://github.com/user-attachments/assets/718759ef-ef31-43f0-93c5-362e2f211578)

It includes the main components of both the client and the server, such as networking, models, logic and utilities. Dependencies between components are indicated via connectors, showing how they interact internally to interpret and handle protocol messages. This diagram facilitates the understanding of the system's architecture and the relationships between its modules.

### Error handling

The following sequence diagram illustrates how the server handles situations where a message does not reach the client or arrives corrupted. In such cases, the client maintains an internal timer to wait for the expected message. If the response does not arrive within the expected time frame, the client automatically resends the request to ensure proper communication. This mechanism applies to all types of messages—whether from server to client or client to server—since it is the client who is responsible for waiting and verifying responses.

![Diagrama de secuencia(1)](https://github.com/user-attachments/assets/c2a4586f-b630-4841-a39a-1a2e9235f585)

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
## Introduction

This document aims to provide a detailed description of the BSProtocol (BattleShip Protocol), a communication protocol specifically designed for the development of the classic Battleship game in the context of a university project. This protocol establishes the rules and structures necessary to enable interaction between two players through structured, concurrent, orderly, and understandable communication at both ends.

BSProtocol was created as a solution to the need for a clear set of messages that allow the simulation of game actions in a digital environment, where there is no graphical interface, but rather communication based on instructions and responses. The protocol was designed to be simple, efficient, and easy to implement, taking into account the limitations of the academic setting and the time available for its development.

During the development of this protocol, principles of software design, system communication, and data organization were applied, which made it possible to build a robust tool for the transmission of key game information, such as ship placement, attacks, responses to those attacks, and the detection of victory conditions.

This document is intended to serve as a technical reference for understanding how the protocol works, as well as a guide for its implementation, testing, and evaluation. Additionally, it provides concrete examples, message format details, and the overall flow of communication between players.

## Scope

The BSProtocol is specifically designed to manage communication between two instances of the Battleship game developed in separate environments. Its scope is limited to the transmission, reception, and validation of essential messages for the game's functionality, excluding graphical elements and advanced security mechanisms.

The protocol covers the following aspects:

1. Login: Allows a user to log in by providing a username within the game.
2. View connected users list.
3. Invitation system between connected users.
4. Ship placement: Defines the format to transmit the position and orientation of each ship through automatic generation.
5. Attacks: Allows sending attack coordinates, interpreted by the receiver as attempts to hit.
6. Attack responses: Establishes how to inform the attacker whether the shot was a hit, a miss, or if a ship was sunk.
7. Security against possible message tampering.
8. Game termination: Covers the orderly closure of the session and the confirmation of results.
9. Error handling through acknowledgment messages.
10. Logout when the user chooses to exit.

The protocol does not include features such as:

1. Multiplayer communication involving more than two players.

2. Data persistence or game saving.

The BSProtocol is intended for use in an educational context, and although its structure allows for scalability and modifications, its current implementation is aimed at academic projects with the purpose of learning and demonstrating fundamental concepts of system-to-system communication.

## System requirements

### Programming Language Used

The BSProtocol has been implemented in the C programming language, chosen for its efficiency, speed, low-level hardware control, and ease of communication through sockets and custom data structures.

### Dependencies

The protocol uses the following standard C libraries:

* <stdio.h>: For standard input and output.

* <string.h>: For handling character strings.

* "bs_protocol.h": A custom header file where structures, enumerations, and constants related to the protocol are defined.

### Compatible Operating Systems

The protocol has been developed and tested exclusively on `Linux` operating systems. Its functionality on other environments such as Windows or macOS is not guaranteed, although its portable nature and use of standard libraries may allow adaptations with minimal modifications.

## Protocol specifications

### General Message Structure

All messages sent through the protocol follow a text-based structure, separated by a vertical bar (|) delimiter, and ending with <EOF>, which stands for End Of Format.

The general structure is:

_"MESSAGE_TYPE" | "DATA" <EOF>_

* MESSAGE_TYPE: An uppercase string representing the action or type of message.

* DATA: Additional information such as usernames, coordinates, responses, etc. It can be an empty string if the message does not require data.

## Message Types

### Session Messages

* LOGIN: The client requests to log in.

* LOGOUT: Logs out the client

* USER_LIST: The client requests the list of active users.

### Invitation Messages

* INVITE_SEND: The client invites another user to play.

* INVITE_RECEIVE: The server notifies the receiver that he got an invitation.

* INVITE_REPLY: Confirmation from the invited user that the invitation was received.

* INVITE_RESULT: The inviting user receives the response from the invited player this may be an acceptance or rejection.

### Gameplay Messages

* GAME_START: Signal to start the game.

* TURN: Indicates it is a player's turn.

* PLACE_SHIPS: Place the ships in a random position.

* ATTACK: The attacking player performs an attack on a coordinate.

* ATTACK_RESULT: Response to the attack, indicating whether it was a hit, miss, or if a ship was sunk.

* GAME_OVER: Indicates that the game is over and who won.

* SURRENDER: The player request to surrender.

### Status and Control Messages

* OK: Indicates an operation was successfully completed. Sent from the server to the client.

* ERROR: An error occurred; contains a message describing the error.

* UNKNOWN: The received message type is not recognized by the protocol.

### Serialization Format

The protocol defines the function serialize_message() to convert a BSMessage structure into a string ready to be sent over the network. The function ensures that the message is readable by the server.

### Deserialization Format

The function parse_message() interprets a received message and transforms it back into a BSMessage structure.

## Command table

| Message Type         | Description                                                | Direction           |
|----------------------|------------------------------------------------------------|---------------------|
| **Session Messages** |                                                            |                     |
| `MSG_LOGIN`          | User login request                                         | Client → Server     |
| `MSG_LOGOUT`         | User logout request                                        | Client → Server     |
| `MSG_USER_LIST`      | Request list of connected users                            | Client → Server     |
| **Invitation Messages** |                                                         |                     |
| `MSG_INVITE_SEND`    | Send game invitation to another user                       | Client → Server     |
| `MSG_INVITE_RECEIVE` | Notify user they’ve received an invitation                 | Server → Client     |
| `MSG_INVITE_REPLY`   | Accept or reject invitation                                | Client → Server     |
| `MSG_INVITE_RESULT`  | Notify sender of invitation result                         | Server → Client     |
| **Gameplay Messages**|                                                            |                     |
| `MSG_GAME_START`     | Begin the game session                                     | Server → Clients    |
| `MSG_PLACE_SHIPS`    | Place ships automatically                                  | Client → Server     |
| `MSG_ATTACK`         | Send attack coordinates                                    | Client → Server     |
| `MSG_ATTACK_RESULT`  | Return result of attack (hit, miss, sink)                  | Server → Clients    |
| `MSG_TURN`           | Notify player it’s their turn                              | Server → Clients    |
| `MSG_SURRENDER`      | Player surrenders the game                                 | Client → Server     |
| `MSG_GAME_OVER`      | Notify game has ended and declare winner                   | Server → Clients    |
| **Status & Control** |                                                            |                     |
| `MSG_OK`             | Operation was successful                                   | Server → Client     |
| `MSG_ERROR`          | Operation failed or invalid request                        | Server → Client     |
| `MSG_UNKNOWN`        | Unrecognized command received                              | Server → Client     |

### Conclusions

The development of the BSProtocol demonstrated the importance of well-defined communication structures in the implementation of multiplayer systems, even in a context as constrained as an academic project. By establishing a clear message format, structured sequences, and defined roles for both client and server, it was possible to simulate an entire Battleship game purely through textual exchanges.

Throughout the protocol's design, we applied fundamental principles of software engineering, network communication, and state management, which allowed us to build a reliable and understandable protocol that ensures orderly interaction between two players. The integration of serialization, error handling, and game state management further contributed to the robustness and fluidity of the system.

In addition, the creation of visual support such as sequence diagrams, state diagrams, and component diagrams allowed us to better understand and validate the logic behind the interactions and transitions, improving maintainability and future scalability.

Finally, this project reinforced the value of planning and protocol design before implementation, especially in distributed systems where miscommunication can easily lead to desynchronization or failure. The BSProtocol serves as a strong foundation for educational games and may be expanded in future iterations with additional features like data persistence, multi-user support, or security layers.
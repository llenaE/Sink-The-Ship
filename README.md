# Sink the ship — Real-Time Multiplayer Battleship

A real-time multi-user web application for playing **Battleship (*Sink the Ship*)**, built for a software architecture and engineering project[cite: 1, 2].

## Key Features
* **Multiple Concurrent Games:** Supports simultaneous play and observation across multiple independent game sessions for disjoint user groups[cite: 1, 2].
* **Pessimistic Locking & Real-Time Updates:** The first client in a game session receives `read-write` privileges, while other clients observe updates in real time (`read-only`). When the active client leaves or closes the session, editing rights automatically transfer to the next waiting client[cite: 1].
* **Role-Based Visualization:** Renders board elements differently depending on whether the user is the board owner, opponent, or spectator[cite: 2].
* **State-Driven Constraints:** Enforces valid actions and state transitions based on the current game phase (`Placement`, `InProgress`, `Finished`)[cite: 2].
* **Asynchronous Messaging & Persistence:** Distributes domain events via **RabbitMQ** and **WebSockets**, paired with a dedicated persistence consumer that stores game state, moves, and history in a relational database through an ORM[cite: 1].
* **Domain Design Patterns:** Implements behavioral and structural patterns (such as *State*, *Command*, and *Observer*) inside the core domain layer[cite: 2].

## Tech Stack
* **Backend:** NestJS (TypeScript), WebSockets (Socket.IO)
* **Frontend:** React (TypeScript)
* **Message Broker:** RabbitMQ
* **Database & ORM:** PostgreSQL, TypeORM[cite: 1, 2]

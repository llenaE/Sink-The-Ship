# Sink The Ship — Real-Time Multiplayer Battleship

**Sink The Ship** is a real-time multiplayer web application for playing **Battleship**, designed around an event-driven architecture and clean domain modeling.

The application supports multiple simultaneous game rooms for independent user groups, enabling both active players to connect to a match in real time.

Under the hood, the backend is built with **NestJS** and **WebSockets** for low-latency client communication, paired with **RabbitMQ** for asynchronous event distribution across rooms and a dedicated persistence consumer that stores game state and move history in **PostgreSQL** via **TypeORM**, while the interactive client interface is built with **React**.

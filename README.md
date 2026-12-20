<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Multithreaded Chat Service: Spring Boot backend with a worker thread pool" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java_17-08070D?style=for-the-badge&logo=openjdk&logoColor=FBBF24" alt="Java 17" />
  <img src="https://img.shields.io/badge/Spring_Boot_3-08070D?style=for-the-badge&logo=springboot&logoColor=6DB33F" alt="Spring Boot 3" />
  <img src="https://img.shields.io/badge/Multithreading-08070D?style=for-the-badge&logo=openjdk&logoColor=38BDF8" alt="Multithreading" />
  <img src="https://img.shields.io/badge/Spring_Data_JPA-08070D?style=for-the-badge&logo=hibernate&logoColor=BCAE79" alt="Spring Data JPA" />
  <img src="https://img.shields.io/badge/MySQL-08070D?style=for-the-badge&logo=mysql&logoColor=4479A1" alt="MySQL" />
</p>

A backend-only **chat service** built with **Spring Boot**. Clients send messages through a REST API. Each message is handed to a **fixed pool of 10 worker threads** (`ExecutorService`), which saves it to **MySQL** through **Spring Data JPA**. The HTTP request returns straight away while the database write happens in the background. There is no frontend; all testing was done with **Postman**.

## ✨ Features

- **Concurrent message handling:** an `ExecutorService` with 10 threads processes messages, so many users can send at the same time without blocking request threads
- **REST API** with JSON request and response bodies
- **Persistence** in MySQL using JPA / Hibernate, with the schema created automatically
- **Layered MVC design:** Controller → Service → Repository → Entity
- Each worker logs which thread handled the message, so the concurrency is visible in the console:
  ```
  [pool-1-thread-3] aman: hello everyone
  [pool-1-thread-4] riya: hi aman!
  ```

## 🧵 How a message flows

```mermaid
sequenceDiagram
    participant C as Client (Postman)
    participant CT as ChatController
    participant S as ChatServices
    participant P as Thread pool (10 workers)
    participant DB as MySQL (chatdb)
    C->>CT: POST /chat/send {"user", "message"}
    CT->>S: sendMessage(user, message)
    S->>P: executor.submit(task)
    CT-->>C: 200 "Message saved"
    P->>DB: repository.save(MessageEntity)
    C->>CT: GET /chat/messages
    CT->>DB: findAll()
    DB-->>C: 200 [ messages... ]
```

## 🔌 API endpoints

Base URL: `http://localhost:6400`

| Method | Endpoint | Body | Description |
|---|---|---|---|
| `POST` | `/chat/send` | `{"user": "...", "message": "..."}` | Queue a message to be saved by a worker thread |
| `GET` | `/chat/messages` | none | Get every stored message |

**Send a message**

```bash
curl -X POST http://localhost:6400/chat/send \
  -H "Content-Type: application/json" \
  -d '{"user": "aman", "message": "hello everyone"}'
# Message saved
```

**Read the chat history**

```bash
curl http://localhost:6400/chat/messages
```

```json
[
  { "id": 1, "userName": "aman", "message": "hello everyone" },
  { "id": 2, "userName": "riya", "message": "hi aman!" }
]
```

## 🗃️ Data model

`messages` table:

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | Primary key, auto-increment |
| `userName` | `String` | Who sent the message |
| `message` | `String` | Message text |

## 🚀 Run locally

**You need:** JDK 17+ and MySQL 8.

1. Create the database:
   ```sql
   CREATE DATABASE chatdb;
   ```
2. Put your MySQL username and password in `src/main/resources/application.properties`.
3. Start the app:
   ```bash
   git clone https://github.com/deepak5671/chatapp-using-springboot-restapi-and-java-multithreading.git
   cd chatapp-using-springboot-restapi-and-java-multithreading
   ./mvnw spring-boot:run        # on Windows: mvnw.cmd spring-boot:run
   ```
4. The API runs on **http://localhost:6400**.

## 📁 Project structure

```
src/main/java/com/deep/chatapp/
├── MychatappApplication.java        # entry point
├── controller/ChatController.java   # REST endpoints
├── services/ChatServices.java       # thread pool + business logic
├── entity/MessageEntity.java        # JPA entity
└── repository/MessageRepository.java
```

## 🛣️ Roadmap

- [ ] Add a timestamp and a receiver / chat room to each message
- [ ] Shut down the thread pool cleanly when the app stops (`@PreDestroy`)
- [ ] Push new messages to clients in real time with WebSockets
- [ ] Validate input and return proper error responses
- [ ] Add unit tests for the service layer

---

<p align="center">
  Made by <a href="https://github.com/deepak5671"><b>Deepak Kumar</b></a> ·
  <a href="https://www.linkedin.com/in/deepak-kumar-937166269/">LinkedIn</a> ·
  <a href="mailto:deepak183654@gmail.com">Email</a>
</p>

# 🛠️ Microservices Project with Flask, PostgreSQL, Redis, and Docker Compose

This project demonstrates a **microservices-based architecture** using Python Flask APIs with inter-service communication, caching, and container orchestration.

- 📦 `user-service` – Handles user registration, listing, and deletion using PostgreSQL  
- 🚀 `data-service` – Fetches users by name from `user-service`, caches results with Redis

Built with **Docker Compose**, it showcases real-world patterns like service discovery, caching, healthchecks, and persistent storage.

---

## 🔧 Tech Stack

| Layer              | Tech                     |
|-------------------|--------------------------|
| API Framework      | Flask (Python)           |
| Database           | PostgreSQL               |
| Caching Layer      | Redis                    |
| Containerization   | Docker, Docker Compose   |
| API Communication  | REST (requests module)   |
| Service Discovery  | Docker Network           |

---

## ⚙️ Architecture

```text
              ┌─────────────────────┐
              │   data-service      │
              │  (Flask + Redis)    │
              └────────┬────────────┘
                       │
                       ▼
              ┌─────────────────────┐
              │   user-service      │
              │  (Flask + PostgreSQL)│
              └────────┬────────────┘
                       │
                       ▼
               ┌──────────────┐
               │  PostgreSQL  │
               └──────────────┘

Redis handles caching of `/user/<name>` lookups to reduce DB/API calls.
````

---

## 🚀 How to Run the Project

### 1. ✅ Clone the Repo

```bash
git clone https://github.com/abhi-gadge1773/your-repo-name.git
cd your-repo-name
```

### 2. ✅ Build and Start Services

```bash
docker compose up --build
```

All services (`user-service`, `data-service`, `postgres`, `redis`) will spin up on a shared Docker network.

---

## 📂 Project Structure

```
.
├── docker-compose.yml
├── init.sql
├── user-service/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app.py
├── data-service/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app.py
```

---

## 🧪 API Endpoints

### 📘 `user-service` – `localhost:5000`

| Method   | Endpoint         | Description           |
| -------- | ---------------- | --------------------- |
| `POST`   | `/register`      | Register a new user   |
| `GET`    | `/users`         | Get all users         |
| `DELETE` | `/delete/<name>` | Delete a user by name |

Example:

```bash
curl -X POST http://localhost:5000/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Abhijeet", "email":"abhi@example.com"}'
```

---

### 📗 `data-service` – `localhost:5001`

| Method | Endpoint       | Description                      |
| ------ | -------------- | -------------------------------- |
| `GET`  | `/user/<name>` | Get user info (uses Redis cache) |

Example:

```bash
curl http://localhost:5001/user/Abhijeet
```

* First call: returns `cached: false`
* Second call: returns `cached: true` (from Redis)

---

## 🔁 Redis Caching Logic

* When you request `/user/<name>`:

  1. It first checks if the data is in Redis.
  2. If not, it calls the `user-service` to get the full user list.
  3. It finds the user and stores the result in Redis for faster future access.
  4. Subsequent requests are served from Redis instantly!

---

## 🗃️ PostgreSQL Setup

The schema is initialized using `init.sql`:

```sql
CREATE TABLE IF NOT EXISTS users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL
);
```

---

## 🧼 Clean Up

To stop and remove all containers and volumes:

```bash
docker compose down -v
```

---

## 🤝 Contribution

Feel free to fork, improve, and submit pull requests. Suggestions are always welcome!

---

## 📬 Contact

**Abhijeet Gadge**
🔗 [LinkedIn](https://www.linkedin.com/in/abhijeetgadge/)
🐙 [GitHub](https://github.com/abhi-gadge1773)
📧 [abhijeetgadge100@gmail.com](mailto:abhijeetgadge100@gmail.com)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

```

---


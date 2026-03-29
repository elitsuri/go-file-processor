# Go File Processor

> Async file processing service with Go, S3, and worker pools

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Go, Chi, PostgreSQL, sqlx

## 🏗️ Architecture
Backend service with Go, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/go-file-processor
cd go-file-processor

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```

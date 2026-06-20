Welcome to the chess-platform wiki!
# Chess Platform Documentation

Welcome to the official documentation for the **Chess Platform**. This project is a production-ready, full-stack chess application built with modern engineering standards.

## 📌 Project Overview
The Chess Platform is designed to provide a high-performance, real-time chess experience. It leverages **Hexagonal Architecture** on the backend and a **Component-Driven** approach on the frontend to ensure scalability and maintainability.

## 📖 Table of Contents
1. [Getting Started](#-getting-started)
2. [Architecture](#-architecture)
3. [Tech Stack](#-tech-stack)
4. [Backend API Documentation](#-backend-api-documentation)
5. [Frontend Structure](#-frontend-structure)
6. [Deployment & Infrastructure](#-deployment--infrastructure)

---

## 🚀 Getting Started
*Prerequisites: Java 17+, Maven, Node.js 20+, Docker.*

1. **Clone the repository:** `git clone https://github.com/BatuhanBaysal/chess-platform.git`
2. **Environment:** Configure your `.env` files based on the `.env.example` templates.
3. **Run:** Use `docker-compose up` to spin up the entire stack including PostgreSQL and Redis.

---

## 🏗️ Architecture
The platform follows **Clean Architecture** principles:
* **Backend:** Hexagonal (Ports & Adapters) architecture separating domain logic from infrastructure.
* **Frontend:** Feature-based modular structure with centralized state management using custom hooks.

---

## 🛠️ Tech Stack

| Category | Technology |
| :--- | :--- |
| **Core** | Java 17, Spring Boot 3.4.6, React 19, TypeScript |
| **Database** | PostgreSQL, Redis (Redisson) |
| **Real-time** | WebSocket (StompJS/SockJS) |
| **Build/Ops** | Maven, Docker, Nginx, GitHub Actions |

---

## 🔌 Backend API Documentation
The backend exposes two primary communication channels:
* **REST API:** Handles authentication, lobby management, and user statistics.
* **WebSocket:** Facilitates real-time game updates and move broadcasting.

---

## 🎨 Frontend Structure
Built as a **Single Page Application (SPA)** using Vite 7 and Tailwind CSS v4. It utilizes `dnd-kit` for intuitive drag-and-drop mechanics and ensures a responsive design across all devices.

---

## 🚢 Deployment & Infrastructure
The project is optimized for **Production** via:
* **Multi-stage Docker Builds:** Minimizing image footprint and maximizing security.
* **Observability:** Integrated with Micrometer and Prometheus for system health monitoring.
* **CI/CD:** Automated testing and dependency updates via GitHub Actions and Dependabot.
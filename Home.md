# Chess Platform Documentation

Welcome to the official documentation for the **Chess Platform**. This project is a production-ready, full-stack real-time chess ecosystem evolved into an **Enterprise-Grade AI-Powered Chess Analytics Platform (v2.1.0)** built with modern engineering standards and performance optimizations.

## 📌 Project Overview
The Chess Platform is designed to provide a high-performance, real-time chess and training experience. It leverages **Hexagonal Architecture** on the backend and a **Feature-Based Modular** approach on the frontend to ensure scalability, maintainability, absolute game integrity, and production readiness.

## 📖 Table of Contents
1. [Getting Started](#-getting-started)
2. [Architecture](#-architecture)
3. [Tech Stack](#-tech-stack)
4. [Backend API Documentation & AI Engine](#-backend-api-documentation--ai-engine)
5. [Frontend Structure & Analytics UI](#-frontend-structure--analytics-ui)
6. [Deployment & Infrastructure](#-deployment--infrastructure)

---

## 🚀 Getting Started
*Prerequisites: Java 17+, Maven, Node.js 20+, Docker, Stockfish UCI Binary.*

1. **Clone the repository:** `git clone https://github.com/BatuhanBaysal/chess-platform.git`
2. **Environment:** Configure your `.env` files based on the `.env.example` templates.
3. **Run:** Use `docker compose --profile core up -d` to spin up the entire stack including PostgreSQL, Redis, and Backend/Frontend services.

---

## 🏗️ Architecture
The platform follows strict architectural principles:
* **Backend:** Hexagonal (Ports & Adapters) architecture separating core domain logic (FIDE rules & Stockfish UCI wrapper) from infrastructure.
* **Frontend:** Feature-based modular structure with centralized state management (`useChess` hook) and atomic component design.
* **Single Source of Truth (SSOT):** The backend acts as the absolute authority for move validation, state transitions, and engine evaluations.

---

## 🛠️ Tech Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Core** | Java 17, Spring Boot 3.4.6, React 19, TypeScript | Type-safe business logic and UI architecture. |
| **Chess Engine** | Stockfish (UCI Protocol) | Single-player AI matches and real-time game analysis. |
| **Database** | PostgreSQL, Redis (Redisson), Liquibase | Persistence, distributed locking, and schema migrations. |
| **Real-time** | WebSocket (StompJS/SockJS) | Low-latency move broadcasting and throttled evaluation streaming. |
| **Observability** | LGTM Stack (Loki, Grafana, Tempo, Prometheus) | System health, metrics, and distributed tracing. |
| **Quality & Ops** | Maven, Docker, SonarQube, GitHub Actions | Containerization, quality gates, enterprise refactoring, and CI/CD pipelines. |

---

## 🔌 Backend API Documentation & AI Engine
The backend exposes primary communication channels and internal computational services:
* **REST API:** Handles authentication, lobby management, game session initialization, and user statistics (including `/api/game/vs-ai`).
* **WebSocket:** Facilitates real-time game updates, move broadcasting, and throttled streaming of live engine evaluations.
* **Stockfish Integration:** A Java-based `StockfishService` wrapper managing UCI protocol process communication, search depths, difficulty configuration, and blunder detection.

---

## 🎨 Frontend Structure & Analytics UI
Built as a **Single Page Application (SPA)** using Vite and Tailwind CSS:
* **Play vs AI Controls:** Dedicated main menu integration allowing users to select difficulty and launch single-player matches.
* **Real-Time Analytics Panel:** Interactive evaluation bar, automated blunder/mistake detection highlights, and hint mechanisms driven by backend telemetry.
* **Component-Driven:** Utilizes `dnd-kit` for fluid drag-and-drop mechanics and custom hooks for synchronized state management.

---

## 🚢 Deployment & Infrastructure
The project is optimized for **Production** via:
* **Multi-stage Docker Builds:** Minimizing image footprint and maximizing security across backend and frontend containers.
* **Resilient Orchestration:** Docker Compose profiles (`core` and `monitoring`) ensuring deterministic service startup and zero-fail dependencies.
* **Observability & QA:** Fully integrated with the LGTM stack for runtime metrics and SonarQube Quality Gates for mechanized code hygiene and enterprise refactoring standards.
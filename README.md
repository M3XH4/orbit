# 🚀 Orbit

<div align="center">

### Keeping People in Your Space

A modern real-time communication platform built for teams, communities, and friends.

[Features](#-features) •
[Tech Stack](#-tech-stack) •
[Architecture](#-architecture) •
[Getting Started](#-getting-started) •
[Roadmap](#-roadmap)

</div>

---

## 🌌 Overview

Orbit is a real-time chat application inspired by Discord and Slack, designed to keep people connected through organized conversations, instant messaging, file sharing, and live collaboration.

Built with modern web technologies, Orbit combines a responsive React frontend, a scalable Node.js backend, WebSocket-powered communication, and Redis-backed real-time infrastructure.

Whether you're building a team workspace, a community hub, or a collaborative environment, Orbit provides everything needed to communicate effectively in one shared space.

---

## ✨ Features

### 💬 Communication

* Real-time messaging
* Direct messages
* Group channels
* Message reactions
* Message replies
* Typing indicators
* Read receipts
* Message editing & deletion

### 👥 Community Management

* Public channels
* Private channels
* User roles & permissions
* Member management
* Channel management
* Mentions and notifications

### 📁 Collaboration

* File sharing
* Image previews
* Document uploads
* Shared media history

### ⚡ Real-Time Presence

* Online status
* Offline status
* Busy status
* Live member updates

### 🔒 Security

* JWT Authentication
* Password encryption
* Protected routes
* Secure WebSocket connections

---

## 🛠 Tech Stack

### Frontend

* React
* TypeScript
* Vite
* Tailwind CSS
* Zustand
* TanStack Query
* Socket.IO Client

### Backend

* Node.js
* NestJS
* Socket.IO
* Prisma ORM

### Database

* PostgreSQL
* Redis

### DevOps

* Docker
* Docker Compose
* Nginx
* GitHub Actions

---

## 🏗 Architecture

```text
┌─────────────────┐
│   React Client  │
└────────┬────────┘
         │
         │ REST API
         │ WebSocket
         ▼
┌─────────────────┐
│  NestJS Server  │
└───────┬─────────┘
        │
 ┌──────┴───────┐
 │              │
 ▼              ▼
PostgreSQL    Redis
(Messages)   (Presence,
             Pub/Sub,
             Cache)
```

### Communication Flow

1. User joins Orbit
2. Authentication handled via JWT
3. Channels and conversations are loaded through REST APIs
4. Real-time events are handled through Socket.IO
5. Redis manages user presence and event distribution
6. PostgreSQL stores users, channels, and messages

---

## 📂 Project Structure

```text
orbit/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── features/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── store/
│   │   └── lib/
│
├── server/
│   ├── src/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── channels/
│   │   ├── messages/
│   │   ├── uploads/
│   │   ├── websocket/
│   │   ├── prisma/
│   │   └── redis/
│
├── docker-compose.yml
├── README.md
└── .env
```

---

## 🚀 Getting Started

### Prerequisites

* Node.js 20+
* PostgreSQL
* Redis
* Docker

---

### Clone Repository

```bash
git clone https://github.com/yourusername/orbit.git

cd orbit
```

---

### Install Dependencies

Frontend

```bash
cd client
npm install
```

Backend

```bash
cd ../server
npm install
```

---

### Configure Environment Variables

Server `.env`

```env
DATABASE_URL=postgresql://orbit:password@localhost:5432/orbit

JWT_SECRET=your-secret-key

REDIS_HOST=localhost
REDIS_PORT=6379

PORT=3000
```

Client `.env`

```env
VITE_API_URL=http://localhost:3000

VITE_SOCKET_URL=http://localhost:3000
```

---

### Run Docker Services

```bash
docker compose up -d
```

---

### Run Development Servers

Backend

```bash
npm run start:dev
```

Frontend

```bash
npm run dev
```

---

## 🎯 Current Progress

### Completed

* Project planning
* System architecture
* UI/UX design
* Database modeling

### In Development

* Authentication
* Real-time messaging
* Channel management
* Online presence

### Planned

* Voice channels
* Video calls
* Push notifications
* Message threads
* AI-powered search
* Mobile application

---

## 🧠 Challenges Solved

* Designing scalable real-time communication
* Managing WebSocket events efficiently
* Building reusable React components
* Organizing channels and permissions
* Handling online presence at scale

---

## 📈 Future Enhancements

* Voice chat rooms
* Video conferencing
* Screen sharing
* Workspace analytics
* AI moderation tools
* End-to-end encryption
* Mobile applications

---

### Project

Orbit — Keeping People in Your Space

---

## 📄 License

This project is licensed under the MIT License.

---

<div align="center">

### 🌍 Orbit

**Keep Everyone in Your Orbit**

</div>

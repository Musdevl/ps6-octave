# 🎵 Octave

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Game Modes](#game-modes)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [Contributors](#contributors)
- [License](#license)

---

## Overview

**Octave** is a therapeutic web application that uses musical quizzes to engage and stimulate people living with Alzheimer's disease. Caregivers (admins) can create and manage customized quiz content, configure player profiles adapted to each patient's needs, and monitor detailed statistics on player performance and progression over time.

The project was developed as part of the PS6 course and covers the full stack: an Angular SPA frontend, a Node.js/Express backend, real-time multiplayer via WebSockets, and a Dockerized deployment pipeline with E2E testing.

---

## Architecture

```
┌─────────────────────┐        ┌──────────────────────┐
│   Angular Frontend  │◀──────▶│   Node.js Backend    │
│      (nginx)        │  HTTP  │   Express + Socket.IO │
│      :4200          │        │       :3000           │
└─────────────────────┘        └──────────┬───────────┘
                                          │
                                   ┌──────▼──────┐
                                   │   MongoDB   │
                                   └─────────────┘
```

Both services are containerized and orchestrated via Docker Compose.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Angular, TypeScript, SCSS, Socket.IO client |
| Backend | Node.js, Express, Socket.IO |
| Database | MongoDB (Mongoose) |
| Testing | Jasmine (unit), Playwright (E2E) |
| DevOps | Docker, Docker Compose, nginx |

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) ≥ 24
- [Docker Compose](https://docs.docker.com/compose/) ≥ 2.x
- (Optional for local dev) Node.js ≥ 18 and npm

---

## Getting Started

### With Docker (recommended)

```bash
cd ops
./run.sh
```

The app will be available at `http://localhost:4200`.

### Local development (without Docker)

**Frontend:**
```bash
cd front-end
npm install
npm start
```

**Backend:**
```bash
cd backend
npm install
npm start
```

---

## Game Modes

Octave supports multiple ways to play:

| Mode | Description |
|---|---|
| **Solo** | A single player answers questions at their own pace |
| **Multiplayer** | Several players compete in real time |
| **Tutorial** | A guided introduction to the quiz format |

### How it works

Each quiz is composed of music-based questions (audio clips, multiple choice answers). Players select their answer within a time limit. Scores, progression, and per-question accuracy are recorded and made available to admins through a statistics dashboard.

---

## Project Structure

```
octave/
├── backend/            # Node.js / Express API
│   ├── app/
│   │   ├── api/        # REST routes (quizzes, profiles, results, files...)
│   │   ├── models/     # Mongoose models
│   │   └── utils/      # Quiz manager, online manager, logger
│   └── Dockerfile
├── front-end/          # Angular SPA
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/   # Reusable UI components (admin, game, multiplayer)
│   │   │   ├── pages/        # Routed pages (home, game modes, admin, stats)
│   │   │   ├── services/     # Angular services (quiz, profile, socket, stats...)
│   │   │   └── models/       # TypeScript interfaces
│   │   └── environments/     # Environment configs (dev, docker, deploy)
│   ├── e2e/            # Playwright E2E scenarios
│   └── Dockerfile
├── ops/                # Docker Compose and deployment scripts
│   ├── docker-compose.yml
│   ├── docker-compose-e2e.yml
│   └── run.sh
└── maquette/           # Initial HTML/CSS prototype (Matrio templating)
```

### Backend models

The data model covers: `Quiz`, `Question`, `Answer`, `Profile`, `Player`, `QuizResult`, `QuizSession` (multiplayer), and statistics aggregates (`AnswerStatistics`, `QuestionStatistics`, `UserQuizStatistics`).

### Frontend pages

- **Home** — Entry point, profile selection
- **Game** — Solo, multiplayer, tutorial flows with real-time quiz engine
- **Admin** — Quiz creation and management, player profile configuration, statistics dashboard
- **Not found** — 404 fallback

---

## Testing

### Unit tests (Jasmine / Angular)

```bash
cd front-end
npm test
```

Tests are colocated with each component (`*.spec.ts`).

### E2E tests (Playwright)

```bash
cd ops
./run-e2e.sh
```

E2E scenarios cover:

| Scenario | Description |
|---|---|
| `managing-users` | Create and manage player profiles |
| `quiz-creation` | Create a complete quiz with questions and answers |
| `singleplayer-game` | Full solo game flow |
| `monitor-multiplayer-game` | Admin monitors a live multiplayer session |

---

## Contributors

| Name | GitHub |
|---|---|
| Driss | [@MkDriss](https://github.com/MkDriss) |
| Cyril | [@Musdevl](https://github.com/Musdevl) |

---

## License

This project is licensed under the terms of the [LICENSE](./LICENSE) file included in this repository.
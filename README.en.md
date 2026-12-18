# ProjetAí — School Kanban with AI tutoring

> 🇧🇷 [Leia em português](README.md)

A web platform that helps K-12 teachers and students manage group assignments. The teacher enters a topic and the AI splits the work into balanced tasks on a Kanban board. Each student gets an AI tutor inside their own task that guides with questions instead of handing over the answer.

**🌐 Live app:** https://projetai-utfpr.vercel.app/ (the backend runs on a free tier and may take ~30 s to wake up) · **📖 [User manual (PT)](MANUAL.md)**

## Problem

Teachers spend time splitting group assignments fairly and struggle to see who did what. Students, on the other hand, use generic AI chatbots to copy finished answers, and the learning never happens.

## Solution

- **Teachers** create an assignment (topic, number of groups, guidelines, deadline). The AI generates the work streams and assigns them to group members. Teachers then follow each group's progress, read the students' AI chats, approve task requests and grade.
- **Students** move their tasks across a Kanban board (To Do → In Progress → Done) and talk to an AI tutor that knows the task context and answers with guiding questions, never with the final answer.

| Student Kanban board | AI tutor inside a task |
| --- | --- |
| ![Kanban](docs/img/kanban-aluno.png) | ![AI tutor](docs/img/tutor-ia.png) |

## Architecture

```mermaid
flowchart LR
    U[Browser] --> F[SPA frontend<br/>React + Vite + Tailwind<br/>Vercel]
    F -- REST + JWT --> B[FastAPI<br/>Python 3.12<br/>Render]
    B -- SQLModel --> D[(PostgreSQL)]
    B -- HTTPS --> C[Anthropic API<br/>Claude]
```

- **Frontend:** React SPA (Vite, Tailwind CSS) with a single API client that injects the token and handles errors.
- **Backend:** modular FastAPI app (routers, models, schemas, auth, services, config) with Pydantic validation.
- **Auth:** JWT (HS256, 8 h) with role-based dependencies returning 401/403.
- **Database:** PostgreSQL in production and Docker, SQLite fallback for local development. Six entities: `User`, `Project`, `Group`, `Task`, `TaskRequest`, `ChatMessage`.
- **AI:** two flows on top of the Anthropic Messages API. Task generation returns JSON that is validated before being saved. The tutor uses the task context and chat history. Both have a local fallback so the app works without an API key.
- **Secrets:** no keys in the repository; everything comes from environment variables.

## Running it

```bash
# with Docker (create a .env next to docker-compose.yml first — see README.md)
docker compose up --build
# frontend: http://127.0.0.1:5173  ·  API docs: http://127.0.0.1:8000/docs
```

Without Docker: `cd backend && pip install -r requirements.txt && uvicorn app.main:app --reload`, then `cd frontend && npm install && npm run dev`.

Demo users: `professor@escola.com` / `aluno@escola.com`, password `123456`.

## What's next

ProjetAí continues as my undergraduate thesis: a load test simulating a whole class using the system at once (concurrent card edits), a sliding context window for the tutor, a teacher audit panel, stronger password hashing, and a usability (SUS) and acceptance (TAM) study with teachers.

## Team

- **Bruno Correa Borges Silva** — [GitHub](https://github.com/BrunoCorrea39)
- **Rafael Ribas de Lima** — [GitHub](https://github.com/ribasmar)

Computer Engineering · Federal University of Technology – Paraná (UTFPR), Apucarana · Web Application Development course.

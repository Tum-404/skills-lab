# 🧪 Skill Lab

<p align="center">
  My personal lab for experimenting, learning, and demonstrating programming skills.<br/>
  Each project here is a hands-on exercise with a specific set of languages, frameworks, and architecture patterns.
</p>

<p align="center">
  <img alt="NestJS" src="https://img.shields.io/badge/NestJS-11-3b4151?logo=nestjs&logoColor=white" />
  <img alt="React" src="https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-15-4169e1?logo=postgresql&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-2496ed?logo=docker&logoColor=white" />
  <img alt="Jest" src="https://img.shields.io/badge/Tested_with-Jest-c21325?logo=jest&logoColor=white" />
  <img alt="License" src="https://img.shields.io/badge/License-MIT-8a2be2" />
</p>

---

## 🚀 Purpose

This repository is designed to:

- Track my **learning progress** across technologies.
- Demonstrate my **hands-on experience** in full-stack development.
- Showcase how I apply **Clean Architecture**, **DDD**, and **software design principles** in real projects.
- Practice the **full product cycle**: requirements → architecture → implementation → testing → documentation.

---

## 📁 Structure

```
skills-lab/
└── url-shortener/            # Full-stack URL shortener (see project below)
    ├── backend/              # NestJS 11 REST API (TypeScript)
    ├── frontend/             # React 19 + Vite web UI (TypeScript)
    ├── docs/                 # BRD & SRS requirements documents
    ├── docker-compose.yaml   # One-command full-stack environment
    └── Makefile              # Handy dev targets (install, up, logs, test...)
```

Each project contains:

- A short description of its purpose
- The main technologies used
- Requirements & architecture docs where applicable
- Key lessons or design decisions learned

---

## 📌 Projects

### 🔗 [URL Shortener](./url-shortener/)

A full-stack URL shortening service — turn long URLs into short, shareable links with click analytics, user accounts, and an admin view. Built end-to-end from a written **BRD/SRS** (see [`docs/`](./url-shortener/docs/)).

**Features**

| Feature | Status |
|---|---|
| JWT authentication (sign up / login) | ✅ implemented |
| User management (TypeORM entities + REST endpoints) | ✅ implemented |
| Shorten long URLs into compact links | 🚧 in progress |
| Redirect short links to original destinations | 🚧 in progress |
| Custom link aliases (e.g. `short.ly/promo2025`) | 📋 planned (FR-04) |
| Click analytics: count, source, timestamp (FR-07) | 📋 planned |
| Admin dashboard for users & URLs (FR-08) | 📋 planned |

**Tech stack**

- **Backend:** Node.js, NestJS 11, TypeORM, PostgreSQL 15, Passport (local strategy), JWT, class-validator
- **Frontend:** React 19, TypeScript, Vite, React Router, Axios
- **Infra & tooling:** Docker Compose, Make, Jest (unit + e2e), ESLint, Prettier

**Architecture**

```mermaid
flowchart TD
    subgraph Client
        UI[React 19 + Vite<br/>:5173]
    end
    subgraph Backend [NestJS API — :3000]
        API[REST Controllers]
        AUTH[Auth Module<br/>Passport + JWT]
        USERS[Users Module]
        ORM[TypeORM]
    end
    DB[(PostgreSQL 15<br/>:5432)]

    UI -->|Axios| API
    API --> AUTH
    API --> USERS
    USERS --> ORM
    ORM --> DB
```

**Quick start**

```bash
cd url-shortener
make install   # install backend + frontend dependencies
make up        # boot postgres, backend, and frontend via Docker Compose
```

Then open:

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:3000`
- DB shell: `make db-shell`

See the [Makefile](./url-shortener/Makefile) for all targets (`logs`, `test-backend`, `migrate`, `seed`, ...).

---

## 🧰 Skills & Technologies

| Category | Tools & Frameworks |
|-----------|--------------------|
| **Languages** | TypeScript, JavaScript (Node.js), PHP, Python |
| **Backend Frameworks** | NestJS, Express.js, Laravel |
| **Frontend Frameworks** | React (Vite), Next.js |
| **Architecture** | Clean Architecture, Domain-Driven Design (DDD), Hexagonal Architecture, Layered REST APIs |
| **Databases** | PostgreSQL, MySQL, SQLite · TypeORM |
| **Security & Auth** | JWT, Passport, RBAC, Input Validation |
| **DevOps & Tools** | Docker, Docker Compose, Make, Git, Postman |
| **Testing** | Jest, Supertest, PHPUnit, Pest |
| **Product & Design** | BRD / SRS authoring, API Design, System Design |
| **Other Interests** | AI Development, Clean Code, Continuous Learning |

---

## 🧭 Roadmap

- [x] Create core repository structure
- [x] Add README and license
- [x] URL Shortener — BRD & SRS
- [x] URL Shortener — Dockerized full-stack environment (Compose + Make)
- [x] URL Shortener — JWT auth & user management
- [ ] URL Shortener — core shortening & redirect engine
- [ ] URL Shortener — click analytics dashboard
- [ ] URL Shortener — admin console
- [ ] Add next project: new language/framework lab

---

## 💡 About Me

👋 Hi, I'm **Teeradach (Tum)** — a software developer passionate about clean code, scalable architecture, and continuous learning.
This repository reflects my journey from traditional web development to building **modern full-stack applications** with typed, testable, containerized code — while exploring **modern architectures** and **AI-enhanced applications**.

📫 **Connect with me:**
[GitHub](https://github.com/Tum-404) · [LinkedIn](https://www.linkedin.com/in/teeradach/)

---

## 🧾 License

This repository and all included projects are open for educational and portfolio purposes under the [MIT License](LICENSE).

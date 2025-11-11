# AdaniPoC

Lightweight Node.js + React PoC scaffold for internal development.

This repository provides a minimal, production-minded skeleton to start a Proof-of-Concept with:
- Backend: Express + Sequelize + JWT for auth
- Frontend: Vite + React + Tailwind CSS
- Infra: Docker Compose placeholders for database, backend, and frontend

## Folder structure

- `backend/` - Express + Sequelize backend service
- `frontend/` - Vite + React frontend app
- `infra/` - Deployment/dev infra (docker-compose, etc.)
- `.github/workflows/` - CI workflows

## How to run locally (quick-start)

1. Backend
   - cd into `backend/` and implement dependencies (Express, Sequelize, etc.).
   - Start with `npm install` and `npm run dev` (you will add these scripts when implementing the server).

2. Frontend
   - cd into `frontend/`, run `npm install` and `npm run dev` to start the Vite dev server.

3. Docker (optional)
   - The `infra/docker-compose.yml` file contains placeholders for mssql, backend, and frontend services. Use `docker compose up --build` from the repo root after implementing the Dockerfiles.

## Git & branching

This project uses the following branch convention:
- `main` — production-ready
- `dev` — integration branch
- `feat/*` — feature branches

## Remote repository

If you want to create a remote repository and push this scaffold, run locally (replace YOUR_GITHUB_USERNAME):

    gh repo create YOUR_GITHUB_USERNAME/AdaniPoC --private --source=. --remote=origin --push

(Do not run this automatically — run the command locally when you're ready.)

## Next steps
- Implement backend skeleton in `backend/` (Express + Sequelize + JWT)
- Implement frontend skeleton in `frontend/` (Vite + React + Tailwind)
- Fill in `infra/docker-compose.yml` and add Dockerfiles


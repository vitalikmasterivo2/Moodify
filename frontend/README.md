# Moodify Frontend

Frontend application built with React, TypeScript and Vite.

## Requirements

- Docker Desktop
- Docker Compose

Node.js does not need to be installed locally.

## Development

Run from the repository root:

docker compose up -d frontend

Open http://localhost:5173/

## Production build

docker compose exec frontend npm run build

## Backend integration

The Vite development server proxies requests starting with `/api`
to the Spring Boot backend at `http://backend:8080`.

The `/api` prefix is removed before forwarding requests.

Start all services with:

docker compose --profile app up -d postgres backend frontend

Backend: http://localhost:8080/
Frontend: http://localhost:5173/
PostgreSQL: localhost:5433

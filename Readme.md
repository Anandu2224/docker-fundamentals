# Docker Fundamentals

A hands-on project created to learn and practice Docker fundamentals by containerizing a simple frontend and backend application.

## What is Done

- Created a simple Node.js backend
- Created a simple React + Vite frontend
- Created separate Dockerfiles for frontend and backend
- Built Docker images for both services
- Created and ran Docker containers
- Configured port mapping
- Configured environment variables
- Used `.dockerignore`
- Created a Docker Compose configuration
- Ran frontend and backend together using Docker Compose
- Tested the application through the exposed ports

## Concepts Covered

- Docker basics
- Docker Architecture
- Docker Images
- Docker Containers
- Dockerfile
- Dockerfile instructions:
  - `FROM`
  - `WORKDIR`
  - `COPY`
  - `RUN`
  - `CMD`

- Building Docker images
- Running containers
- Container lifecycle
- Port Mapping
- Environment Variables
- `.dockerignore`
- Docker Networking
- Docker Compose
- Docker Volumes
- YAML configuration
- Multi-container applications
- Docker Hub

## Project Structure

```text
phase2/
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── ...
│
├── frontend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── ...
│
├── docker-compose.yml
└── README.md
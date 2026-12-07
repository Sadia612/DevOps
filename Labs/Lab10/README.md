# Lab 10: Build and Manage Multi-Container Applications with Docker Compose

**Name:** Sadia | **Reg. No.:** 2023-BCS-075 | **GitHub:** sadia612
**Environment:** Ubuntu server (`sadia612@ubuntu`) | **Directory:** `Labs/Lab10`

## Overview

This lab uses Docker Compose to define and run multi-container applications: networking between services, rebuilding on code changes with Compose Watch, Redis, splitting configuration with `include`, WordPress with MariaDB, and a Node.js app with MongoDB.

## Directory Structure

```
Lab10/
├── README.md
├── Lab10_Solution.pdf
├── Task1/  compose.yaml
├── Task2/  app.py, requirements.txt, Dockerfile, compose.yaml
├── Task3/  app.py, requirements.txt, Dockerfile, compose.yaml
├── Task4/  app.py, requirements.txt, Dockerfile, compose.yaml
├── Task5/  app.py, requirements.txt, Dockerfile, infra.yaml, compose.yaml
├── Task6/  compose.yaml
└── screenshots/  (25 screenshots)
```

## Tasks

| Task | What was done | Port |
|---|---|---|
| 1 | Ubuntu and NGINX started with Compose. NGINX reached by name (`curl`, `ping`) and from the browser. | 9000 |
| 2 | Flask image built and run with `docker compose up -d`. | 8000 |
| 3 | `docker compose up --watch` synced an edit of `app.py` into the running container. | 8000 |
| 4 | Flask and Redis, with a visit counter stored in Redis. | 8000 |
| 5 | Redis moved to `infra.yaml` and loaded with `include`. | 8000 |
| 6 | WordPress with MariaDB and named volumes `db_data` and `wp_data`. Removed with `down -v`. | 80 |
| 7 | Node.js app (staging branch) with MongoDB and Mongo Express. Removed with `down -v`. | 3000, 8080 |

## Key Commands

| Purpose | Command |
|---|---|
| Start services | `docker compose up -d` |
| Start with Watch | `docker compose up --watch` |
| List services | `docker compose ps` |
| View logs | `docker compose logs` |
| Stop and remove | `docker compose down` |
| Also remove volumes | `docker compose down -v` |
| Shell in a container | `docker exec -it ubuntu_container /bin/bash` |

## Screenshots

All 25 screenshots are in `screenshots/` and follow the lab's required filenames (`task1_compose_yaml.png` to `task7_compose_down_volumes.png`).

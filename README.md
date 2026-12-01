# Trade Journal

A simple trade journal: log your trades, list or delete them, and see statistics such as win rate and profit/loss. I built it as a practice app to learn the full DevOps path step by step: containers, server setup, Kubernetes, infrastructure as code, a CI/CD pipeline and monitoring.

## What's inside

| Part | What it does |
| --- | --- |
| `app.py` | Flask app: add, list and delete trades, statistics, and a `/health` check. Redis is used as a cache, and the app still works if Redis is down |
| `test_app.py` | 12 automated tests (pytest) |
| `Dockerfile` | Container image: non-root user, served with gunicorn |
| `docker-compose.yml` | Runs the app with PostgreSQL, Redis and Nginx (health checks, restart policy) |
| `nginx/` | Nginx reverse proxy in front of the app |
| `scripts/init-server.sh` | Prepares a fresh Ubuntu server: deploy user, Docker, firewall (safe to run twice) |
| `.env.example` | Names of the settings you need, with placeholder values |

## Run it locally

    copy .env.example .env

Edit `.env` and set real values for the variables listed in it. Then:

    docker compose up -d --build

Open http://localhost:8080 (Nginx runs on host port 8080).

Run the tests without Docker:

    pip install -r requirements.txt pytest
    python -m pytest -q

Stop everything with `docker compose down`. This keeps the database. `docker compose down -v` also deletes the data.

## Status and roadmap

- ✅ Flask app with tests (12 passing)
- ✅ Docker image and Compose stack with PostgreSQL, Redis and Nginx (data survives restarts)
- ✅ Server preparation script, tested in a blank Ubuntu container (the firewall step is not tested yet)
- ⏳ Deployment to a real server by hand
- ⏳ Kubernetes (k3s)
- ⏳ Terraform
- ⏳ CI/CD with GitHub Actions
- ⏳ Monitoring with Prometheus and Grafana

## Related

My finished DevOps practice project: [devops-practice-project](https://github.com/samibirhanu1/devops-practice-project)

## Tools

Python, Flask, PostgreSQL, Redis, Docker, Docker Compose, Nginx, Bash

# Appwrite Backend

## Commands
- Start: `docker compose up -d`
- Stop: `docker compose down`
- Restart: `docker compose restart`
- Logs: `docker logs appwrite -f`
- Backup: `docker exec appwrite-mariadb mysqldump ...`

## Tech Stack
- Appwrite (Backend-as-a-Service)
- MariaDB
- Redis
- Traefik

## Architecture
- **Port:** 8090 (HTTP)
- **Config:** `docker-compose.yml`, `.env`

## Guidelines
- Core infrastructure for all projects.
- Credentials in `/home/ubuntu/ai/.credentials/credentials.txt`.
- Do not commit `.env`.

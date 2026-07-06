# Docker Commands Reference

## Container lifecycle

| Command | What it does |
|---------|-------------|
| `docker compose up -d` | Start containers in background |
| `docker compose up` | Start containers and show logs (foreground) |
| `docker compose up -d --build` | Rebuild images, then start containers |
| `docker compose down` | Stop and remove containers |
| `docker compose down -v` | Stop and remove containers + delete volumes (wipes DB data + old node_modules) |
| `docker compose stop` | Stop containers without removing them |
| `docker compose start` | Start stopped containers |
| `docker compose restart app` | Restart just the app container |

## Building

| Command | What it does |
|---------|-------------|
| `docker compose build` | Rebuild images (if Dockerfile changed) |
| `docker compose build --no-cache` | Rebuild from scratch (ignores cache layer) |
| `docker build -t mytag .` | Build a single image without compose |

## Logs

| Command | What it does |
|---------|-------------|
| `docker compose logs -f` | Watch all service logs (follow mode, Ctrl+C to exit) |
| `docker compose logs -f app` | Watch only the app service logs |
| `docker compose logs --tail=50 app` | Show last 50 lines of app logs |

## Exec (run commands inside a running container)

| Command | What it does |
|---------|-------------|
| `docker compose exec app npm install <pkg>` | Install a package inside the app container |
| `docker compose exec app ls` | List files in the container's working directory |
| `docker compose exec app sh` | Open a shell inside the container (exit with Ctrl+D) |
| `docker compose exec postgres psql -U myuser mydatabase` | Open PostgreSQL CLI |

## Inspect

| Command | What it does |
|---------|-------------|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (including stopped) |
| `docker images` | List built images |
| `docker volume ls` | List volumes |
| `docker compose ps` | List compose-managed containers |

## Cleanup

| Command | What it does |
|---------|-------------|
| `docker system prune` | Remove unused containers, networks, images |
| `docker system prune -a` | Same + remove all unused images |
| `docker volume prune` | Remove unused volumes |

## Common workflow

```powershell
docker compose up -d --build              # first time or after Dockerfile changes
docker compose logs -f app                # check logs
docker compose exec app npm install <pkg> # add a dependency
docker compose restart app                # restart after install
docker compose down -v                    # full cleanup (wipes DB + node_modules)
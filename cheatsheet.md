# Docker cheatsheet

Each heading links to the full notes.

### [The idea](01-how-containers-work.md)

Image = read-only package · Container = a process with its own view of the system · Namespaces = what it sees · cgroups = what it may use

### [Run](02-running-containers.md)

```bash
docker run -d --name web -p 8080:80 nginx:alpine     # host port : container port
docker run -it --rm alpine sh
docker ps -a
docker logs -f web
docker exec -it web sh
docker rm -f web
```

125 Docker error · 126 cannot run it · 127 not found · 137 killed, often memory · 143 stopped

### [Images](03-images-and-registries.md)

```bash
docker tag shop:1.0 ghcr.io/asha/shop:1.0 ; docker push ghcr.io/asha/shop:1.0
docker history shop:1.0
```

A tag can move, a digest cannot. Do not deploy `latest`.

### [Dockerfile](04-dockerfile.md)

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --system app
USER app
CMD ["python", "server.py"]
```

`ENTRYPOINT` is the program, `CMD` its default arguments · `ARG` for the build only, `ENV` for the container too · `EXPOSE` opens nothing

### [Better images](05-better-images.md)

Copy the dependency list and install before copying the code · Multi-stage build · Clean up in the same `RUN` · `.dockerignore` · `RUN --mount=type=secret`

### [Storage](06-storage.md)

`-v name:/path` volume · `-v /host:/path` bind mount · `--tmpfs /tmp` in memory

```bash
docker run --rm -v data:/data -v "$PWD":/backup alpine tar -czf /backup/data.tar.gz -C /data .
```

### [Networking](07-networking.md)

```bash
docker network create shop
docker run -d --name db --network shop postgres:18   # others reach it as db:5432
```

`localhost` in a container is the container itself · The app must listen on `0.0.0.0`

### [Compose](08-compose.md)

```bash
docker compose up -d --build
docker compose logs -f api
docker compose exec api sh
docker compose down              # -v deletes the data too
```

`depends_on` needs `condition: service_healthy` to wait until it is ready

### [Limits, health and logs](09-limits-health-logs.md)

`--memory 512m --cpus 1.5` · `--health-cmd` · `--log-opt max-size=10m --log-opt max-file=3`

Too much memory: killed. Too much CPU: slowed down.

### [Security](10-security.md)

```bash
docker run --user 1000 --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges myapp
```

Never without a good reason: `--privileged`, the Docker socket, `-v /:/host`

### [Something is wrong](11-debugging-and-cleanup.md)

```bash
docker ps -a ; docker logs web ; docker inspect web
docker run --rm -it --entrypoint sh myapp            # look inside an image that will not start
docker system df ; docker system prune               # disk space
```

---

[Home](README.md)

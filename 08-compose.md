# Compose

## Recall

Compose starts several containers from one file, `compose.yaml`. It replaces a list of long `docker run` commands, and the file goes into Git.

```yaml
services:
  api:
    build: .
    ports:
      - "8080:3000"
    environment:
      DATABASE_URL: postgres://shop:${DB_PASSWORD}@db:5432/shop
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:18
    environment:
      POSTGRES_USER: shop
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db-data:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shop"]
      interval: 5s
      retries: 10

volumes:
  db-data:
```

Compose makes one network for the project, and each service can be reached by its name. Here `api` connects to `db:5432`. The project name is the folder name unless you set another.

`${DB_PASSWORD}` is filled in from your shell or from a file called `.env` next to `compose.yaml`. The shell wins if both have it.

| | Does |
|---|---|
| `.env` | Fills in `${...}` inside `compose.yaml` |
| `env_file:` | Gives variables to the container |
| `environment:` | Gives variables to the container, and wins over `env_file` |

## Commands

```bash
docker compose up -d                 # start, or bring up to date with the file
docker compose up -d --build         # build the images first
docker compose ps
docker compose logs -f api
docker compose exec api sh           # a shell in a running service
docker compose run --rm api npm test # a one-off container
docker compose restart api
docker compose stop                  # stop, keep the containers
docker compose down                  # remove containers and network, keep the volumes
docker compose down -v               # remove the named volumes too
docker compose config                # the final file with everything filled in
docker compose pull && docker compose up -d          # update the images
docker compose watch                 # copy code changes into running containers
```

More than one file, the later one winning:

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

Without `-f`, Compose also reads `compose.override.yaml`, which is a good place for development settings. To start some services only when you ask, give them `profiles: ["debug"]` and use `--profile debug`.

## Gotchas

- `depends_on` alone waits until the other container has started, not until it is ready. Add a `healthcheck` and `condition: service_healthy`.
- **`down -v` deletes the database.** Plain `down` keeps it.
- `restart` does not read changes in the file. Use `up -d`, which makes a new container only for services that changed.
- After a code change, `up -d` uses the old image. Add `--build`.
- `POSTGRES_PASSWORD` and similar settings work only the first time, when the volume is empty. Changing them later does nothing.
- Put quotes around ports: `"8080:80"`. Without them, YAML can read something like `22:22` as a number.
- Do not commit `.env`. Commit an `.env.example` without the real values.
- The `version:` line at the top is no longer used. `docker-compose` with a hyphen is the old version 1.
- `container_name` stops you from running more than one copy of a service.

## Lab

Start the [lab machine](README.md#lab-machine) first.

```bash
mkdir -p /tmp/visits && cd /tmp/visits
echo 'GREETING=hello' > .env
cat > compose.yaml <<'EOF'
services:
  cache:
    image: redis:alpine
    command: redis-server --appendonly yes
    volumes:
      - cache-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 2s
      retries: 10

  web:
    image: redis:alpine
    environment:
      GREETING: ${GREETING}
    command: sh -c 'echo "$$GREETING, visits so far:" $$(redis-cli -h cache get visits); exec sleep 1000'
    init: true
    depends_on:
      cache:
        condition: service_healthy

volumes:
  cache-data:
EOF
docker compose config | grep GREETING              # filled in from .env
docker compose up -d
docker compose ps
docker compose logs web                            # reached "cache" by name
docker compose exec -T cache redis-cli incr visits < /dev/null
docker compose exec -T cache redis-cli incr visits < /dev/null    # 2

GREETING=namaste docker compose up -d              # the shell wins, only web is made again
sleep 1
docker compose logs web                            # namaste, visits so far: 2

docker compose down                                # the volume stays
docker volume ls
docker compose up -d
docker compose exec -T cache redis-cli get visits < /dev/null     # still 2
docker compose down -v                             # now it is gone
docker volume ls
```

In `command`, `$$` gives a single `$`, so the variable is filled in inside the container and not by Compose. `< /dev/null` stops `exec` from swallowing the lines you pasted after it.

## Quiz

<details><summary>1. How do services find each other in Compose?</summary>

By service name. Compose puts them on one network, and Docker's DNS turns the name into the right address.
</details>

<details><summary>2. The API starts before the database is ready and crashes. How do you fix it?</summary>

Give the database a `healthcheck` and use `depends_on` with `condition: service_healthy`. The API should also try again by itself, because the database can restart later.
</details>

<details><summary>3. What is the difference between docker compose stop, down and down -v?</summary>

`stop` stops the containers. `down` also removes them and the network. `down -v` removes the named volumes too, with the data in them.
</details>

<details><summary>4. You changed an environment variable in compose.yaml and ran restart. Nothing changed. Why?</summary>

`restart` starts the same container again with the old settings. `docker compose up -d` makes a new one.
</details>

<details><summary>5. Is Compose fine for production?</summary>

For a single server it can be. It cannot spread containers over several machines or replace a dead machine. For that you need something like Kubernetes.
</details>

### What does it print?

```bash
mkdir -p /tmp/q8 && cd /tmp/q8
echo 'NAME=file' > .env
printf 'services:\n  a:\n    image: ${NAME}:${TAG:-default}\n' > compose.yaml
docker compose config --images
NAME=shell docker compose config --images
```

<details><summary>Answer</summary>

```text
file:default
shell:default
```

A variable in your shell wins over `.env`. `TAG` is not set anywhere, so its default is used.
</details>

---

[Previous: Networking](07-networking.md) · [Home](README.md) · [Next: Limits, health and logs](09-limits-health-logs.md)

# Practice

Ten broken setups of the kind you meet at work and in interviews. Paste the setup, fix the problem, compare with "Done when", and then open the solution. There is often more than one right way.

Start one [lab machine](README.md#lab-machine) and do as many as you like in it. Every task uses its own folder and names.

## Containers that do not work

### 1. It stops at once

This web server exits right after it starts.

```bash
mkdir -p /tmp/p1 && cd /tmp/p1
echo 'task one' > index.html
cat > Dockerfile <<'EOF'
FROM busybox
COPY index.html /www/index.html
CMD ["httpd", "-p", "80", "-h", "/www"]
EOF
docker build -q -t p1 . && docker run -d --name p1 -p 9001:80 p1
```

Done when `wget -qO- localhost:9001` prints `task one`.

<details><summary>Solution</summary>

`httpd` goes into the background, so PID 1 ends and the container stops. `-f` keeps it in the foreground.

```bash
sed -i 's/"httpd", /"httpd", "-f", /' Dockerfile
docker rm -f p1
docker build -q -t p1 . && docker run -d --name p1 -p 9001:80 p1
```
</details>

### 2. Nobody answers

The container runs, but `localhost:9002` does not answer. There are two mistakes.

```bash
docker run -d --name p2 -p 9002:8080 busybox sh -c 'echo "task two" > /index.html; httpd -f -p 127.0.0.1:80 -h /'
```

Done when `wget -qO- localhost:9002` prints `task two`.

<details><summary>Solution</summary>

The app uses port 80, not 8080, and listens only on `127.0.0.1` inside the container. `docker exec p2 netstat -tln` shows both.

```bash
docker rm -f p2
docker run -d --name p2 -p 9002:80 busybox sh -c 'echo "task two" > /index.html; httpd -f -p 80 -h /'
```
</details>

### 3. Host not found

`p3-client` should fetch a page from `p3-web`, but it does not know the name.

```bash
docker run -d --name p3-web busybox sh -c 'echo "task three" > /index.html; httpd -f -p 80 -h /'
docker run -d --name p3-client busybox sleep 1000
docker exec p3-client wget -qO- -T 3 http://p3-web
```

Done when the last command prints `task three`. You do not have to remove the containers.

<details><summary>Solution</summary>

Names do not work on the default network. Create one and add both containers.

```bash
docker network create p3
docker network connect p3 p3-web
docker network connect p3 p3-client
docker exec p3-client wget -qO- -T 3 http://p3-web
```
</details>

### 4. Permission denied

The app runs as a normal user, which is good, but it cannot write its file.

```bash
mkdir -p /tmp/p4 && cd /tmp/p4
cat > Dockerfile <<'EOF'
FROM alpine
RUN adduser -D -u 10001 app
RUN mkdir /data
USER app
CMD ["sh", "-c", "date > /data/started && echo written"]
EOF
docker build -q -t p4 . && docker run --rm p4
```

Done when `docker run --rm p4` prints `written` and `docker run --rm p4 id -u` still prints `10001`.

<details><summary>Solution</summary>

Root made `/data`. Give it to the user before `USER`.

```bash
sed -i 's|RUN mkdir /data|RUN mkdir /data \&\& chown app /data|' Dockerfile
docker build -q -t p4 . && docker run --rm p4
```
</details>

### 5. Lost data

Every time the counter is updated to a new version, it starts at 1 again.

```bash
cat > /tmp/p5.sh <<'EOF'
docker rm -f p5 > /dev/null 2>&1
docker run --name p5 busybox sh -c 'mkdir -p /data; echo x >> /data/n; wc -l < /data/n'
EOF
sh /tmp/p5.sh ; sh /tmp/p5.sh
```

Done when each run of `sh /tmp/p5.sh` prints a higher number.

<details><summary>Solution</summary>

The file is in the container's own layer and is removed with it. Put it in a named volume.

```bash
sed -i 's/--name p5 /--name p5 -v p5-data:\/data /' /tmp/p5.sh
sh /tmp/p5.sh ; sh /tmp/p5.sh
```
</details>

## Images

### 6. Slow builds

A small change in `app.sh` installs the packages again every time.

```bash
mkdir -p /tmp/p6 && cd /tmp/p6
echo 'curl --version | head -1' > app.sh
echo curl > packages.txt
cat > Dockerfile <<'EOF'
FROM alpine
WORKDIR /app
COPY . .
RUN apk add --no-cache $(cat packages.txt)
CMD ["sh", "app.sh"]
EOF
docker build -q -t p6 .
```

Done when you can change `app.sh`, build again, and the `apk add` step says `CACHED`. Use `docker build --progress=plain` to see it.

<details><summary>Solution</summary>

Copy only the list of packages before the install, and the rest after it.

```bash
cat > Dockerfile <<'EOF'
FROM alpine
WORKDIR /app
COPY packages.txt .
RUN apk add --no-cache $(cat packages.txt)
COPY . .
CMD ["sh", "app.sh"]
EOF
docker build -q -t p6 .
echo '# changed' >> app.sh
docker build --progress=plain -t p6 . 2>&1 | grep -A1 'RUN apk'
```
</details>

### 7. Too big

This image is over 100 MB for one tiny program.

```bash
mkdir -p /tmp/p7 && cd /tmp/p7
printf '#include <stdio.h>\nint main(void) { puts("task seven"); return 0; }\n' > main.c
cat > Dockerfile <<'EOF'
FROM alpine
RUN apk add --no-cache build-base
COPY main.c .
RUN gcc -static -o /app main.c
CMD ["/app"]
EOF
docker build -q -t p7 .
```

Done when the image is smaller than 1 MB and still prints `task seven`.

<details><summary>Solution</summary>

Build in one stage and copy only the program into an empty one.

```bash
cat > Dockerfile <<'EOF'
FROM alpine AS build
RUN apk add --no-cache build-base
COPY main.c .
RUN gcc -static -o /app main.c

FROM scratch
COPY --from=build /app /app
CMD ["/app"]
EOF
docker build -q -t p7 .
docker run --rm p7
docker images p7
```
</details>

### 8. Token in the history

The build needs a token, but anyone with the image can read it.

```bash
mkdir -p /tmp/p8 && cd /tmp/p8
echo s3cr3t-token > token.txt
cat > Dockerfile <<'EOF'
FROM alpine
ARG TOKEN
RUN echo "downloading with $TOKEN" > /dev/null && echo ok > /result
CMD ["cat", "/result"]
EOF
docker build -q -t p8 --build-arg TOKEN=$(cat token.txt) .
docker history --no-trunc p8 | grep -o 's3cr3t-token' | head -1
```

Done when the last command finds nothing and `docker run --rm p8` prints `ok`.

<details><summary>Solution</summary>

Use a build secret. It is a file that exists only during that step.

```bash
cat > Dockerfile <<'EOF'
FROM alpine
RUN --mount=type=secret,id=token echo "downloading with $(cat /run/secrets/token)" > /dev/null && echo ok > /result
CMD ["cat", "/result"]
EOF
docker build -q -t p8 --secret id=token,src=token.txt .
docker history --no-trunc p8 | grep 's3cr3t-token' || echo "not found"
```

If the first image was ever pushed, replace the token too.
</details>

## Compose

### 9. Starts too early

`app` runs before the database is ready and stops with an error.

```bash
mkdir -p /tmp/p9 && cd /tmp/p9
cat > compose.yaml <<'EOF'
services:
  db:
    image: redis:alpine
    command: sh -c "sleep 5; exec redis-server"
  app:
    image: redis:alpine
    command: redis-cli -h db ping
    depends_on:
      - db
EOF
docker compose up -d
sleep 2
docker compose logs app
```

Done when `docker compose up -d` leaves `PONG` in the log of `app`. The `sleep 5` has to stay.

<details><summary>Solution</summary>

`depends_on` waits only until the container has started. Add a health check and wait for that.

```bash
cat > compose.yaml <<'EOF'
services:
  db:
    image: redis:alpine
    command: sh -c "sleep 5; exec redis-server"
    healthcheck:
      test: ["CMD-SHELL", "redis-cli ping | grep PONG"]
      interval: 1s
      retries: 20
  app:
    image: redis:alpine
    command: redis-cli -h db ping
    depends_on:
      db:
        condition: service_healthy
EOF
docker compose down
docker compose up -d
sleep 1
docker compose logs app
```
</details>

### 10. Review this file

A colleague wants to run this in production. List what you would change. There are at least six things.

```yaml
services:
  web:
    image: shop:latest
    privileged: true
    ports:
      - "80:80"
    environment:
      DB_PASSWORD: hunter2
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
  db:
    image: postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_PASSWORD: hunter2
```

<details><summary>Solution</summary>

1. `latest`, and `postgres` with no tag, can change without warning. Use fixed versions.
2. `privileged: true` gives the container the host. Remove it.
3. The Docker socket does the same. Remove it.
4. The password is in the file, so it ends up in Git. Use secrets, or at least `.env`.
5. The database port is open to the network. Remove `ports`, because `web` reaches it as `db:5432`.
6. The database has no named volume, so the data is hard to find again after `down`.
7. There is no `restart`, so nothing comes back after a crash or reboot.
8. There are no memory limits, no log limits and no health checks.
</details>

---

[Previous: Debugging and cleaning up](11-debugging-and-cleanup.md) · [Home](README.md) · [Cheatsheet](cheatsheet.md)

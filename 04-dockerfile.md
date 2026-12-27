# Dockerfile

## Recall

A Dockerfile is the recipe for an image. A typical one for a Python app:

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --system app
USER app
EXPOSE 8000
CMD ["python", "server.py"]
```

| Instruction | Does |
|---|---|
| `FROM` | The image to start from |
| `WORKDIR` | Sets the folder for the next steps, and creates it |
| `COPY` | Copies files from the build folder |
| `ADD` | Like `COPY`, but also unpacks local tar files and downloads URLs. Prefer `COPY` |
| `RUN` | Runs a command while building and saves the result |
| `ENV` | A variable for the build and for the running container |
| `ARG` | A variable for the build only |
| `USER` | Who the next steps and the container run as |
| `EXPOSE` | A note about the port. It does not open anything |
| `HEALTHCHECK` | A command that tells if the app works |
| `ENTRYPOINT`, `CMD` | What runs when the container starts |

`ENTRYPOINT` is the program and `CMD` its default arguments. Whatever you type after the image name replaces `CMD` only:

| Dockerfile | `docker run img` | `docker run img b` |
|---|---|---|
| `CMD ["echo", "a"]` | `echo a` | `b` |
| `ENTRYPOINT ["echo"]` | `echo` | `echo b` |
| `ENTRYPOINT ["echo"]` and `CMD ["a"]` | `echo a` | `echo b` |

There are two ways to write a command:

| Form | Example | Runs |
|---|---|---|
| Exec | `CMD ["python", "server.py"]` | The program directly, as PID 1. It gets the stop signal |
| Shell | `CMD python server.py` | Through `/bin/sh -c`. Variables work, but the signal may stop at the shell |

The build folder (the `.` in `docker build .`) is called the build context. Files listed in `.dockerignore` are left out of it.

## Commands

```bash
docker build -t shop:1.0 .
docker build -f docker/Dockerfile.dev -t shop:dev .  # another file name
docker build --build-arg VERSION=1.0 -t shop:1.0 .
docker build --no-cache -t shop:1.0 .        # run every step again
docker build --progress=plain .              # show the full output of each step
docker build --check .                       # look for common mistakes without building
docker run --rm -it --entrypoint sh shop:1.0 # look inside an image that will not start
```

A `.dockerignore` to start with:

```text
.git
.env
node_modules
__pycache__
*.log
```

## Gotchas

- Each `RUN` starts a new shell, so `RUN cd /app` has no effect on the next line. Use `WORKDIR`.
- `EXPOSE` does not publish a port. You still need `-p`.
- Join `apt-get update` and `apt-get install` in one `RUN`, or an old package list can stay in the cache.
- `COPY . .` without a `.dockerignore` puts `.git`, `.env` and `node_modules` in the image.
- Exec form needs double quotes. `CMD ['python']` is treated as shell form and fails. It also does not fill in `$VARIABLES`.
- An `ARG` before `FROM` is for the `FROM` line only. Declare it again below if you need it later.
- **Do not pass passwords with `ARG` or `ENV`.** Anyone with the image can read them with `docker history` or `docker inspect`. See [build secrets](05-better-images.md).
- `COPY` cannot reach files outside the build context, such as `../shared`.

## Lab

Start the [lab machine](README.md#lab-machine) first.

```bash
mkdir -p /tmp/hello && cd /tmp/hello
echo '<h1>hello</h1>' > index.html
echo PASSWORD=x > .env
cat > Dockerfile <<'EOF'
FROM busybox
ARG VERSION=dev
ENV APP_VERSION=$VERSION
WORKDIR /www
COPY . .
EXPOSE 80
CMD ["httpd", "-f", "-p", "80"]
EOF
docker build -q -t hello:1 --build-arg VERSION=1.0 .
docker run -d --name hello -p 8081:80 hello:1
sleep 1
wget -qO- localhost:8081
docker exec hello printenv APP_VERSION       # 1.0
docker run --rm hello:1 ls -A /www           # .env and the Dockerfile are in there too

printf '.env\nDockerfile\n.dockerignore\n' > .dockerignore
docker build -q -t hello:2 .
docker run --rm hello:2 ls -A /www           # index.html only

printf 'FROM busybox\nENTRYPOINT ["echo", "I say"]\nCMD ["nothing"]\n' | docker build -q -t say -
docker run --rm say                          # I say nothing
docker run --rm say hello                    # I say hello
docker run --rm --entrypoint ls say /        # another program

printf 'FROM busybox\nRUN cd /tmp\nRUN pwd > /where\nCMD ["cat", "/where"]\n' | docker build -q -t where -
docker run --rm where                        # / because each RUN starts again

docker rm -f hello && docker rmi hello:1 hello:2 say where
```

## Quiz

<details><summary>1. What is the difference between CMD and ENTRYPOINT?</summary>

`ENTRYPOINT` is the program that always runs. `CMD` gives default arguments, or the whole command if there is no `ENTRYPOINT`. What you type after the image name replaces only `CMD`.
</details>

<details><summary>2. What is the difference between COPY and ADD?</summary>

`ADD` also unpacks local tar files and can download from a URL. Use `COPY` unless you need that, because it is clearer.
</details>

<details><summary>3. What is the difference between ARG and ENV?</summary>

`ARG` exists only during the build. `ENV` is also set in the running container. Neither is safe for secrets.
</details>

<details><summary>4. Why use the exec form for CMD?</summary>

Your program becomes PID 1 and gets SIGTERM from `docker stop`, so it can shut down cleanly.
</details>

<details><summary>5. What is the build context?</summary>

The folder you give to `docker build`. `COPY` can only use files from it, and `.dockerignore` keeps files out of it.
</details>

### What does it print?

```bash
printf 'FROM busybox\nENTRYPOINT ["echo", "a"]\nCMD ["b"]\n' | docker build -q -t q4 - > /dev/null
docker run --rm q4
docker run --rm q4 c d
docker rmi q4 > /dev/null
```

<details><summary>Answer</summary>

```text
a b
a c d
```

The arguments replace `CMD`. `ENTRYPOINT` stays as it is.
</details>

---

[Previous: Images and registries](03-images-and-registries.md) · [Home](README.md) · [Next: Better images](05-better-images.md)

# Better images

## Recall

A good image builds fast, is small and has no secrets in it.

**Fast.** Docker keeps the result of every step. If a step and its files have not changed, it uses the saved one. After the first step that changed, everything below runs again. So put what changes rarely at the top:

```dockerfile
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```

Now a change in your code does not install the dependencies again.

**Small.** A multi-stage build uses one stage with all the tools to build the app, and copies only the result into a clean one:

```mermaid
flowchart LR
    subgraph b [Stage build, thrown away]
        G[Compiler and tools] --> A[app]
        S[Source code] --> A
    end
    subgraph f [Final image]
        B2[app]
    end
    A -- "COPY, from stage build" --> B2
```

```dockerfile
FROM golang:1.25-alpine AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /app .

FROM scratch
COPY --from=build /app /app
USER 65534
ENTRYPOINT ["/app"]
```

| Base image | Has | Good for |
|---|---|---|
| `debian`, `ubuntu` | A full set of tools | Learning, tools |
| `...-slim` | Debian without extras | Most apps in Python, Node and so on |
| `alpine` | Very small, uses musl instead of glibc | Small images, if your libraries work with musl |
| distroless | Only the language runtime, no shell | Production |
| `scratch` | Nothing | A single static program, for example in Go |

**No secrets.** A file you delete in a later step is still in the earlier layer. Use a build secret, which is there only while one `RUN` runs and is never saved.

## Commands

```bash
docker history shop:1.0                      # which step made it big
docker images shop

docker build --target build -t shop:build .  # stop at one stage
docker build --secret id=npmrc,src=$HOME/.npmrc .
docker buildx build --platform linux/amd64,linux/arm64 -t asha/shop:1.0 --push .
docker system df                             # space used by images and build cache
docker builder prune                         # empty the build cache
```

In the Dockerfile:

```dockerfile
# the secret is a file, only during this step
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci

# keep pip's downloads between builds, but not in the image
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt

# install and clean up in the same step
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

## Gotchas

- Cleaning up in a separate `RUN` does not make the image smaller, because the files are already in the layer before. Do it in the same `RUN`.
- One changed file is enough to run `COPY . .` and everything below it again. A good `.dockerignore` helps the cache too.
- `RUN apt-get update` is saved like any other step, so rebuilding does not bring new security updates by itself. Build now and then with `--pull --no-cache`.
- On Alpine, Python packages without a musl build are compiled during the install, which is slow and needs extra tools. `slim` is often the easier choice.
- `scratch` has no shell, no CA certificates and no time zone data. HTTPS calls fail until you copy the certificates in.
- `python:3` changes over time. Use at least the minor version, such as `python:3.13-slim`.
- CI machines start with an empty cache. Use `--cache-from` and `--cache-to`, or your CI's own cache.

## Lab

Start the [lab machine](README.md#lab-machine) first.

```bash
mkdir -p /tmp/better && cd /tmp/better
printf '#include <stdio.h>\nint main(void) { puts("hello from C"); return 0; }\n' > hello.c
cat > Dockerfile <<'EOF'
FROM alpine AS build
RUN apk add --no-cache build-base
COPY hello.c .
RUN gcc -static -o /hello hello.c

FROM scratch
COPY --from=build /hello /hello
CMD ["/hello"]
EOF
docker build -q --target build -t hello:big .
docker build -q -t hello:small .
docker run --rm hello:small
docker images | grep hello                   # hundreds of MB against a few KB

sed -i 's/hello from C/changed/' hello.c     # the cache
docker build --progress=plain -t hello:small . 2>&1 | grep -E 'CACHED|RUN|COPY'    # apk add is CACHED
docker run --rm hello:small

echo my-token > token.txt                    # a secret, done wrong
printf 'FROM alpine\nCOPY token.txt /t\nRUN cat /t > /dev/null\nRUN rm /t\n' | docker build -q -t leaky -f - .
docker run --rm leaky ls /t                  # looks gone
mkdir -p out && docker save leaky | tar -x -C out
for f in out/blobs/sha256/*; do tar -xzOf $f t 2>/dev/null; done      # but it is in a layer

cat > Dockerfile.safe <<'EOF'
FROM alpine
RUN --mount=type=secret,id=token cat /run/secrets/token | wc -c > /length
EOF
docker build -q -t safe -f Dockerfile.safe --secret id=token,src=token.txt .
docker run --rm safe cat /length             # the step could read it
docker run --rm safe ls /run/secrets         # nothing was kept

docker rmi hello:big hello:small leaky safe
```

## Quiz

<details><summary>1. How does the build cache work?</summary>

Docker reuses a step if the instruction, the files it copies and all steps before it are the same. From the first change on, everything runs again. So copy the dependency list and install before you copy the code.
</details>

<details><summary>2. What is a multi-stage build?</summary>

A Dockerfile with more than one `FROM`. The first stages build the app, and the last one copies only what it needs. Compilers and source code do not end up in the final image.
</details>

<details><summary>3. How do you make an image smaller?</summary>

Use a multi-stage build, a smaller base such as `slim`, clean up in the same `RUN`, and add a `.dockerignore`. `docker history` shows which step is the largest.
</details>

<details><summary>4. You copied a key into an image and deleted it in the next step. Is it safe?</summary>

No. It is still in the earlier layer, and anyone with the image can take it out. Replace the key, and use `RUN --mount=type=secret` next time.
</details>

<details><summary>5. When would you not use Alpine?</summary>

When your libraries need glibc. Some programs do not run on musl, and some Python packages have to be compiled. A `slim` image avoids that.
</details>

### What does it print?

```bash
printf 'FROM busybox AS one\nRUN echo a > /a && echo b > /b\nFROM busybox\nCOPY --from=one /a /a\n' | docker build -q -t q5 - > /dev/null
docker run --rm q5 sh -c 'cat /a; [ -f /b ] && echo yes || echo no'
docker rmi q5 > /dev/null
```

<details><summary>Answer</summary>

```text
a
no
```

Only what you copy from the first stage gets into the final image.
</details>

---

[Previous: Dockerfile](04-dockerfile.md) · [Home](README.md) · [Next: Storage](06-storage.md)

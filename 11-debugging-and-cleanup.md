# Debugging and cleaning up

## Recall

When a container does not work, go in this order:

| Step | Question | Command |
|---|---|---|
| 1 | Is it running? What was the exit code? | `docker ps -a` |
| 2 | What did it say? | `docker logs web` |
| 3 | Was it killed for memory? | `docker inspect -f '{{.State.OOMKilled}}' web` |
| 4 | Is it started the way I think? | `docker inspect web` |
| 5 | What does it look like inside? | `docker exec -it web sh` |
| 6 | Is it listening, and where? | `docker exec web netstat -tln` |
| 7 | What happened, and when? | `docker events --since 10m --until 0s` |

| Error | Usual reason |
|---|---|
| `exec format error` | Image for another CPU type, or a script without a `#!` line |
| `no such file or directory` for a file that is there | Windows line endings in a script, or a glibc program on Alpine |
| `executable file not found in $PATH` | A typo, or the program is not in the image |
| `permission denied` | Script without `chmod +x`, or the user may not read the file |
| `port is already allocated` | Another container or program uses the host port |
| `no space left on device` | Images, build cache or logs filled the disk |

Docker does not clean up by itself. Old images, stopped containers and the build cache stay until you remove them.

## Commands

```bash
# look into it
docker logs --tail 50 -t web                 # with times
docker inspect -f '{{json .Mounts}}' web
docker inspect -f '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{$v.IPAddress}}{{end}}' web
docker diff web                              # files changed since the start
docker cp web:/app/error.log .               # works on a stopped container too

# it stops before you can look
docker run --rm -it --entrypoint sh myapp:1.0
docker commit web broken && docker run --rm -it --entrypoint sh broken       # with the files it had

# the image has no shell
docker run --rm -it --pid container:web --network container:web alpine sh    # its files are in /proc/1/root

# space
docker system df                             # -v for each image and volume
docker container prune                       # stopped containers
docker image prune -a --filter until=168h    # unused images made more than a week ago
docker builder prune                         # build cache
docker system prune                          # stopped containers, unused networks, unnamed images, cache
```

## Gotchas

- **`docker system prune -a` removes every image that no container uses, and all stopped containers.** The next start has to pull or build them again. Add `--volumes` and unnamed volumes go too.
- `docker logs` works on a stopped container, but not after `docker rm`. Do not use `--rm` while you look for a problem.
- Fixing something with `docker exec` helps only this container. Fix the Dockerfile too, or the problem comes back.
- Minimal images have no `ps`, `curl` or `sh`. Use a second container that shares the first one's namespaces.
- Scripts saved on Windows often have CRLF line endings. Add `*.sh text eol=lf` to `.gitattributes`.
- If a disk is full, look at `docker system df` and at the logs under `/var/lib/docker/containers`. `docker system df` does not count them.

## Lab

Start the [lab machine](README.md#lab-machine) first.

```bash
mkdir -p /tmp/debug && cd /tmp/debug
printf '#!/bin/sh\r\necho started\r\n' > start.sh && chmod +x start.sh          # Windows line endings
printf 'FROM alpine\nCOPY start.sh /start.sh\nCMD ["/start.sh"]\n' > Dockerfile
docker build -q -t crlf .
docker run --name crlf crlf                           # "no such file", but it is there
docker cp crlf:/start.sh - | tar -xO | head -1 | od -c | head -2      # \r at the end
sed -i 's/\r$//' start.sh
docker build -q -t crlf . && docker run --rm crlf     # started

docker run -d --name web nginx:alpine
sleep 1
docker exec web sh -c 'echo debug > /tmp/x'
docker diff web | grep /tmp
docker exec web netstat -tln
docker events --since 1m --until 0s --filter container=web --format '{{.Action}}'

docker run -d --name tiny registry.k8s.io/pause:3.10          # an image without a shell
docker exec tiny sh                                           # fails
docker run --rm --pid container:tiny alpine ps                # see its process from another container
docker run --rm --pid container:tiny --cap-add SYS_PTRACE alpine ls /proc/1/root/        # and its files

docker system df
docker rm -f crlf web tiny
docker system prune -f
docker system df
```

## Quiz

<details><summary>1. A container does not start in production. What are your first three commands?</summary>

`docker ps -a` for the exit code, `docker logs` for the message, and `docker inspect` for the settings it was started with.
</details>

<details><summary>2. How do you look inside a container that stops at once?</summary>

Start the image with a shell in place of its program: `docker run --rm -it --entrypoint sh image`. Then run the original command by hand and read the error.
</details>

<details><summary>3. How do you debug an image without a shell?</summary>

Start a second container with tools and join the first one's namespaces: `--pid container:name --network container:name`. In Kubernetes, `kubectl debug` does the same.
</details>

<details><summary>4. The disk of a Docker host is full. What do you do?</summary>

`docker system df` shows whether it is images, containers, volumes or cache. Check the log files too. Prune what is not needed, but look at volumes one by one because they hold data.
</details>

<details><summary>5. "exec /start.sh: no such file or directory", but the file is in the image. Why?</summary>

The kernel cannot find the program in the first line of the script. With Windows line endings it looks for `/bin/sh\r`. It also happens if the script wants `bash` and the image does not have it.
</details>

---

[Previous: Security](10-security.md) · [Home](README.md) · [Next: Practice](12-practice.md)

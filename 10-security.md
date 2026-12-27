# Security

## Recall

Containers share the host's kernel, so root in a container is closer to root on the host than it looks. The aim is that someone who breaks into the app can do very little from there.

| Do | Why |
|---|---|
| Run as a normal user | A break-in does not start as root |
| Drop capabilities | Root's powers are split into parts, and most apps need none |
| Make the filesystem read-only | Nothing can be changed or installed |
| Use small, recent base images | Fewer programs with holes in them |
| Scan images | Finds known holes in packages |
| Keep secrets out of the image and out of `ENV` | Both are easy to read |

**Three things that give away the host:**

| Setting | Why |
|---|---|
| `-v /var/run/docker.sock:...` | Whoever has the socket can start any container, including one with `/` mounted |
| `--privileged` | All capabilities and all devices |
| `-v /:/host` | All files of the host |

Capabilities are the parts of root's power. Docker already leaves many out. `NET_BIND_SERVICE` (ports below 1024) and `CHOWN` are in the default set. `SYS_ADMIN` and `NET_ADMIN` are not, and `SYS_ADMIN` is almost full root.

## Commands

```bash
# a strict start for a web app
docker run -d --user 1000:1000 --read-only --tmpfs /tmp \
  --cap-drop ALL --security-opt no-new-privileges \
  --memory 512m --pids-limit 200 myapp

docker run --cap-drop ALL --cap-add NET_BIND_SERVICE myapp   # give back only what it needs
docker inspect -f '{{.Config.User}}' myapp   # empty means root

# scan an image, with one of these
trivy image myapp:1.0
docker scout cves myapp:1.0
grype myapp:1.0
```

A normal user in a Dockerfile:

```dockerfile
FROM python:3.13-slim
RUN useradd --system --uid 10001 app
WORKDIR /app
COPY --chown=app . .
USER 10001
CMD ["python", "server.py"]
```

Secrets in Compose arrive as files under `/run/secrets`:

```yaml
services:
  api:
    image: shop-api
    secrets:
      - db_password

secrets:
  db_password:
    file: ./db_password.txt
```

In rootless mode the Docker daemon itself runs as a normal user, so even a full escape does not give root on the host.

## Gotchas

- Secrets in environment variables show up in `docker inspect`, in crash reports and in child processes. Files are better.
- **Do not open the Docker API on port 2375.** It has no password, and scanners find it and take over the machine.
- A normal user cannot write to folders that root made. Create and `chown` them in the Dockerfile before `USER`.
- With `--read-only`, many programs still need a place for temporary files. Add `--tmpfs /tmp` and look in the log for others.
- Use a number in `USER`. Kubernetes can then check that it is not root.
- A clean scan is true for that day only. Scan again regularly and rebuild with a new base image.
- Tools that ask for the Docker socket get full control of the host. That includes some dashboards and CI runners.

## Lab

Start the [lab machine](README.md#lab-machine) first.

```bash
docker run --rm alpine id                             # root by default
docker run --rm --user 1000 alpine id
docker run --rm --user 1000 alpine touch /etc/x       # Permission denied

docker run --rm alpine chown 1000 /etc/hostname && echo "root can chown"
docker run --rm --cap-drop ALL alpine chown 1000 /etc/hostname        # not allowed, although it is root
docker run --rm --read-only alpine touch /x           # Read-only file system
docker run --rm --read-only --tmpfs /tmp alpine sh -c 'touch /tmp/x && echo "tmp works"'

echo "only the host has this" > /root/host-file       # why the socket is dangerous
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock docker:cli docker run --rm -v /:/host alpine cat /host/root/host-file

docker run -d --name env -e PASSWORD=abc123 alpine sleep 1000
docker inspect -f '{{.Config.Env}}' env               # everyone with Docker access can read it

mkdir -p /tmp/secret && cd /tmp/secret
echo abc123 > db_password.txt
printf 'services:\n  api:\n    image: alpine\n    command: cat /run/secrets/db_password\n    secrets: [db_password]\nsecrets:\n  db_password:\n    file: ./db_password.txt\n' > compose.yaml
docker compose run --rm api < /dev/null
docker compose down

docker run --rm aquasec/trivy image --scanners vuln --severity CRITICAL alpine:3.12 2>/dev/null | head -20     # an old image
docker rm -f env
```

The last step downloads a list of known holes first, so it takes a moment.

## Quiz

<details><summary>1. Why should a container not run as root?</summary>

If someone breaks into the app, they are root in the container. Together with a kernel hole or a careless mount, that can become root on the host.
</details>

<details><summary>2. Why is mounting the Docker socket dangerous?</summary>

It gives full control of Docker, so the container can start another one with the host's `/` mounted and read or change everything.
</details>

<details><summary>3. How do you give a password to a container?</summary>

As a file: Compose secrets, Swarm or Kubernetes secrets, or a mounted file. A secret manager is better still. Never in the image, and only in `ENV` if there is no other way.
</details>

<details><summary>4. What do you do when a scan finds 200 problems?</summary>

Start with the critical ones that have a fix. Rebuild on a newer or smaller base image, which often removes most of them. Then check whether the rest can be reached in your app at all.
</details>

<details><summary>5. What does --cap-drop ALL do?</summary>

It takes away root's special powers, such as changing owners or network settings, even if the process runs as UID 0. Add back single ones with `--cap-add`.
</details>

### What does it print?

```bash
printf 'FROM busybox\nRUN echo hi > /f\nUSER 1000\nRUN id -u > /tmp/who\n' | docker build -q -t q10 - > /dev/null
docker run --rm q10 cat /tmp/who
docker run --rm q10 sh -c 'echo x > /f' 2>/dev/null || echo denied
docker run --rm --user 0 q10 id -u
docker rmi q10 > /dev/null
```

<details><summary>Answer</summary>

```text
1000
denied
0
```

`USER` is valid for the steps after it and for the container. `--user` changes it again at the start, so it is a default and not a lock.
</details>

---

[Previous: Limits, health and logs](09-limits-health-logs.md) · [Home](README.md) · [Next: Debugging and cleaning up](11-debugging-and-cleanup.md)

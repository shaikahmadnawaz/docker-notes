# Storage

## Recall

Files a container writes go to its writable layer and disappear with it. To keep them, mount something:

| Type | Where the data is | Use it for |
|---|---|---|
| Volume | In Docker's own folder, managed by Docker | Databases and anything you want to keep |
| Bind mount | A folder on the host that you choose | Source code while developing, config files |
| tmpfs | In memory | Temporary files and secrets that must not reach the disk |

| | Volume | Bind mount |
|---|---|---|
| Written as | `-v data:/var/lib/app` | `-v /srv/app:/var/lib/app` |
| If it does not exist | Created | An empty folder is created, owned by root |
| Empty on first use | Filled with what the image has at that path | Hides what the image has at that path |

If the part before the colon starts with `/` or `.`, it is a bind mount. Otherwise it is a volume name.

## Commands

```bash
docker volume create data
docker volume ls
docker volume inspect data                   # where it is on the host
docker run -d -v data:/var/lib/postgresql postgres:18
docker run -v "$PWD":/app -w /app node:24 npm test   # use the current folder
docker run -v ./app.conf:/etc/app.conf:ro myapp      # read-only
docker run --tmpfs /tmp:size=64m myapp

# the longer form says exactly what you mean
docker run --mount type=volume,source=data,target=/data myapp
docker run --mount type=bind,source=/srv/conf,target=/conf,readonly myapp

# back up a volume, and restore it
docker run --rm -v data:/data -v "$PWD":/backup alpine tar -czf /backup/data.tar.gz -C /data .
docker run --rm -v data:/data -v "$PWD":/backup alpine tar -xzf /backup/data.tar.gz -C /data

docker volume rm data
docker volume prune                          # remove unused volumes that have no name
docker volume prune -a                       # named ones too
```

## Gotchas

- **`docker volume prune -a` and `docker compose down -v` delete data for good.** Run `docker volume ls` first.
- If you mistype the host path in `-v`, Docker makes an empty folder there and the app sees nothing. `--mount` gives an error instead.
- "Permission denied" on a bind mount: the user in the container has another number (UID) than the owner on the host. Change the owner of the folder, or run with `--user "$(id -u):$(id -g)"`.
- A bind mount over `/app` hides everything the image put there, such as `node_modules`.
- A volume is filled from the image only the first time, when it is empty. A new image version does not update files that are already in the volume.
- Copying the files of a running database gives a broken backup. Use its own tool, such as `pg_dump`, or stop it first.
- Read the image's page for the right folder. `postgres` moved it from `/var/lib/postgresql/data` to `/var/lib/postgresql` in version 18.

## Lab

Start the [lab machine](README.md#lab-machine) first.

```bash
docker run --rm alpine sh -c 'echo gone > /note'
docker run --rm alpine cat /note                          # no such file

docker volume create notes
docker run --rm -v notes:/data alpine sh -c 'echo kept > /data/note'
docker run --rm -v notes:/data alpine cat /data/note      # another container sees it
docker volume inspect -f '{{.Mountpoint}}' notes

docker run --rm -v html:/usr/share/nginx/html nginx:alpine true
docker run --rm -v html:/x alpine ls /x                   # filled from the image
mkdir -p /tmp/empty
docker run --rm -v /tmp/empty:/usr/share/nginx/html nginx:alpine ls -A /usr/share/nginx/html     # hidden, nothing there

docker run --rm -v /tmp/tpyo:/conf alpine ls -A /conf     # empty, and no error
ls -d /tmp/tpyo                                           # Docker made it
docker run --rm --mount type=bind,source=/tmp/tpyo2,target=/conf alpine ls /conf      # an error

mkdir -p /tmp/mine && chmod 755 /tmp/mine
docker run --rm --user 1000 -v /tmp/mine:/out alpine touch /out/f      # Permission denied
chown 1000 /tmp/mine
docker run --rm --user 1000 -v /tmp/mine:/out alpine touch /out/f && ls -ln /tmp/mine

cd /tmp                                                   # back up, lose and restore
docker run --rm -v notes:/data -v "$PWD":/backup alpine tar -czf /backup/notes.tar.gz -C /data .
docker volume rm notes
docker run --rm -v notes:/data -v "$PWD":/backup alpine tar -xzf /backup/notes.tar.gz -C /data
docker run --rm -v notes:/data alpine cat /data/note
docker volume rm notes html
```

## Quiz

<details><summary>1. What is the difference between a volume and a bind mount?</summary>

Docker manages a volume and keeps it in its own folder. A bind mount is a host folder you choose. Use volumes for data and bind mounts for source code and config.
</details>

<details><summary>2. You removed a database container. Is the data gone?</summary>

Not if it was in a named volume: start a new container with the same volume. If it was only in the container's own layer, it is gone.
</details>

<details><summary>3. How do you back up a volume?</summary>

Mount it into a temporary container together with a host folder and make a tar file. For a database, use its dump tool instead.
</details>

<details><summary>4. A container gets "Permission denied" writing to a mounted folder. Why?</summary>

Linux compares user numbers, not names. The process runs as a UID that may not write to that folder. Change the folder's owner or the container's `--user`.
</details>

<details><summary>5. When would you use tmpfs?</summary>

For temporary files or secrets that must not be written to disk, and to give a read-only container a place to write.
</details>

### What does it print?

```bash
docker run --rm -v q6:/data busybox sh -c 'echo 1 > /data/n'
docker run --rm -v q6:/data busybox sh -c 'echo 2 >> /data/n'
docker run --rm -v q6:/other busybox cat /other/n
docker volume rm q6 > /dev/null
```

<details><summary>Answer</summary>

```text
1
2
```

Three containers share one volume. The path inside each of them does not matter.
</details>

---

[Previous: Better images](05-better-images.md) · [Home](README.md) · [Next: Networking](07-networking.md)

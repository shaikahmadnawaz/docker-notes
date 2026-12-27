# Running containers

## Recall

A container lives as long as its main process (PID 1). When that ends, the container stops, but it stays on disk until you remove it.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Running: docker run
    Running --> Exited: process ends or docker stop
    Exited --> Running: docker start
    Exited --> [*]: docker rm
```

`docker stop` sends SIGTERM, waits 10 seconds and then sends SIGKILL. `docker kill` sends SIGKILL at once.

| Exit code | Meaning |
|---|---|
| 0 | Finished normally |
| 1 to 124 | The program's own error |
| 125 | Docker could not start the container, for example a bad option |
| 126 | The command was found but cannot be run |
| 127 | The command was not found |
| 137 | Killed with SIGKILL: out of memory, `docker kill`, or too slow to stop |
| 143 | Ended by SIGTERM |

| Restart policy | Starts again after a crash | After a reboot |
|---|---|---|
| `no` (default) | No | No |
| `on-failure:5` | Yes, up to 5 times, unless it exited with 0 | No |
| `always` | Yes | Yes, even if you had stopped it |
| `unless-stopped` | Yes | Yes, unless you had stopped it |

## Commands

```bash
docker run -d --name web -p 8080:80 nginx:alpine     # in the background, host port 8080
docker run -it --rm alpine sh                # a shell, removed when you leave
docker run -d --restart unless-stopped nginx:alpine
docker run -e COLOR=blue --env-file app.env myapp    # environment variables

docker ps                                    # running
docker ps -a                                 # stopped ones too
docker logs -f --tail 100 web                # follow the log
docker logs --since 10m web
docker exec -it web sh                       # a shell in a running container
docker cp web:/etc/nginx/nginx.conf .        # copy a file out, or in
docker stats --no-stream                     # CPU and memory use
docker port web                              # published ports

docker stop web
docker start web
docker rm web                                # -f for a running one
docker rename web old-web
docker update --restart unless-stopped web   # change some settings without a new container
docker container prune                       # remove all stopped containers
```

`docker run` is `docker create` plus `docker start`. It makes a new container every time.

## Gotchas

- Options go before the image name. In `docker run nginx -p 80:80`, the `-p` is passed to nginx.
- `-p 8080:80` is host first, then container. It opens the port on every network interface. Use `-p 127.0.0.1:8080:80` to keep it on this machine.
- A container that exits at once has a main process that ended. A program that puts itself in the background does this. Run it in the foreground.
- PID 1 ignores SIGTERM unless the program handles it, so `docker stop` takes 10 seconds and gives 137. Handle the signal in your app, or use `docker run --init`.
- You cannot add a port or a volume to an existing container. Remove it and run a new one.
- Changes made with `docker exec` are lost with the container. Put them in the image.
- `docker attach` connects you to PID 1, so `Ctrl+C` can stop the container. You usually want `docker exec`.

## Lab

Start the [lab machine](README.md#lab-machine) first.

```bash
docker run -d --name web -p 8080:80 nginx:alpine
sleep 1
wget -qO- localhost:8080 | grep '<title>'
docker logs --tail 2 web
docker exec web nginx -v
docker port web

docker run --name short alpine echo done      # ends at once
docker ps -a --filter name=short              # Exited (0)
docker logs short                             # its log is still there

docker run --rm alpine sh -c 'exit 3' ; echo "exit code $?"
docker run --rm alpine nosuchcommand ; echo "exit code $?"        # 127

docker run -d --name stubborn alpine sleep 1000
time docker stop stubborn                     # 10 seconds
docker inspect -f '{{.State.ExitCode}}' stubborn      # 137
docker run -d --init --name polite alpine sleep 1000
time docker stop polite                       # quick
docker inspect -f '{{.State.ExitCode}}' polite        # 143

docker run -d --name crash --restart on-failure:3 alpine sh -c 'sleep 1; exit 1'
sleep 8
docker inspect -f 'restarts: {{.RestartCount}}' crash

docker rm -f web short stubborn polite crash
```

## Quiz

<details><summary>1. A container stops right after you start it. What do you check?</summary>

`docker ps -a` for the exit code and `docker logs` for the reason. If the code is 0, the main process finished or went into the background.
</details>

<details><summary>2. What is the difference between docker run, start and exec?</summary>

`run` makes a new container from an image. `start` starts an existing one that is stopped. `exec` runs another command in one that is running.
</details>

<details><summary>3. What does -p 8080:80 mean?</summary>

Traffic to port 8080 on the host goes to port 80 in the container.
</details>

<details><summary>4. docker stop takes ten seconds every time. Why?</summary>

The main process ignores SIGTERM, so Docker waits and then kills it. Handle SIGTERM in the app, start it without a shell in between, or use `--init`.
</details>

<details><summary>5. What is the difference between always and unless-stopped?</summary>

Both restart after a crash. If you stopped the container yourself and the daemon or machine restarts, `always` starts it again and `unless-stopped` does not.
</details>

### What does it print?

```bash
docker run --name q1 alpine sh -c 'echo hi > /f'
docker start q1 > /dev/null
docker run --rm alpine cat /f 2>/dev/null || echo missing
docker cp -q q1:/f - | tar -xO
docker rm q1 > /dev/null
```

<details><summary>Answer</summary>

```text
missing
hi
```

The file is in the writable layer of `q1`. A new container from the same image does not have it.
</details>

---

[Previous: How containers work](01-how-containers-work.md) · [Home](README.md) · [Next: Images and registries](03-images-and-registries.md)

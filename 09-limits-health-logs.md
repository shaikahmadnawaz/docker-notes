# Limits, health and logs

## Recall

By default a container has no limits, no health check, and a log that grows for ever. Set all three before you run anything important.

**Limits.** What happens at the limit is different for memory and CPU:

| | At the limit |
|---|---|
| Memory | The kernel kills a process in the container. If it is PID 1, the container stops with exit code 137 |
| CPU | The container is slowed down, not killed |

**Health.** Docker runs your health command from time to time. Exit code 0 means healthy, 1 means unhealthy.

| Option | Default | Means |
|---|---|---|
| `interval` | 30s | Time between checks |
| `timeout` | 30s | A check that takes longer has failed |
| `retries` | 3 | Failures in a row before it is "unhealthy" |
| `start-period` | 0s | Failures in this time do not count, for slow starts |

**Logs.** Docker keeps what the main process prints to stdout and stderr. So the app should print its log and not write it to a file. The default log driver, `json-file`, never deletes anything unless you tell it to.

## Commands

```bash
docker run -d --memory 512m --cpus 1.5 --pids-limit 200 myapp
docker update --memory 1g --memory-swap 1g web       # change it while running
docker stats                                 # use and limit, live
docker inspect -f '{{.State.OOMKilled}}' web # was it killed for memory?

docker run -d --health-cmd 'wget -qO- http://127.0.0.1/ || exit 1' --health-interval 10s nginx:alpine
docker ps --filter health=unhealthy
docker inspect -f '{{json .State.Health}}' web       # results of the last checks

docker run -d --log-opt max-size=10m --log-opt max-file=3 myapp
docker inspect -f '{{.LogPath}}' web         # the log file on the host
```

In a Dockerfile:

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=20s CMD wget -qO- http://127.0.0.1:8000/health || exit 1
```

In Compose:

```yaml
services:
  api:
    image: shop-api
    mem_limit: 512m
    cpus: 1.5
    logging:
      driver: json-file
      options:
        max-size: 10m
        max-file: "3"
```

For all new containers on a machine, in `/etc/docker/daemon.json`. Restart Docker afterwards:

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

## Gotchas

- Docker does not restart an unhealthy container. It only marks it. Swarm acts on it, Kubernetes has its own checks, and Compose uses it for `depends_on`.
- `free` and `nproc` inside a container show the whole machine. Older programs then use too much. Recent Java and Go versions read the container's limits.
- With `--memory` alone, the container can use the same amount again as swap. Set `--memory-swap` to the same value to stop that.
- The kernel can kill a child process and leave PID 1 running. The container then stays up, but part of the app is gone. `OOMKilled` is true in this case too.
- The health command runs inside the container, so the tool has to be there. `curl` is missing in many small images.
- A disk that fills up under `/var/lib/docker/containers` is container logs. New log settings apply only to containers made afterwards.
- `docker logs` is empty if the app writes to a file. Images like `nginx` link their log files to stdout for this reason.
- A health check that also tests the database marks every copy of the app as unhealthy when the database is down.

## Lab

Start the [lab machine](README.md#lab-machine) first.

```bash
docker run --name greedy --memory 20m --memory-swap 20m alpine tail /dev/zero      # wants endless memory
docker inspect -f 'exit {{.State.ExitCode}}, killed for memory: {{.State.OOMKilled}}' greedy

docker run -d --name busy --cpus 0.5 alpine sh -c 'while true; do :; done'
sleep 3
docker stats --no-stream --format '{{.Name}} {{.CPUPerc}}' busy       # about 50%
docker update --cpus 0.2 busy
sleep 3
docker stats --no-stream --format '{{.Name}} {{.CPUPerc}}' busy       # about 20%

docker run -d --name web --health-cmd 'wget -qO- http://127.0.0.1/ || exit 1' --health-interval 1s --health-retries 2 nginx:alpine
sleep 3
docker ps --format '{{.Names}} {{.Status}}' --filter name=web         # healthy
docker exec web rm /usr/share/nginx/html/index.html                   # break it
sleep 4
docker ps --format '{{.Names}} {{.Status}}' --filter name=web         # unhealthy, but still running

docker run -d --name chatty --log-opt max-size=10k --log-opt max-file=2 alpine sh -c 'i=0; while [ $i -lt 5000 ]; do i=$((i+1)); echo "line $i"; done; sleep 1000'
sleep 3
ls -lh $(docker inspect -f '{{.LogPath}}' chatty)*                    # two small files
docker logs chatty | tail -1                                          # the newest lines are kept
docker logs chatty | wc -l                                            # the old ones are gone
docker rm -f greedy busy web chatty
```

## Quiz

<details><summary>1. A container keeps stopping with exit code 137. What do you do?</summary>

Look at `docker inspect` for `OOMKilled` and at `dmesg` on the host. If memory is the cause, find out what uses it, then fix the leak or raise the limit. If not, something sent SIGKILL, such as a slow `docker stop`.
</details>

<details><summary>2. What happens when a container reaches its CPU limit?</summary>

It gets slower. The kernel makes it wait, but does not kill it.
</details>

<details><summary>3. Does Docker restart an unhealthy container?</summary>

No. Restart policies react when the main process ends. An unhealthy container is still running.
</details>

<details><summary>4. The disk is full because of Docker logs. What now?</summary>

Set `max-size` and `max-file` in `daemon.json` or for each container, and make the containers again. To free space at once, shorten the log file with `truncate -s 0`.
</details>

<details><summary>5. Where should an app in a container write its log?</summary>

To stdout and stderr. Docker collects it, `docker logs` shows it, and log tools can pick it up.
</details>

### What does it print?

```bash
docker run --rm --memory 100m busybox cat /sys/fs/cgroup/memory.max
docker run --rm busybox cat /sys/fs/cgroup/memory.max
```

<details><summary>Answer</summary>

```text
104857600
max
```

100 MB in bytes, and no limit at all for the second one.
</details>

---

[Previous: Compose](08-compose.md) · [Home](README.md) · [Next: Security](10-security.md)

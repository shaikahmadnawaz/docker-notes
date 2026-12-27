# Networking

## Recall

Every container gets its own network with its own IP address. Containers on the same Docker network can reach each other. The outside world reaches only the ports you publish.

| Network | What you get |
|---|---|
| One you create | Containers find each other by name. Use this |
| `bridge` (default) | They can reach each other by IP address only, not by name |
| `host` | No separate network. The container uses the host's ports directly |
| `none` | No network at all |

Which address to use depends on where you are:

| From | To | Use |
|---|---|---|
| The host | A container | `localhost:<published port>` |
| A container | Another container on the same network | `<container name>:<container port>` |
| A container | The host | `host.docker.internal` |

This page is what you need every day. For bridges, NAT and iptables underneath, see [Docker networking](https://github.com/shaikahmadnawaz/networking-notes/blob/main/10-docker-networking.md) in networking-notes.

## Commands

```bash
docker network create shop
docker run -d --name db --network shop postgres:18
docker run -d --name api --network shop -p 8080:3000 shop-api
docker network ls
docker network inspect shop                  # which containers are in it
docker network connect shop web              # add a running container
docker network disconnect shop web
docker network rm shop

docker run -p 8080:80 nginx                  # every interface
docker run -p 127.0.0.1:8080:80 nginx        # this machine only
docker run -p 80 nginx                       # a free port. docker port shows which

docker run --add-host host.docker.internal:host-gateway myapp        # needed on Linux
docker run --rm -it --network container:api nicolaka/netshoot        # network tools inside api's network
```

## Gotchas

- `localhost` inside a container is that container. An app looking for its database on `localhost` finds nothing. Use the other container's name.
- Between containers, use the container port, not the published one. With `-p 5433:5432`, other containers still connect to 5432.
- An app that listens on `127.0.0.1` in its container cannot be reached, even with `-p`. It has to listen on `0.0.0.0`.
- Containers on the same network do not need `-p` to talk to each other. Do not publish the database at all.
- **Published ports skip ufw on Linux**, because Docker writes its own firewall rules. Use `127.0.0.1:` or do not publish.
- "Port is already allocated" means another container or program has the host port.
- IP addresses change when containers are made again. Never write them into a config.

## Lab

Start the [lab machine](README.md#lab-machine) first.

```bash
docker run -d --name web1 nginx:alpine       # default network
docker run --rm busybox wget -qO- -T 3 http://web1 || echo "no names on the default network"
docker rm -f web1

docker network create shop
docker run -d --name web --network shop nginx:alpine
sleep 1
docker run --rm --network shop busybox wget -qO- http://web | grep '<title>'       # by name, without -p
wget -qO- -T 3 localhost:80 || echo "not published, so the host cannot use localhost"
docker run --rm busybox wget -qO- -T 3 http://web || echo "other network"

docker run --rm --network shop busybox wget -qO- -T 3 http://localhost || echo "localhost is this container"

docker run -d --name lonely -p 8082:80 busybox httpd -f -p 127.0.0.1:80      # listens in the wrong place
sleep 1
wget -qO- -T 3 localhost:8082 || echo "published, but only listening on 127.0.0.1"
docker run --rm --network container:lonely busybox netstat -tln              # shows 127.0.0.1:80

docker run --rm --network none busybox ip a | grep inet      # loopback only
docker run -d --name first -p 8083:80 nginx:alpine
docker run -d --name second -p 8083:80 nginx:alpine          # port is already allocated
docker rm -f web lonely first second && docker network rm shop
```

## Quiz

<details><summary>1. Two containers cannot find each other by name. Why?</summary>

They are on the default network, or on two different ones. Create a network and put both in it.
</details>

<details><summary>2. Your app in a container cannot connect to a database at localhost:5432. Why?</summary>

`localhost` is the app's own container. Use the database container's name on a shared network, or `host.docker.internal` if the database runs on the host.
</details>

<details><summary>3. A container runs and the port is published, but you get no answer. What do you check?</summary>

That the app listens on `0.0.0.0` and not `127.0.0.1`, that the container port in `-p` is the one the app uses, and the container's log.
</details>

<details><summary>4. What does --network host do?</summary>

The container shares the host's network, so there is no `-p` and no isolation, and ports can clash. It works on Linux, and in Docker Desktop only if you turn it on.
</details>

<details><summary>5. How do you keep a database from being reached from outside?</summary>

Do not publish its port. The app reaches it by name over their shared network. If you need it on the host, publish to `127.0.0.1`.
</details>

### What does it print?

```bash
docker network create q7 > /dev/null
docker run -d --name q7web --network q7 -p 8084:80 busybox sh -c 'echo hi > /index.html; httpd -f -p 80 -h /' > /dev/null
sleep 1
docker run --rm --network q7 busybox wget -qO- -T 3 http://q7web:80
docker run --rm --network q7 busybox wget -qO- -T 3 http://q7web:8084 2>/dev/null || echo failed
docker rm -f q7web > /dev/null ; docker network rm q7 > /dev/null
```

<details><summary>Answer</summary>

```text
hi
failed
```

Port 8084 exists on the host only. Other containers use the container's own port, 80.
</details>

---

[Previous: Storage](06-storage.md) · [Home](README.md) · [Next: Compose](08-compose.md)

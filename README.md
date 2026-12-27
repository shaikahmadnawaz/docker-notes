# Docker Notes

Docker notes for daily work and interviews, from the first container to running them safely.

Each topic starts with a short summary, then the commands, the mistakes people usually make, a lab you can paste, and a quiz with the answers hidden. Most quizzes end with a few commands where you say what they print.

## How to revise

If you are new to Docker, go through 01 to 08 in order and run every lab. That is enough to build and run your own apps. Then do 09 to 11 before you put anything in production.

If you already use Docker, start with [Practice](12-practice.md). It gives you ten broken setups to fix. Read the notes only for the ones you could not solve.

If a container will not start right now, go to the tables at the top of [Debugging](11-debugging-and-cleanup.md).

With five minutes left before an interview, read the [cheatsheet](cheatsheet.md).

## Topics

| # | Topic | Covers |
|---|---|---|
| | Basics | |
| 01 | [How containers work](01-how-containers-work.md) | Images, namespaces, cgroups, containerd |
| 02 | [Running containers](02-running-containers.md) | run, logs, exec, exit codes, restart policies |
| 03 | [Images and registries](03-images-and-registries.md) | Layers, tags, digests, push and pull |
| | Building | |
| 04 | [Dockerfile](04-dockerfile.md) | Instructions, CMD and ENTRYPOINT, .dockerignore |
| 05 | [Better images](05-better-images.md) | Cache, multi-stage builds, base images, build secrets |
| | Apps with several containers | |
| 06 | [Storage](06-storage.md) | Volumes, bind mounts, permissions, backups |
| 07 | [Networking](07-networking.md) | Names, ports, localhost |
| 08 | [Compose](08-compose.md) | compose.yaml, .env, waiting for a database |
| | Running for real | |
| 09 | [Limits, health and logs](09-limits-health-logs.md) | Memory, CPU, health checks, log size |
| 10 | [Security](10-security.md) | Users, capabilities, secrets, the Docker socket |
| 11 | [Debugging and cleaning up](11-debugging-and-cleanup.md) | Common errors, images without a shell, disk space |
| 12 | [Practice](12-practice.md) | Ten broken setups with solutions |

Related notes: [linux-notes](https://github.com/shaikahmadnawaz/linux-notes), [networking-notes](https://github.com/shaikahmadnawaz/networking-notes), [shell-scripting-notes](https://github.com/shaikahmadnawaz/shell-scripting-notes) and [git-notes](https://github.com/shaikahmadnawaz/git-notes).

## Lab machine

You need [Docker](https://docs.docker.com/get-started/get-docker/) on Windows, macOS or Linux. The labs run in a container that has its own Docker inside, so your own images, containers and volumes stay as they are. Start it and open a shell in it:

```bash
docker run -d --name docker-lab --privileged docker:dind
docker exec -it docker-lab sh
```

If the first `docker` command in there says it cannot connect, wait a few seconds. You can keep one lab machine for all the labs, because each one cleans up after itself.

When you are done, type `exit` and remove it with everything inside:

```bash
docker rm -fv docker-lab
```

`--privileged` gives this container almost full control of your machine. That is needed to run Docker inside Docker. Do not use it for normal apps. [Security](10-security.md) explains why.

## Contributing

Found a mistake or have a better quiz question? See [CONTRIBUTING.md](CONTRIBUTING.md).

## Further reading

The [Docker documentation](https://docs.docker.com/) has every option. The [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) and [building best practices](https://docs.docker.com/build/building/best-practices/) are the two pages worth reading in full.

## License

[MIT](LICENSE)

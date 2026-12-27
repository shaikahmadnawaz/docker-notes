# How containers work

## Recall

A container is a normal process on the host that the kernel shows a limited view of the machine. It is not a small virtual machine.

| | Container | Virtual machine |
|---|---|---|
| Kernel | Shares the host's | Has its own |
| Starts in | Under a second, usually | Many seconds |
| Size | Megabytes | Gigabytes |
| Isolation | Good, but one kernel for all | Stronger |

An image is a read-only package of files plus settings such as the command to run. A container is a running (or stopped) copy of an image with a thin writable layer on top. Many containers can use the same image.

Three parts of the Linux kernel do the work:

| Part | Does |
|---|---|
| Namespaces | Limit what a process sees: its own process list, network, hostname, mounts, users |
| cgroups | Limit what it uses: memory, CPU, number of processes |
| Overlay filesystem | Stacks the read-only image layers and the writable layer into one folder tree |

What happens on `docker run`:

```mermaid
flowchart LR
    C[docker command] --> D[dockerd]
    D --> CD[containerd]
    CD --> R[runc]
    R --> P[Your process]
    H[(Registry)] -- image --> CD
```

`docker` only sends requests to `dockerd`, the daemon. `containerd` handles images and container life cycles, and `runc` asks the kernel to create the namespaces and cgroups. Kubernetes uses containerd directly, without `dockerd`, and runs the same images. The image format is a standard called OCI.

On Windows and macOS, Docker Desktop runs a small Linux virtual machine, and the containers live in there.

## Commands

```bash
docker version                       # client and server versions
docker info                          # storage driver, cgroup version, number of containers
docker run --rm alpine uname -r      # the host's kernel version
docker top web                       # a container's processes, with their host PIDs
docker inspect web                   # everything Docker knows about it
docker inspect -f '{{.State.Pid}}' web       # its main process on the host
lsns -p PID                          # its namespaces (on a Linux host)
```

## Gotchas

- "Cannot connect to the Docker daemon" means `dockerd` is not running or you may not use its socket. On Linux check `systemctl status docker` and whether you are in the `docker` group.
- **Being in the `docker` group is the same as being root on that machine.** Anyone who can start containers can mount `/` into one.
- A Linux container needs a Linux kernel. That is why Docker Desktop needs a virtual machine.
- An image is built for a CPU type. An `amd64` image on an ARM machine is slow or fails with "exec format error".
- What you change inside a container is lost when the container is removed. Keep data in a [volume](06-storage.md).

## Lab

Start the [lab machine](README.md#lab-machine) first.

```bash
uname -r
docker run --rm alpine uname -r               # the same kernel
docker run --rm alpine head -1 /etc/os-release
docker run --rm busybox ls /                  # different files

docker run -d --name one alpine sleep 1000
docker exec one ps                            # it sees only its own processes, sleep is PID 1
docker top one                                # the host sees the same process with another PID
docker exec one hostname                      # its own hostname

pid=$(docker inspect -f '{{.State.Pid}}' one)
ls -l /proc/$pid/ns                           # the namespaces
ls -l /proc/$$/ns                             # your shell has other ones
docker run --rm --memory 50m alpine cat /sys/fs/cgroup/memory.max      # the cgroup limit: 52428800

docker run -d --name two alpine sleep 1000
docker exec one touch /only-in-one
docker exec two ls /only-in-one               # not there, each has its own writable layer
docker diff one                               # A means added
docker rm -f one two
```

## Quiz

<details><summary>1. What is the difference between an image and a container?</summary>

An image is a read-only package of files and settings. A container is a process started from it, with its own writable layer. You can start many containers from one image.
</details>

<details><summary>2. How is a container different from a virtual machine?</summary>

A container shares the host's kernel and is only an isolated process, so it starts fast and is small. A virtual machine runs its own kernel on virtual hardware, which isolates better but costs more.
</details>

<details><summary>3. What are namespaces and cgroups?</summary>

Namespaces limit what a process can see. cgroups limit how much it can use.
</details>

<details><summary>4. What do dockerd, containerd and runc each do?</summary>

`dockerd` answers the `docker` command and handles builds, networks and volumes. `containerd` manages images and running containers. `runc` creates one container and then exits.
</details>

<details><summary>5. Kubernetes dropped Docker. Do your images still work?</summary>

Yes. It dropped `dockerd` as the program that runs containers. Images follow the OCI standard and run on containerd the same way.
</details>

---

[Home](README.md) · [Next: Running containers](02-running-containers.md)

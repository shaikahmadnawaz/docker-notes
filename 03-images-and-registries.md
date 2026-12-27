# Images and registries

## Recall

An image is a stack of layers. Each layer holds the files one build step added or changed. Images that share a base share those layers, on disk and when you pull.

A full image name has four parts:

```text
ghcr.io / asha/shop : 1.4.2
registry  repository  tag
```

If you leave parts out, Docker fills them in: `nginx` means `docker.io/library/nginx:latest`.

| | Tag | Digest |
|---|---|---|
| Looks like | `nginx:1.29` | `nginx@sha256:25a0ee...` |
| Can it change? | Yes, the owner can move it | No, it is a hash of the content |
| Use it for | People | Builds that must be the same every time |

A registry stores images. Docker Hub is the default. Others are GitHub (`ghcr.io`), AWS ECR, Google Artifact Registry and Azure ACR, and you can run your own.

One tag can cover several CPU types. Docker pulls the one that fits your machine.

## Commands

```bash
docker pull nginx:1.29-alpine
docker images                                # local images
docker images --digests
docker history nginx:alpine                  # layers and the steps that made them
docker image inspect nginx:alpine            # settings: command, ports, variables
docker buildx imagetools inspect nginx:alpine        # CPU types and digest, without pulling

docker tag shop:1.4.2 ghcr.io/asha/shop:1.4.2        # a second name for the same image
docker login ghcr.io -u asha --password-stdin < token.txt
docker push ghcr.io/asha/shop:1.4.2

docker save shop:1.4.2 | gzip > shop.tar.gz  # to a file, for a machine without a network
docker load -i shop.tar.gz
docker rmi shop:1.4.2                        # remove a name, and the image if it was the last one
docker image prune                           # remove images without a name
docker image prune -a                        # remove all images no container uses
```

Tags worth pushing for your own images: the version (`1.4.2`) and the Git commit (`git-a1b2c3d`), so that you can always tell which code is running.

## Gotchas

- `latest` is only the tag you get when you give none. It is not always the newest version, and Docker does not update your copy by itself.
- Do not deploy `latest`. You cannot tell what is running, and going back to the old version is hard.
- `docker run` uses the local image if there is one, even if the registry has a newer one under the same tag. Use `docker pull` or `docker run --pull always`.
- "Denied" or "repository does not exist" when you pull can mean three things: a wrong name, a private image, or no login.
- Docker Hub limits how many images you can pull without logging in. In CI, log in or use a mirror.
- `docker rmi` fails if a container uses the image, even a stopped one.
- Use official images or ones from a publisher you trust. Anyone can push to Docker Hub.

## Lab

Start the [lab machine](README.md#lab-machine) first. It runs its own registry.

```bash
docker pull alpine
docker images
docker history alpine
docker image inspect -f '{{.Config.Cmd}} {{.Architecture}}' alpine
docker buildx imagetools inspect alpine | grep Platform | head -5      # one tag, many CPU types

docker run -d --name registry -p 5000:5000 registry:3
sleep 2
docker tag alpine localhost:5000/tools:1.0
docker push localhost:5000/tools:1.0
wget -qO- localhost:5000/v2/tools/tags/list

docker rmi localhost:5000/tools:1.0
docker run --rm localhost:5000/tools:1.0 echo "pulled from my own registry"

echo 'FROM alpine
RUN echo v2 > /version' | docker build -q -t localhost:5000/tools:1.0 -       # same tag, new content
docker push -q localhost:5000/tools:1.0
docker run --rm localhost:5000/tools:1.0 cat /version         # the tag moved

docker save alpine -o /tmp/alpine.tar && ls -lh /tmp/alpine.tar
docker rm -fv registry
```

## Quiz

<details><summary>1. What is the difference between a tag and a digest?</summary>

A tag is a name that can be moved to another image. A digest is a hash of the content, so it always means the same image.
</details>

<details><summary>2. Why is it a bad idea to deploy latest?</summary>

It can point to something different tomorrow, so two servers can run different versions, and you have no name for the version to go back to. Use a version tag or a digest.
</details>

<details><summary>3. What does docker pull nginx really ask for?</summary>

`docker.io/library/nginx:latest`, in the variant for your CPU type.
</details>

<details><summary>4. You pushed a new image under the same tag, but the server runs the old one. Why?</summary>

The server already has an image with that tag and does not look for a new one. Run `docker pull` and start a new container. Better, use a new tag for each version.
</details>

<details><summary>5. An image runs on your Mac but gives "exec format error" on the server. Why?</summary>

It was built for ARM and the server is `amd64`. Build for the right type with `docker build --platform linux/amd64`, or for both.
</details>

### What does it print?

```bash
docker pull -q alpine > /dev/null
docker tag alpine first
docker tag alpine second
docker rmi first > /dev/null
docker run --rm second echo still works
docker rmi second > /dev/null
```

<details><summary>Answer</summary>

```text
still works
```

`first` and `second` are names for one image. Removing one name leaves the other.
</details>

---

[Previous: Running containers](02-running-containers.md) · [Home](README.md) · [Next: Dockerfile](04-dockerfile.md)

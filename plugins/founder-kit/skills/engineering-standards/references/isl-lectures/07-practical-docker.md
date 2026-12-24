# Shipping Code in the Age of AI: Practical Docker

Source: JP Burford, Innovation Sprint Lab lecture, November 3, 2026. Slides: https://innovationsprintlab.com/slides/2026-11-03-practical-docker.pdf. Shared publicly with the author's permission.

## When to load this
Load when the user asks about Docker, containers, a Dockerfile, docker compose, a devcontainer or Codespaces, running a local database or service in a container, CI that builds images, or a service that does not fit on Vercel's serverless runtime. This stack deploys on Vercel, so treat Docker as a tool for dev parity, local services, CI and non-serverless workloads, not as a reason to change the deploy target.

## Rules

### Where Docker fits for this stack
- Use containers for local development dependencies: a local Postgres (or the Supabase local stack) or other services run in containers so they do not clutter the developer's machine and every contributor gets the same setup.
- Use containers in CI: pipelines such as GitHub Actions boot ephemeral containers to run tests and build artifacts on every commit.
- Use a container for workloads that do not fit serverless limits (long-running workers, a custom runtime, a service needing system packages). The lecture lists Google Cloud Run, AWS Fargate and Vercel as managed platforms that run containers. For this stack Vercel builds the Next.js app from source, so do not add a Dockerfile for the Next.js app to deploy it, and do not recommend leaving Vercel. Reach for a container host only for a workload Vercel cannot run.
- Do not reach for Kubernetes or other orchestrators (Kubernetes, AWS ECS, Mesos) at startup scale. The lecture presents them as the way to manage many containers across machines, which a 1 to 3 person team does not have. Mention them only if the user asks.
- Do not worry about virtual machines. Unless you run your own datacenter you will not manage them directly.

### Writing and using a Dockerfile
- Treat the Dockerfile as the single definition of the image: a plain text file of build instructions, each of which creates a layer.
- Order instructions so rarely changing layers come first. Docker re-runs a layer only when its inputs change, so copy the dependency manifests and install before copying the rest of the source.
- Use a multi-stage build: one stage to install and build, a final stage that copies only what it needs to run. This keeps the shipped image small.
- Pin the base image tag (for example a specific Node major with the alpine variant), not `latest`, so builds are reproducible.
- To learn how a common image is built, read its Dockerfile on Docker Hub.
- Never bake secrets into an image layer or copy `.env` files into it. Inject values at run time (SKILL.md section 10).

```dockerfile
# stage 1: install and build
FROM node:20-alpine AS build
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# stage 2: runtime image with only what it needs
FROM node:20-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /usr/src/app/dist ./dist
EXPOSE 8080
CMD ["npm", "start"]
```
The lecture's slide shows the same two-stage shape (install in a build stage, copy `node_modules` into a fresh runtime stage, `EXPOSE 8080`, `CMD ["npm", "start"]`). The sample above adds an explicit build step so it is runnable.

### Containers are disposable, so externalize state
- Assume anything written inside a container is lost when it is removed. Never rely on the container filesystem for data.
- Map databases and persistent files to a volume outside the container. A local Postgres without a volume loses its data on every recreate.
- To change a running container, build and deploy a new image. Do not patch a running one by hand.
- Do not run your database on the same machine as your web server, and do not expose it to the internet. Separate workloads so a runaway query or a breach in one cannot take down or open up the other. This is why a managed Supabase/Postgres is kept apart from the app.

```yaml
# docker-compose.yml: local Postgres whose data survives container recreation
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: local-dev-only
    ports:
      - "127.0.0.1:5432:5432"   # local only, never exposed beyond this machine
    volumes:
      - pgdata:/var/lib/postgresql/data
volumes:
  pgdata:
```
Start it with `docker compose up -d`. This sample is an illustration of the compose and volume ideas in the lecture. The password is a throwaway local value and never a real credential.

### Everyday commands
- `docker build -t <name> .` builds an image from the Dockerfile in the current directory.
- `docker pull <image>` fetches an image from a registry.
- `docker run <image>` creates and starts a container from an image.
- `docker compose up` starts every service in the compose file, with networks and volumes, from one YAML definition.

### Choosing tooling
- The default is Docker (Docker Engine plus Docker Desktop). It is the lecture's focus and preference.
- Drop-in alternatives with the same CLI: Podman (daemonless and rootless, often usable by aliasing `docker` to `podman`), Rancher Desktop (open-source replacement for Docker Desktop with no commercial license), and OrbStack (fast, low-memory, macOS-native). Buildah only builds images and does not run them. containerd is the runtime under Docker and Kubernetes, usually paired with `nerdctl`.
- If the user already has one of these installed, use it rather than telling them to switch.

### Registries and images
- Tag images with explicit version numbers so you can trace what is deployed and roll back quickly when a deploy fails.
- Use a private registry (GitHub Container Registry, Azure Container Registry) for proprietary application images. Public Docker Hub is for open-source base images.
- Automated pipelines build the image on commit, push it to the registry, then trigger the deploy. Use the registry's access controls and vulnerability scanning.

### Reproducible dev environments
- Prefer a version-controlled dev environment over a wiki of setup steps. A `devcontainer.json` at the repo root defines base image, extensions, environment variables and post-create commands, and GitHub Codespaces or a local editor can open the repo in it.
- Benefits the lecture gives for Codespaces: it removes "works on my machine", onboards new people in minutes, works from any device with a browser, switches cleanly between branches and projects, forwards the app's ports to your browser, and offers machines from 2 to 32 cores. It integrates with branches, commits and PRs.

## Checklist
- [ ] Is Docker needed here? (local service, CI, reproducible dev, or a workload Vercel cannot run). If not, skip it.
- [ ] Base image pinned, dependency layers ordered before source copy, multi-stage build.
- [ ] No secrets in the image or in git. Values injected at run time.
- [ ] Every stateful container has a volume.
- [ ] Database not publicly exposed and not co-located with the web server.
- [ ] Images tagged by version for rollback.

## Concepts worth knowing
- Why virtual servers: buying hardware costs capital and time, running it costs more, an early product needs a fraction of a machine, and mixed workloads on one box create risk. Leasing virtual servers means no upfront cost, easy provisioning and teardown, and paying only for what you use.
- Virtual machine versus container: a VM virtualizes hardware through a hypervisor and carries a full guest OS (strong isolation, gigabytes, minutes to start). A container virtualizes the operating system, shares the host kernel through namespaces, and is megabytes in size and starts in milliseconds. Clouds often run containers inside VMs to get both.
- Container principles: ephemeral lifecycle, layered construction (shared read-only layers save space), immutable images, kernel sharing, externalized state.
- Image versus container: an image is a read-only template built from a Dockerfile, portable and consistent. A container is a running instance of an image, isolated, with changes lost when it stops by default.
- Docker ecosystem: Docker Desktop (engine plus GUI), Docker CLI (`build`, `pull`, `run`), Docker Compose (multi-container apps from one YAML file), Docker Hub (the public registry).
- Container registry: central store and distribution point for images, like a package manager. It deduplicates shared layers so updates transfer only changed layers, supports tags for rollback, access control and scanning, and is the hand-off point between CI and deployment.
- Where containers show up: local development, CI/CD, serverless and PaaS hosts, orchestrated microservices, and edge computing.
- Orchestration means automated management of many containers. Kubernetes is the most widely used. Amazon ECS is the simpler AWS-specific option. Apache Mesos is a general cluster manager. Not needed for a small team.

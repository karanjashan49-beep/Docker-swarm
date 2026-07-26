# Docker Swarm

Docker Swarm is Docker's native container orchestration tool. It turns a group of Docker hosts (physical or virtual machines) into a single, virtual cluster called a **swarm**, letting you deploy, scale, and manage containerized applications across multiple machines using the same Docker CLI you already know.

## Table of Contents

- [Why Docker Swarm](#why-docker-swarm)
- [Core Concepts](#core-concepts)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Deploying Services](#deploying-services)
- [Deploying a Stack with Compose](#deploying-a-stack-with-compose)
- [Scaling and Updating](#scaling-and-updating)
- [Networking](#networking)
- [Common Commands Cheat Sheet](#common-commands-cheat-sheet)
- [Swarm vs Kubernetes](#swarm-vs-kubernetes)
- [Best Practices](#best-practices)
- [Further Reading](#further-reading)

## Why Docker Swarm

- **Built into Docker** — no extra installation, no extra binaries. If you have Docker Engine, you have Swarm mode.
- **Simple to learn** — uses the same `docker` CLI and Compose file format you already use locally.
- **Production-ready basics** — service discovery, load balancing, rolling updates, secrets, and self-healing out of the box.
- **Lightweight** — a good fit for small-to-medium clusters where the complexity of Kubernetes isn't justified.

## Core Concepts

| Term | Description |
|---|---|
| **Node** | A single Docker Engine instance participating in the swarm. Can be a **manager** or a **worker**. |
| **Manager node** | Handles cluster management, scheduling, and maintains the desired state of the swarm. Managers can also run workloads unless drained. |
| **Worker node** | Executes tasks (containers) assigned to it by managers. |
| **Service** | A definition of the tasks to run on the swarm (e.g., "run 3 replicas of nginx:latest"). |
| **Task** | A single running container that is part of a service, scheduled onto a node. |
| **Stack** | A group of related services defined in a single Compose file, deployed together. |
| **Overlay network** | A virtual network that lets containers on different nodes communicate securely. |
| **Raft consensus** | The algorithm managers use to agree on cluster state, enabling fault tolerance. |

## Architecture

```
                ┌─────────────────────────────┐
                │        Swarm Cluster         │
                │                               │
   Clients ───▶ │  ┌───────────┐  ┌───────────┐ │
                │  │ Manager 1 │◀▶│ Manager 2 │ │   (Raft consensus)
                │  │ (leader)  │  │           │ │
                │  └─────┬─────┘  └─────┬─────┘ │
                │        │              │       │
                │  ┌─────▼─────┐  ┌─────▼─────┐ │
                │  │ Worker 1  │  │ Worker 2  │ │
                │  │ (tasks)   │  │ (tasks)   │ │
                │  └───────────┘  └───────────┘ │
                └─────────────────────────────┘
```

- Managers use the **Raft consensus algorithm** to stay in sync. An odd number of managers (1, 3, 5) is recommended to maintain quorum and tolerate failures.
- Workers only run containers — they don't participate in cluster decision-making unless promoted.
- The swarm exposes a single API endpoint; you can manage the entire cluster from any manager node.

## Getting Started

### 1. Initialize a swarm

On your first manager node:

```bash
docker swarm init --advertise-addr <MANAGER-IP>
```

This outputs a `docker swarm join` command with a token — save it.

### 2. Join worker nodes

On each worker machine:

```bash
docker swarm join --token <WORKER-TOKEN> <MANAGER-IP>:2377
```

### 3. Add additional managers (optional, recommended for HA)

Get the manager token from an existing manager:

```bash
docker swarm join-token manager
```

Then run the resulting `docker swarm join --token <MANAGER-TOKEN> ...` command on the new manager node.

### 4. Verify the cluster

```bash
docker node ls
```

## Deploying Services

Create a simple replicated service:

```bash
docker service create \
  --name web \
  --replicas 3 \
  --publish 80:80 \
  nginx:latest
```

Check status:

```bash
docker service ls
docker service ps web
```

## Deploying a Stack with Compose

Swarm can deploy multi-service applications directly from a Compose file (v3+).

**`docker-compose.yml`**

```yaml
version: "3.9"

services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
    deploy:
      replicas: 3
      restart_policy:
        condition: on-failure
      update_config:
        parallelism: 1
        delay: 10s
    networks:
      - frontend

  api:
    image: myorg/api:latest
    deploy:
      replicas: 2
    networks:
      - frontend
      - backend
    secrets:
      - db_password

  db:
    image: postgres:16
    deploy:
      placement:
        constraints:
          - node.role == manager
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    networks:
      - backend
    secrets:
      - db_password

networks:
  frontend:
  backend:

secrets:
  db_password:
    external: true
```

Deploy it:

```bash
docker stack deploy -c docker-compose.yml myapp
```

Manage it:

```bash
docker stack services myapp
docker stack ps myapp
docker stack rm myapp
```

## Scaling and Updating

**Scale a service:**

```bash
docker service scale web=6
```

**Rolling update to a new image version:**

```bash
docker service update --image myorg/web:2.0 web
```

Swarm performs the update according to `update_config` (parallelism, delay, failure action), replacing containers gradually with zero downtime.

**Rollback if something goes wrong:**

```bash
docker service update --rollback web
```

## Networking

- **Overlay networks** connect containers across different hosts as if they were on the same network.
- The built-in **routing mesh** lets any node in the swarm accept connections on a published port and route them to a healthy container running that service, even if it's on a different node.
- **Service discovery** is automatic via internal DNS — services can reach each other by name (e.g., `api` resolves to the `api` service's virtual IP).

## Common Commands Cheat Sheet

| Task | Command |
|---|---|
| Initialize swarm | `docker swarm init` |
| Join as worker | `docker swarm join --token <TOKEN> <IP>:2377` |
| List nodes | `docker node ls` |
| Promote a worker to manager | `docker node promote <NODE>` |
| Demote a manager | `docker node demote <NODE>` |
| Drain a node (no new tasks) | `docker node update --availability drain <NODE>` |
| Create a service | `docker service create ...` |
| List services | `docker service ls` |
| Inspect service tasks | `docker service ps <SERVICE>` |
| Remove a service | `docker service rm <SERVICE>` |
| Deploy a stack | `docker stack deploy -c <FILE> <STACK>` |
| Remove a stack | `docker stack rm <STACK>` |
| Leave the swarm | `docker swarm leave` |
| Create a secret | `docker secret create <NAME> <FILE>` |

## Swarm vs Kubernetes

| | Docker Swarm | Kubernetes |
|---|---|---|
| Setup complexity | Low — built into Docker | Higher — separate install, more moving parts |
| Learning curve | Gentle | Steeper |
| Scalability | Good for small/medium clusters | Excellent, industry standard at scale |
| Ecosystem & tooling | Smaller | Massive (Helm, Operators, service mesh, etc.) |
| Autoscaling | Basic/manual | Native, fine-grained (HPA, VPA) |
| Community/momentum | Declining | Dominant |

Swarm is a great choice when you want orchestration without the operational overhead of Kubernetes. For large-scale, complex, multi-team deployments, Kubernetes is generally the better long-term investment.

## Best Practices

- Run an **odd number of manager nodes** (3 or 5) for fault-tolerant quorum.
- Keep manager nodes dedicated to management where possible; drain them from workloads in larger clusters.
- Use **`docker secret`** for sensitive data instead of environment variables.
- Set resource **limits and reservations** (`deploy.resources`) to avoid noisy-neighbor problems.
- Use **placement constraints** to control where sensitive services (e.g., databases) run.
- Back up the swarm's **Raft logs** (`/var/lib/docker/swarm`) regularly.
- Monitor with tools like Prometheus + cAdvisor, or Portainer for a GUI.

## Further Reading

- [Docker Swarm official documentation](https://docs.docker.com/engine/swarm/)
- [Compose file deploy reference](https://docs.docker.com/compose/compose-file/deploy/)
- [Docker CLI reference](https://docs.docker.com/engine/reference/commandline/cli/)

---

*Contributions welcome — feel free to open a PR or issue if you spot something to improve.*

# Linux Containers and Kubernetes Labs

Hands-on lab pack you can run on a Linux machine to learn core container and Kubernetes concepts. Each lab follows the same flow: problem, challenges, solution (with steps), and what we learned.

## Prerequisites
- A Linux host with sudo access
- Docker Engine (or Docker Desktop on Linux)
- kubectl and a local cluster (minikube or kind) for Kubernetes notes
- Optional: podman, nerdctl, multipass (for VM comparison), jq

---

## Lab 1: Containers vs VMs

1) Problem statement  
- Distinguish how containers differ from virtual machines in isolation, boot time, and resource usage.

2) Challenges  
- Containers feel “like VMs” but are not; they share the host kernel, which is non-obvious.
- Measuring differences without heavy tooling can be tricky.

3) Solution (steps + explanation)
- Check your host kernel:
  ```bash
  uname -r
  ```
- Compare with a container’s kernel (should be the same since containers share the host kernel):
  ```bash
  docker run --rm alpine uname -r
  ```
- See that the userland (filesystem/OS) inside a container can differ:
  ```bash
  docker run --rm alpine cat /etc/os-release
  ```
- Optional VM check (shows different kernel, separate OS):
  ```bash
  # Install multipass per your distro, then:
  multipass launch -n vmlab
  multipass exec vmlab -- uname -r
  multipass exec vmlab -- cat /etc/os-release
  ```
- Startup time quick check:
  ```bash
  time docker run --rm alpine true
  time multipass exec vmlab -- true
  ```
- Cleanup:
  ```bash
  multipass delete vmlab && multipass purge
  ```

Explanation: Containers share the host kernel but package their own userspace and isolate processes/filesystem/network via namespaces and cgroups. VMs virtualize hardware and boot a full OS with its own kernel.

4) What we learned
- Containers ≠ VMs: they share the host kernel but provide process-level isolation.
- Containers start much faster and are lighter than VMs for most workloads.

---

## Lab 2: Understanding process isolation (namespaces, cgroups)

1) Problem statement  
- See how Linux namespaces and cgroups isolate processes, hostnames, and resources in containers.

2) Challenges  
- Namespaces/cgroups are invisible unless you inspect /proc and cgroup files.
- cgroup v1 vs v2 paths differ.

3) Solution (steps + explanation)
- Start a long-running container:
  ```bash
  docker run -d --name nsdemo alpine sleep 10000
  ```
- Show the container’s PID on the host:
  ```bash
  docker inspect -f '{{.State.Pid}}' nsdemo
  ```
- See different process views:
  ```bash
  docker exec nsdemo ps -ef
  ps -ef | grep sleep
  ```
- Show hostname isolation:
  ```bash
  hostname
  docker exec nsdemo hostname
  ```
- Show cgroup resource limits by running a constrained container:
  ```bash
  docker run --rm -d --name limited --cpus=0.5 --memory=128m alpine sleep 10000
  ```
  Inspect limits from inside (cgroup v2 commonly):
  ```bash
  docker exec limited sh -c 'cat /sys/fs/cgroup/memory.max 2>/dev/null || cat /sys/fs/cgroup/memory/memory.limit_in_bytes'
  docker exec limited sh -c 'cat /sys/fs/cgroup/cpu.max 2>/dev/null || (cat /sys/fs/cgroup/cpu/cpu.cfs_quota_us; cat /sys/fs/cgroup/cpu/cpu.cfs_period_us)'
  ```
- Cleanup:
  ```bash
  docker rm -f nsdemo limited
  ```

Explanation: Namespaces isolate PIDs, network, mount, UTS (hostname), IPC, and users. Cgroups apply resource limits/quotas.

4) What we learned
- Containers isolate processes via namespaces and enforce limits via cgroups.
- You can verify isolation using docker inspect, /proc, and /sys/fs/cgroup.

---

## Lab 3: Is Docker the only one?

1) Problem statement  
- Understand alternatives: containerd, CRI-O, runc, podman, nerdctl, and Kubernetes CRI.

2) Challenges  
- “Docker” is often used generically but it’s just one stack among several.
- Kubernetes doesn’t require Docker Engine.

3) Solution (steps + explanation)
- See what Docker uses under the hood:
  ```bash
  docker info | egrep 'containerd|runc|Runtimes'
  docker version
  runc --version || true
  ```
- Try Podman (rootless alternative; install via your distro):
  ```bash
  podman run --rm alpine echo "hello from podman"   # no daemon required
  podman info | grep -i rootless
  ```
- Try nerdctl (containerd CLI) if installed:
  ```bash
  nerdctl run --rm alpine echo "hello from nerdctl" || echo "nerdctl not installed"
  ```
- Kubernetes angle: it uses the Container Runtime Interface (CRI) to talk to containerd or CRI-O. On a minikube node:
  ```bash
  minikube ssh -- sudo crictl ps
  ```

Explanation: Docker Engine uses containerd and runc. Podman can run containers without a daemon. Kubernetes talks to CRI runtimes (containerd/CRI-O), not Docker Engine directly.

4) What we learned
- Multiple runtimes exist; Docker isn’t the only choice.
- Kubernetes runs fine with containerd or CRI-O.

---

## Lab 4: Docker client-server architecture

1) Problem statement  
- See how the docker CLI talks to the dockerd daemon via a socket/HTTP API.

2) Challenges  
- Confusing the CLI with the daemon leads to debugging headaches when dockerd isn’t running.
- Remote contexts add another layer.

3) Solution (steps + explanation)
- Confirm daemon and API:
  ```bash
  docker version    # shows separate Client and Server sections
  sudo systemctl status docker
  ls -l /var/run/docker.sock
  ```
- Call the Docker Engine API directly:
  ```bash
  curl --unix-socket /var/run/docker.sock http://localhost/version
  ```
- Check or switch contexts (optional):
  ```bash
  docker context ls
  docker context inspect default
  # Example to use a remote host (if set up with SSH):
  # docker context create myremote --docker "host=ssh://user@remote-host"
  # docker context use myremote
  ```

Explanation: docker (client) talks to dockerd (server) over a Unix socket (or TCP/SSH). The API is REST-ish.

4) What we learned
- The CLI and daemon are separate; the API is accessible for tooling and automation.
- Contexts let you target different engines.

---

## Lab 5: Running containers

1) Problem statement  
- Start, attach to, and manage container processes.

2) Challenges  
- Confusion around -d, -it, --rm, naming, logs, exec.

3) Solution (steps + explanation)
- Run interactively and auto-remove:
  ```bash
  docker run --rm -it alpine sh
  # inside: ls /; exit to quit
  ```
- Run detached and view logs:
  ```bash
  docker run -d --name web nginx:alpine
  docker logs -f web
  docker exec -it web sh
  ```
- Inspect and clean up:
  ```bash
  docker inspect web | less
  docker stop web && docker rm web
  ```
- Persistent service with restart policy:
  ```bash
  docker run -d --name web2 --restart unless-stopped nginx:alpine
  ```

4) What we learned
- -it for interactive shells, -d for background, --rm for ephemeral runs.
- Use logs/exec/inspect to manage and observe a container.

---

## Lab 6: Building Docker images

1) Problem statement  
- Build a minimal app image with caching and best practices.

2) Challenges  
- Layer caching, dependency management, image size, reproducibility.

3) Solution (steps + explanation)
- Create a tiny Go HTTP server with multi-stage build:
  ```bash
  mkdir -p ~/labs/hello-go && cd ~/labs/hello-go
  cat > main.go <<'EOF'
  package main
  import (
    "fmt"
    "log"
    "net/http"
  )
  func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
      fmt.Fprintln(w, "Hello, containers!")
    })
    log.Println("listening on :8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
  }
  EOF
  cat > go.mod <<'EOF'
  module example.com/hello
  go 1.22
  EOF
  ```
- Dockerfile (multi-stage):
  ```Dockerfile
  FROM golang:1.22-alpine AS build
  WORKDIR /src
  COPY go.mod ./
  RUN go mod download
  COPY . .
  RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o app

  FROM alpine:3.20
  RUN adduser -D appuser
  USER appuser
  COPY --from=build /src/app /app
  EXPOSE 8080
  ENTRYPOINT ["/app"]
  ```
- .dockerignore to speed caching:
  ```gitignore
  .git
  **/*.log
  ```
- Build and run:
  ```bash
  docker build -t hello-go:1.0 .
  docker run -d --name hello -p 8080:8080 hello-go:1.0
  curl -s localhost:8080
  ```

4) What we learned
- Multi-stage builds keep final images small.
- .dockerignore and layer ordering improve build caching.

---

## Lab 7: Mounting volumes

1) Problem statement  
- Persist data and share files between host and containers.

2) Challenges  
- Choosing named volumes vs bind mounts.
- Permissions and SELinux context issues.

3) Solution (steps + explanation)
- Named volume (persists independent of containers):
  ```bash
  docker volume create vol1
  docker run --rm -it -v vol1:/data alpine sh -lc 'echo hello > /data/greet.txt && ls -l /data'
  docker run --rm -it -v vol1:/data alpine cat /data/greet.txt   # persists
  ```
- Bind mount (use host directory directly):
  ```bash
  mkdir -p ~/site && echo "Hello from host" > ~/site/index.html
  docker run -d --name web -p 8081:80 -v ~/site:/usr/share/nginx/html:ro nginx:alpine
  curl -s localhost:8081
  ```
- Note (RHEL/Fedora SELinux): add :z or :Z to bind mounts, e.g. `-v ~/site:/usr/share/nginx/html:ro,Z`

4) What we learned
- Named volumes are portable and managed by Docker; bind mounts expose host paths.
- Mount options and permissions matter for correctness and security.

---

## Lab 8: Exposing ports

1) Problem statement  
- Make containerized services reachable from the host/network.

2) Challenges  
- Mapping the right host:container ports, conflicts, and Linux-only features like host networking.

3) Solution (steps + explanation)
- Map an HTTP server:
  ```bash
  docker run -d --name api -p 8080:80 nginx:alpine
  curl -I localhost:8080
  docker port api
  ```
- Expose multiple ports:
  ```bash
  docker run -d --name webx -p 8082:80 -p 8443:443 nginx:alpine
  docker port webx
  ```
- Host network (Linux only; bypasses port mapping):
  ```bash
  docker run -d --network host --name hostweb nginx:alpine   # now listens directly on host ports 80/443
  ```
- Kubernetes analog (port-forward):
  ```bash
  # after deploying something that listens on 80:
  kubectl port-forward deployment/<name> 8080:80
  ```

4) What we learned
- `-p` publishes container ports to the host.
- Host network mode trades isolation for performance/simplicity (Linux only).

---

## Lab 9: Managing containers lifecycle

1) Problem statement  
- Control start/stop/pause/restart, auto-restart policies, and cleanup.

2) Challenges  
- Orphaned containers/images, resource drift, and persistence across host reboots.

3) Solution (steps + explanation)
- Create and inspect:
  ```bash
  docker run -d --name life nginx:alpine
  docker ps -a
  ```
- Stop/start/restart/pause:
  ```bash
  docker stop life
  docker start life
  docker restart life
  docker pause life && docker unpause life
  ```
- Apply restart policy for resilience:
  ```bash
  docker rm -f life
  docker run -d --name life --restart unless-stopped nginx:alpine
  ```
- Update resources:
  ```bash
  docker update --cpus 1.5 --memory 512m life
  ```
- Observe events and cleanup:
  ```bash
  docker events --since 10m
  docker container prune         # removes stopped containers (confirm prompt)
  # docker system prune -a       # aggressive: removes unused images, networks, caches
  ```

4) What we learned
- Lifecycle commands control running state and resources.
- Restart policies help services survive daemon/host restarts.

---

## Lab 10: Injecting environment variables

1) Problem statement  
- Configure containers via environment variables and files.

2) Challenges  
- Managing many variables, avoiding secrets in images or CLI history.

3) Solution (steps + explanation)
- Simple env injection:
  ```bash
  docker run --rm -e APP_ENV=dev -e DEBUG=1 alpine sh -lc 'printenv | sort | egrep "APP_ENV|DEBUG"'
  ```
- Use an env-file:
  ```bash
  cat > .env <<'EOF'
  APP_ENV=staging
  PORT=9000
  EOF
  docker run -d --name webenv --env-file .env -p 9000:80 nginx:alpine
  docker exec webenv printenv APP_ENV
  curl -I localhost:9000
  ```
- Kubernetes analog:
  ```bash
  kubectl run envdemo --image=alpine --restart=Never --env APP_ENV=prod -- sleep 1d
  kubectl exec envdemo -- printenv APP_ENV
  ```

Notes:
- Avoid putting secrets in env vars when possible. Prefer Docker Swarm/Kubernetes secrets or external secret stores.

4) What we learned
- `-e` and `--env-file` are primary ways to pass configuration.
- In Kubernetes, use env, ConfigMaps, and Secrets for configuration.

---

## Lab 11: Debugging running containers

1) Problem statement  
- Diagnose containers that crash, hang, or misbehave: check logs, config, filesystem, and network.

2) Challenges  
- Minimal images lack debugging tools.
- You may need to inspect namespaces without a shell in the target image.

3) Solution (steps + explanation)
- Find the container and status:
  ```bash
  docker ps -a
  docker inspect -f 'Name={{.Name}} State={{.State.Status}} ExitCode={{.State.ExitCode}}' <ctr>
  ```
- Logs first:
  ```bash
  docker logs --tail 200 -f <ctr>
  ```
- Inspect configuration and last state:
  ```bash
  docker inspect <ctr> | less
  ```
- Exec a shell if available:
  ```bash
  docker exec -it <ctr> sh || docker exec -it <ctr> bash
  ```
- If no shell, run a debug helper that shares namespaces:
  ```bash
  # Share network and PID namespaces for deep inspection
  docker run --rm -it --network container:<ctr> --pid container:<ctr> --cap-add SYS_PTRACE alpine sh
  # inside: ps, netstat/ss, cat /proc, etc. (apk add strace tcpdump if needed)
  ```
- Alternatively, re-run image with a shell as entrypoint to analyze startup:
  ```bash
  docker run --rm -it --entrypoint sh <image>
  ```
- Common checks inside:
  - Files/permissions: `ls -l`, `id`, `whoami`
  - DNS/connectivity: `cat /etc/resolv.conf`; `wget -qO- http://example.com` || true
  - Resource limits: `cat /sys/fs/cgroup/memory.max 2>/dev/null || cat /sys/fs/cgroup/memory/memory.limit_in_bytes`
- Kubernetes analog:
  ```bash
  kubectl logs <pod> -c <container>
  kubectl describe pod <pod>
  kubectl exec -it <pod> -c <container> -- sh
  # Ephemeral debug container (requires K8s >=1.23 and enabled):
  kubectl debug -it pod/<pod> --image=busybox --target=<container>
  ```

4) What we learned
- Start with logs and inspect, then exec or attach a debug helper container.
- Sharing namespaces is powerful when the target image lacks tools.
- In Kubernetes, describe/logs/exec/debug provide similar capabilities.
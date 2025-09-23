# Kubernetes Fundamentals Labs

Hands-on lab pack to learn Kubernetes concepts end-to-end. Each lab follows the same flow: problem, challenges, solution (with steps), and what we learned.

Prerequisites
- A Linux host with sudo access
- kubectl installed
- minikube installed (Docker driver recommended)
- Docker (or another container runtime) available to minikube
- Optional: jq, hey or ab (for load), curl
- Tip: If you already have a K8s cluster and kubectl configured, you can skip Lab 1

Namespace used in labs
- We’ll use a dedicated namespace to keep things tidy:
  ```bash
  kubectl create namespace labs || true
  ```

---

## Lab 1: Creating a local cluster with minikube

1) Problem statement  
- Spin up a local, multi-node Kubernetes cluster to run all subsequent labs.

2) Challenges  
- Choosing a driver (Docker vs VM).
- Enabling common addons (Ingress, metrics-server).
- Getting a multi-node cluster for scheduling demos.

3) Solution (steps + explanation)
- Start a 2-node minikube cluster (Docker driver recommended):
  ```bash
  minikube start --driver=docker --nodes=2 --cpus=4 --memory=6g
  ```
  Explanation: 2 nodes help visualize scheduling and resiliency.

- Enable key addons:
  ```bash
  minikube addons enable ingress
  minikube addons enable metrics-server
  ```
  Explanation: Ingress lets you use Ingress resources; metrics-server powers HPA.

- Verify the cluster:
  ```bash
  kubectl cluster-info
  kubectl get nodes -o wide
  kubectl get pods -A
  ```

- If you started with 1 node, add another:
  ```bash
  minikube node add
  ```

- Get the minikube IP (useful for Ingress tests):
  ```bash
  minikube ip
  ```

4) What we learned
- How to bring up a local, multi-node Kubernetes cluster.
- How to enable common addons used in real-world demos.

---

## Lab 2: Managing containers at scale

1) Problem statement  
- Use Kubernetes abstractions (Deployments/Services) to run, update, and scale containers.

2) Challenges  
- Understanding Deployments vs ReplicaSets vs Pods.
- Rolling updates vs rollbacks.
- Verifying traffic is load-balanced.

3) Solution (steps + explanation)
- Create a Deployment with 3 replicas:
  ```bash
  kubectl -n labs create deployment web --image=nginx:1.25-alpine --replicas=3
  kubectl -n labs rollout status deploy/web
  kubectl -n labs get pods -o wide -l app=web
  ```
  Explanation: A Deployment manages a ReplicaSet which manages Pods.

- Expose it internally (ClusterIP Service):
  ```bash
  kubectl -n labs expose deployment web --port=80 --name=web
  kubectl -n labs get svc web
  kubectl -n labs get endpoints web
  ```

- Port-forward to test from your host:
  ```bash
  kubectl -n labs port-forward deploy/web 8080:80
  curl -I localhost:8080
  ```

- Perform a rolling update:
  ```bash
  kubectl -n labs set image deploy/web nginx=nginx:1.27-alpine --record
  kubectl -n labs rollout status deploy/web
  kubectl -n labs rollout history deploy/web
  # Roll back if needed:
  # kubectl -n labs rollout undo deploy/web
  ```

- Scale horizontally:
  ```bash
  kubectl -n labs scale deploy/web --replicas=6
  kubectl -n labs get rs -l app=web
  kubectl -n labs get pods -o wide -l app=web
  ```

- Cleanup (optional):
  ```bash
  kubectl -n labs delete deploy/web svc/web
  ```

4) What we learned
- Deployments enable declarative updates and scaling.
- Services provide stable, load-balanced access to Pods.

---

## Lab 3: The battle of container orchestrators

1) Problem statement  
- Understand why Kubernetes won mindshare vs alternatives (Docker Swarm, Nomad, Mesos) by contrasting experience.

2) Challenges  
- Tooling and mental models differ.
- Not all orchestrators are installed by default.

3) Solution (steps + explanation)
- Quick contrast: Docker Swarm (optional if Docker installed)
  ```bash
  docker swarm init
  docker service create --name swarmweb --replicas 3 -p 8088:80 nginx:alpine
  docker service ls
  docker service ps swarmweb
  curl -I localhost:8088
  docker service scale swarmweb=5
  docker service rm swarmweb
  docker swarm leave --force
  ```
  Explanation: Swarm uses “services” and a manager/worker model with CLI-driven operations. Kubernetes leans heavily into declarative YAML and a rich API.

- Discussion points:
  - Kubernetes: rich API, extensibility (CRDs), ecosystem, portability.
  - Swarm: simpler, integrated with Docker, fewer primitives.
  - Nomad: general scheduler, simpler ops, integrates with Consul/Vault.

4) What we learned
- Kubernetes provides the most feature-rich, extensible model for container orchestration.
- Alternative orchestrators still exist and can be a good fit for simpler use cases.

---

## Lab 4: Visualising the data centre as a single VM

1) Problem statement  
- See how Kubernetes abstracts a cluster into one logical machine: storage, network, and compute.

2) Challenges  
- Mapping per-node realities to cluster-wide abstractions.
- Understanding DaemonSets and cluster DNS.

3) Solution (steps + explanation)
- Inspect cluster capacity:
  ```bash
  kubectl get nodes -o wide
  kubectl describe node $(kubectl get nodes -o name | head -n1)
  ```
  Optional if metrics-server is enabled:
  ```bash
  kubectl top nodes
  ```

- Create a DaemonSet to run one Pod per node:
  ```bash
  cat <<'EOF' | kubectl -n labs apply -f -
  apiVersion: apps/v1
  kind: DaemonSet
  metadata:
    name: ds-demo
  spec:
    selector:
      matchLabels:
        app: ds-demo
    template:
      metadata:
        labels:
          app: ds-demo
      spec:
        containers:
        - name: sleeper
          image: busybox:1.36
          args: ["sh", "-c", "sleep 1d"]
  EOF
  kubectl -n labs get pods -l app=ds-demo -o wide
  ```
  Explanation: DaemonSets ensure one Pod per node (like deploying an agent).

- Deploy an in-cluster echo service and reach it via cluster DNS:
  ```bash
  kubectl -n labs create deployment echo --image=registry.k8s.io/echoserver:1.10 --port=8080
  kubectl -n labs expose deployment echo --port=80 --target-port=8080 --name=echo
  kubectl -n labs run tmp -it --rm --image=busybox:1.36 --restart=Never -- /bin/sh -c "wget -qO- http://echo.labs.svc.cluster.local"
  ```

4) What we learned
- Kubernetes makes many nodes feel like a single logical computer.
- DaemonSets, Services, and DNS resolve the complexity behind the scenes.

---

## Lab 5: The best Tetris player (the scheduler)

1) Problem statement  
- Observe how the scheduler fits Pods onto nodes, and why some Pods might remain Pending.

2) Challenges  
- Scheduler decisions are constraint-driven (resources, taints, affinity).
- Understanding “FailedScheduling” warnings.

3) Solution (steps + explanation)
- Create a deliberately unschedulable Pod (excessive CPU):
  ```bash
  cat <<'EOF' | kubectl -n labs apply -f -
  apiVersion: v1
  kind: Pod
  metadata:
    name: too-big
  spec:
    containers:
    - name: bb
      image: busybox:1.36
      command: ["sh","-c","sleep 3600"]
      resources:
        requests:
          cpu: "100"     # absurdly high to force Pending
          memory: "64Mi"
  EOF
  kubectl -n labs describe pod too-big | sed -n '/Events/,$p'
  ```
  Explanation: The Pod stays Pending with FailedScheduling due to insufficient CPU.

- Clean up and create a right-sized Deployment:
  ```bash
  kubectl -n labs delete pod too-big
  cat <<'EOF' | kubectl -n labs apply -f -
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: fit-web
  spec:
    replicas: 4
    selector:
      matchLabels: {app: fit-web}
    template:
      metadata:
        labels: {app: fit-web}
      spec:
        containers:
        - name: nginx
          image: nginx:1.27-alpine
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
  EOF
  kubectl -n labs get pods -l app=fit-web -o wide
  ```

- Demonstrate taints/tolerations and node affinity:
  ```bash
  # Taint one node (adjust node name if different)
  NODE=$(kubectl get nodes -o name | tail -n1 | cut -d/ -f2)
  kubectl taint nodes "$NODE" dedicated=lab:NoSchedule
  # Pod tolerating the taint and preferring that node
  cat <<EOF | kubectl -n labs apply -f -
  apiVersion: v1
  kind: Pod
  metadata:
    name: taint-tolerant
  spec:
    tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "lab"
      effect: "NoSchedule"
    affinity:
      nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          nodeSelectorTerms:
          - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values: ["$NODE"]
    containers:
    - name: bb
      image: busybox:1.36
      command: ["sh","-c","sleep 3600"]
  EOF
  kubectl -n labs get pod taint-tolerant -o wide
  # Remove taint after demo:
  kubectl taint nodes "$NODE" dedicated=lab:NoSchedule-
  ```

4) What we learned
- Scheduler decisions depend on requests/limits, taints/tolerations, and affinity.
- You can force and observe (un)schedulable states to learn why placements happen.

---

## Lab 6: Exploring an API over your infrastructure

1) Problem statement  
- Interact with the Kubernetes API directly to discover resources and schemas.

2) Challenges  
- Authentication and TLS with the apiserver.
- Finding the right API paths and versions.

3) Solution (steps + explanation)
- Use kubectl discovery:
  ```bash
  kubectl api-resources | head
  kubectl api-versions
  kubectl explain deploy.spec.template.spec.containers
  ```

- Start a local proxy to avoid TLS and auth hassles:
  ```bash
  kubectl proxy --port=8001 &
  sleep 2
  curl -s http://127.0.0.1:8001/api
  curl -s http://127.0.0.1:8001/apis/apps/v1 | jq '.resources[] | select(.name=="deployments")'
  ```

- Raw GET with label selectors:
  ```bash
  # List Pods in labs with label app=fit-web
  curl -s "http://127.0.0.1:8001/api/v1/namespaces/labs/pods?labelSelector=app%3Dfit-web" | jq '.items[].metadata.name'
  ```

- Explore OpenAPI for schema:
  ```bash
  curl -s http://127.0.0.1:8001/openapi/v3 | jq '.paths | keys | length'
  ```

- Kill the proxy when done:
  ```bash
  kill %1
  ```

4) What we learned
- The Kubernetes API is RESTful and discoverable.
- kubectl proxy simplifies local exploration of the API surface.

---

## Lab 7: What are Pods, Services, and Ingresses?

1) Problem statement  
- Understand the basic building blocks of networking in Kubernetes.

2) Challenges  
- Differentiating Pod IPs (ephemeral) from Service IPs (stable).
- Understanding how Ingress routes external traffic.

3) Solution (steps + explanation)
- Pod (single container) and Service:
  ```bash
  kubectl -n labs run echo-pod --image=registry.k8s.io/echoserver:1.10 --port=8080 --restart=Never
  kubectl -n labs expose pod echo-pod --port=80 --target-port=8080 --name=echo-svc
  kubectl -n labs get pod echo-pod -o wide
  kubectl -n labs get svc echo-svc
  ```
  Explanation: The Pod IP is ephemeral; the Service IP remains stable.

- Test Service from within the cluster:
  ```bash
  kubectl -n labs run curl --rm -it --image=busybox:1.36 --restart=Never -- /bin/sh -c "wget -qO- http://echo-svc"
  ```

- Ingress (requires minikube ingress addon):
  ```bash
  MINIKUBE_IP=$(minikube ip)
  echo "$MINIKUBE_IP echo.local" | sudo tee -a /etc/hosts

  cat <<'EOF' | kubectl -n labs apply -f -
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  metadata:
    name: echo-ing
    annotations:
      nginx.ingress.kubernetes.io/rewrite-target: /
  spec:
    rules:
    - host: echo.local
      http:
        paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: echo-svc
              port:
                number: 80
  EOF

  curl -H "Host: echo.local" http://$MINIKUBE_IP/
  ```

4) What we learned
- Pods run containers; Services give stable virtual IPs; Ingress exposes HTTP(S) from the outside.
- Kubernetes networking abstracts away Pod churn.

---

## Lab 8: What is a Pod? (multi-container, shared networking/volumes)

1) Problem statement  
- See how containers in the same Pod share network namespace and volumes.

2) Challenges  
- Visualizing how sidecars share localhost and storage with the main container.

3) Solution (steps + explanation)
- Create a multi-container Pod with a shared EmptyDir volume:
  ```bash
  cat <<'EOF' | kubectl -n labs apply -f -
  apiVersion: v1
  kind: Pod
  metadata:
    name: multipod
  spec:
    volumes:
    - name: webdata
      emptyDir: {}
    containers:
    - name: content-writer
      image: busybox:1.36
      command: ["sh","-c","while true; do date > /shared/index.html; echo 'Hello from sidecar' >> /shared/index.html; sleep 5; done"]
      volumeMounts:
      - name: webdata
        mountPath: /shared
    - name: nginx
      image: nginx:1.27-alpine
      volumeMounts:
      - name: webdata
        mountPath: /usr/share/nginx/html
      ports:
      - containerPort: 80
  EOF

  kubectl -n labs wait --for=condition=Ready pod/multipod --timeout=120s
  kubectl -n labs port-forward pod/multipod 8085:80 &
  sleep 2
  curl -s localhost:8085
  kill %1
  ```
  Explanation: Both containers share the EmptyDir volume and network (localhost).

4) What we learned
- Containers in a Pod share IP and localhost.
- EmptyDir enables simple intra-Pod file sharing for sidecar patterns.

---

## Lab 9: Creating a Deployment (declarative YAML)

1) Problem statement  
- Author and apply a Deployment manifest with update strategy and probes.

2) Challenges  
- Understanding rolling updates and health checks.
- Getting the schema right.

3) Solution (steps + explanation)
- Apply a Deployment with liveness/readiness probes:
  ```bash
  cat <<'EOF' | kubectl -n labs apply -f -
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: app-deploy
  spec:
    replicas: 3
    strategy:
      rollingUpdate:
        maxSurge: 1
        maxUnavailable: 1
    selector:
      matchLabels: {app: app-deploy}
    template:
      metadata:
        labels: {app: app-deploy}
      spec:
        containers:
        - name: app
          image: registry.k8s.io/echoserver:1.10
          ports:
          - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 2
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 10
  EOF

  kubectl -n labs rollout status deploy/app-deploy
  kubectl -n labs get pods -l app=app-deploy -o wide
  kubectl -n labs describe deploy/app-deploy | sed -n '/Strategy/,$p'
  ```

4) What we learned
- Declarative manifests capture desired state, update strategies, and health checks.
- Probes gate traffic (readiness) and restart unhealthy containers (liveness).

---

## Lab 10: Exposing Deployments

1) Problem statement  
- Make a Deployment reachable in and outside the cluster via Service and Ingress.

2) Challenges  
- Choosing Service types (ClusterIP, NodePort, LoadBalancer).
- Configuring Ingress and DNS/hosts entries.

3) Solution (steps + explanation)
- Expose with NodePort and test:
  ```bash
  kubectl -n labs expose deployment app-deploy --port=80 --target-port=8080 --type=NodePort --name=app-svc
  kubectl -n labs get svc app-svc -o wide
  minikube service -n labs app-svc --url
  # Use the printed URL to curl:
  curl -I $(minikube service -n labs app-svc --url)
  ```

- Ingress for cleaner hostname:
  ```bash
  MINIKUBE_IP=$(minikube ip)
  echo "$MINIKUBE_IP app.local" | sudo tee -a /etc/hosts

  cat <<'EOF' | kubectl -n labs apply -f -
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  metadata:
    name: app-ing
  spec:
    rules:
    - host: app.local
      http:
        paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: app-svc
              port:
                number: 80
  EOF

  curl -H "Host: app.local" http://$MINIKUBE_IP/
  ```

4) What we learned
- Services and Ingresses are complementary exposure mechanisms.
- NodePort and Ingress cover common local and on-prem setups.

---

## Lab 11: Scaling applications (manual and autoscaling)

1) Problem statement  
- Scale replicas manually and via the Horizontal Pod Autoscaler (HPA).

2) Challenges  
- HPA requires CPU metrics (metrics-server).
- Generating load correctly for scaling.

3) Solution (steps + explanation)
- Manual scaling:
  ```bash
  kubectl -n labs scale deploy/app-deploy --replicas=6
  kubectl -n labs get deploy app-deploy
  ```

- Create an HPA target (hpa-example) and a Service:
  ```bash
  kubectl -n labs create deployment hpa-demo --image=registry.k8s.io/hpa-example --port=80
  kubectl -n labs expose deploy hpa-demo --port=80
  kubectl -n labs get svc hpa-demo
  ```

- Create HPA (target 50% CPU, 1–10 replicas):
  ```bash
  kubectl -n labs autoscale deployment hpa-demo --cpu-percent=50 --min=1 --max=10
  kubectl -n labs get hpa hpa-demo
  ```

- Generate load from a Pod inside the cluster:
  ```bash
  kubectl -n labs run load --rm -it --image=busybox:1.36 --restart=Never -- /bin/sh -c \
    'while true; do wget -q -O- http://hpa-demo.labs.svc.cluster.local > /dev/null; done'
  ```
  In another terminal, watch scaling:
  ```bash
  kubectl -n labs get hpa hpa-demo -w
  kubectl -n labs get deploy hpa-demo -w
  ```

- Stop load (Ctrl+C in the load pod) and observe scale-down over time.

- Cleanup (optional):
  ```bash
  kubectl -n labs delete hpa hpa-demo
  kubectl -n labs delete deploy hpa-demo
  kubectl -n labs delete svc hpa-demo
  ```

4) What we learned
- Manual scaling is immediate; HPA reacts to observed metrics over time.
- metrics-server is essential for CPU-based autoscaling.

---

## Lab 12: Testing resiliency

1) Problem statement  
- Validate self-healing and graceful maintenance behaviors: pod recreation, node cordon/drain, and liveness probes.

2) Challenges  
- Simulating realistic failures safely.
- Understanding when controllers (ReplicaSets/Deployments) recreate Pods.

3) Solution (steps + explanation)
- Self-healing: delete a Pod and watch it return:
  ```bash
  kubectl -n labs get pods -l app=app-deploy
  POD=$(kubectl -n labs get pods -l app=app-deploy -o jsonpath='{.items[0].metadata.name}')
  kubectl -n labs delete pod "$POD"
  kubectl -n labs get pods -l app=app-deploy -w
  ```
  Explanation: The ReplicaSet recreates the Pod automatically.

- Safe maintenance: cordon and drain a node:
  ```bash
  NODE=$(kubectl get nodes -o name | tail -n1 | cut -d/ -f2)
  kubectl cordon "$NODE"
  kubectl drain "$NODE" --ignore-daemonsets --delete-emptydir-data
  kubectl get pods -n labs -o wide
  # Uncordon when done:
  kubectl uncordon "$NODE"
  ```
  Explanation: Cordon prevents new Pods; drain evicts Pods so workloads move elsewhere.

- Liveness probe restart demo:
  ```bash
  cat <<'EOF' | kubectl -n labs apply -f -
  apiVersion: v1
  kind: Pod
  metadata:
    name: liveness-exec
  spec:
    containers:
    - name: liveness
      image: busybox:1.36
      args: ["/bin/sh","-c","touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600"]
      livenessProbe:
        exec:
          command: ["sh","-c","test -e /tmp/healthy"]
        initialDelaySeconds: 5
        periodSeconds: 5
  EOF

  kubectl -n labs describe pod liveness-exec | sed -n '/Events/,$p'
  # Wait ~40–60s, then:
  kubectl -n labs get pod liveness-exec -o jsonpath='{.status.containerStatuses[0].restartCount}{"\n"}'
  ```

- Cleanup (optional):
  ```bash
  kubectl -n labs delete pod liveness-exec
  ```

4) What we learned
- Controllers recreate Pods to maintain desired state.
- Cordon/drain lets you do node maintenance safely.
- Liveness probes trigger automatic restarts of unhealthy containers.

---

Notes
- If a command waits or watches (-w), open a new terminal for follow-up steps.
- If Ingress doesn’t respond, wait for the ingress controller Pods to be Ready (kubectl get pods -A -l app.kubernetes.io/name=ingress-nginx).
- If HPA doesn’t scale, verify metrics-server is Running (kubectl get pods -A | grep metrics-server) and containers are using CPU.
# Kubernetes Deployment Labs — MD Workbook

> A hands-on set of labs covering deployment strategies, uptime monitoring, liveness/readiness probes, zero-downtime deployments, labels & selectors, canary & blue-green releases, and rollback preparedness.
> Each lab follows the requested template: **Define the problem statement → Explain the challenges → Provide a solution with detailed explanation (and concrete steps / YAML / validations).**

---

## Prerequisites (before you start)

* A Kubernetes cluster you can apply manifests to (minikube / kind / k3s / cloud cluster).
* `kubectl` configured to the target cluster.
* (Optional) `helm` if you want to install Prometheus/Grafana quickly.
* Basic familiarity with `kubectl`, YAML, and container images.
* Example app used in these labs: a simple HTTP echo server image (we’ll use a small, generic echo image that responds on `/` and `/healthz`, e.g. `hashicorp/http-echo` or any small HTTP server that returns 200 for `/healthz`). Replace image names with ones available in your environment if needed.

---

# Lab 1 — Deployment strategies

### Define the problem statement

You must choose how to update running applications in Kubernetes so that updates are reliable, safe, and follow your availability and compatibility constraints (e.g., minimal downtime vs. full restart).

### Explain the challenges in the problem

* Different apps require different strategies: stateless apps tolerate rolling updates; stateful apps or migrations may need recreate-like strategies.
* Schema or protocol changes may break clients if old/new versions run simultaneously.
* Configuring the wrong strategy can cause downtime, inconsistent data, or failed rollouts.
* Need to balance speed of rollout vs. safety and rollback capability.

### Provide a solution with detailed explanation

**High-level strategies**

* **RollingUpdate (default)** — gradually replaces Pods. Good for stateless apps with readiness probes.
* **Recreate** — terminates all existing pods before creating new ones. Simpler but causes downtime; use for breaking changes.
* **Blue-Green / Canary** — user-controlled traffic shifting. Good for validation before full cutover.

**Example: RollingUpdate Deployment YAML**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
        version: v1
    spec:
      containers:
      - name: http-echo
        image: hashicorp/http-echo:latest
        args: ["-text=hello-v1"]
        ports:
        - containerPort: 5678
        readinessProbe:
          httpGet:
            path: /healthz
            port: 5678
          initialDelaySeconds: 5
          periodSeconds: 5
```

**Hands-on steps**

1. `kubectl apply -f rolling-deploy.yaml`
2. `kubectl rollout status deployment/myapp`
3. Update `args` to `hello-v2` and `kubectl apply -f rolling-deploy.yaml` to trigger a rolling update.
4. Observe pods: `kubectl get pods -l app=myapp -w`

**Validation**

* No more than `replicas + maxSurge` pods exist at once.
* Requests succeed during rollout (use `kubectl port-forward` and `curl`).

**Notes**

* For stateful DB migrations, use a migration plan (expand → migrate → contract pattern). Consider Recreate for incompatible migrations.

**Cleanup**
`kubectl delete deployment/myapp`

---

# Lab 2 — Monitoring for uptime

### Define the problem statement

Detect and alert when a service is down (unavailable) so incidents can be resolved quickly.

### Explain the challenges in the problem

* "Uptime" can be defined at different levels: Pod alive, service responding, or business transaction success.
* False positives from transient network blips.
* Need good alerting thresholds (avoid noisy alerts).
* Need an automated way to probe HTTP endpoints and integrate with alerting channels.

### Provide a solution with detailed explanation

**Option A — Basic: HTTP blackbox check (lightweight)**
Create a simple `CronJob` or small Pod that periodically `curl` your service and logs failures (or pushes to a webhook).

Example `CronJob`:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: uptime-check
spec:
  schedule: "*/1 * * * *" # every minute (adjust as needed)
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: checker
            image: curlimages/curl:latest
            args:
            - /bin/sh
            - -c
            - |
              if ! curl -sSf http://my-service.namespace.svc.cluster.local/healthz; then
                echo "Uptime check FAILED at $(date)" >&2
              fi
          restartPolicy: OnFailure
```

**Validation**: Inspect `kubectl logs` for failures.

**Option B — Recommended production-grade: Prometheus + Blackbox Exporter + Alertmanager**

1. Install Prometheus (Helm `prometheus-community/prometheus`) or kube-prometheus stack.
2. Deploy **blackbox\_exporter** to probe external/internal HTTP endpoints.
3. Configure Prometheus `scrape_configs` to scrape blackbox exporter with target `http://my-service:5678/healthz`.
4. Add an alert rule:

```yaml
groups:
- name: uptime.rules
  rules:
  - alert: ServiceDown
    expr: up{job="my-service"} == 0
    for: 2m
    labels:
      severity: page
    annotations:
      summary: "Service my-service is down"
      description: "No healthy targets for my-service for >2m"
```

5. Configure Alertmanager to send emails/Slack/PagerDuty.

**Validation**

* Simulate downtime by scaling deployment to 0 or changing service port; confirm alert firing in Alertmanager or in Prometheus UI.

**Cleanup**

* Remove CronJob or Helm release.

---

# Lab 3 — Liveness probe

### Define the problem statement

Detect when a container is unhealthy (e.g., deadlocked, process crashed, or not responding) and restart it automatically.

### Explain the challenges in the problem

* Incorrect liveness probes can cause unnecessary restarts (false positives).
* Liveness checks too aggressive: kill a container still recovering or performing a long GC.
* Liveness checks too lax: fail to detect stuck processes.

### Provide a solution with detailed explanation

**Probe types**

* `httpGet`, `tcpSocket`, `exec`.

**Best practices**

* Use `initialDelaySeconds` to allow startup time.
* `periodSeconds` and `timeoutSeconds` tuned to app behavior.
* Prefer `httpGet` to probe a lightweight `/healthz` that verifies process & critical subsystems.

**Example Deployment snippet**

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 5678
  initialDelaySeconds: 15
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

**Hands-on exercise**

1. Deploy an app with the liveness probe above.
2. Exec into pod and simulate a stuck process (for an HTTP echo image you could stop the server process) or add a file check in the `/healthz` handler to return 500.
3. Observe `kubectl describe pod/<pod>` and events showing kubelet restarting the container.
4. Use `kubectl get pods -w` to see restarts count increase.

**Validation**

* After causing the probe to fail, pod should be restarted automatically.
* Application should return to healthy state once issue fixed.

**Cleanup**
`kubectl delete deploy myapp`

---

# Lab 4 — Readiness probe

### Define the problem statement

Prevent a Pod from receiving traffic until it is fully ready (e.g., initialized, warmed caches, DB connections established).

### Explain the challenges in the problem

* Without readiness probes, partially-initialized pods may serve errors.
* Using readiness incorrectly can make rolling updates hang (if readiness never becomes true).
* Need correct readiness logic that tests what matters for serving requests.

### Provide a solution with detailed explanation

**Example readiness probe**

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 5678
  initialDelaySeconds: 5
  periodSeconds: 5
  failureThreshold: 3
  timeoutSeconds: 1
```

**How it works**

* Kubernetes will remove the Pod from its Service endpoints if readiness fails.
* Readiness should check application dependencies: DB connection, caches warmed, config loaded — **not** ephemeral CPU or slow tasks.

**Hands-on exercise**

1. Update the app so `/ready` returns 500 until a file `/tmp/ready` exists.
2. Deploy and demonstrate that the Pod does not appear in `endpoints` until `/tmp/ready` is created.

   * `kubectl get endpoints my-service -o yaml`
3. Create `/tmp/ready` inside the Pod and observe the endpoints update.

**Validation**

* `curl` hitting service returns errors until readiness passes, then returns 200.
* During rolling updates with `maxUnavailable:0`, readiness ensures new pods are marked ready before old removed.

**Cleanup**
Delete the deployment/service.

---

# Lab 5 — Executing zero downtime deployments

### Define the problem statement

Perform upgrades without dropping client requests or causing user-visible errors.

### Explain the challenges in the problem

* Existing connections and in-flight requests must be drained safely.
* Readiness/liveness combined with proper rolling strategy is essential.
* Pod termination must be graceful to allow in-flight requests to finish.
* Stateful components or DB schema changes complicate zero downtime guarantees.

### Provide a solution with detailed explanation

**Key building blocks**

* `readinessProbe` to keep Pod out of Service until ready.
* RollingUpdate with `maxUnavailable: 0` to ensure old pods remain serving while new ones start.
* `lifecycle.preStop` to gracefully handle termination (drain connections).
* `terminationGracePeriodSeconds` to give time for shutdown logic.
* `PodDisruptionBudget` to protect minimal running replicas during voluntary evictions.

**Example Deployment (zero-downtime friendly)**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-zt
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: myapp-zt
  template:
    metadata:
      labels:
        app: myapp-zt
    spec:
      terminationGracePeriodSeconds: 60
      containers:
      - name: http-echo
        image: hashicorp/http-echo:latest
        args: ["-text=hello"]
        ports:
        - containerPort: 5678
        readinessProbe:
          httpGet:
            path: /ready
            port: 5678
          initialDelaySeconds: 5
          periodSeconds: 5
        lifecycle:
          preStop:
            exec:
              command: ["/bin/sh", "-c", "sleep 30"]
```

**PodDisruptionBudget example**

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: myapp-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: myapp-zt
```

**Hands-on steps**

1. Deploy above manifests.
2. Start a long-running `curl` loop from a client to the service to simulate active traffic:

   * `while true; do curl -sS http://<service-ip>:5678/; sleep 1; done`
3. Trigger a rollout by changing the image or args.
4. Watch that `curl` requests keep succeeding (or minimal short failures only if your app can't drain).
5. Observe `kubectl get pods` that old pods remain until new ones are ready and drained.

**Validation**

* No dropped requests during typical rollouts.
* `kubectl rollout status deployment/myapp-zt` returns success.

**Cleanup**
Delete deployment and PDB.

---

# Lab 6 — Using labels and selectors

### Define the problem statement

Organize and control which Pods receive traffic or apply operations to a subset of resources.

### Explain the challenges in the problem

* Mistaken selectors can target wrong pods causing outages.
* Labels are mutable: accidental overwrite can cause services to lose pods.
* Selectors are the core of Services, Deployments, ReplicaSets, NetworkPolicies — mistakes cascade.

### Provide a solution with detailed explanation

**Concepts**

* **Labels**: key/value attached to objects (pods, deployments).
* **Selectors**: used by controllers (Service, ReplicaSet) to identify target objects.

**Example: label & selector usage**

1. Create deployment with labels:

```yaml
metadata:
  name: web
spec:
  template:
    metadata:
      labels:
        app: web
        version: v1
```

2. Create service selecting `app: web`:

```yaml
selector:
  app: web
```

Both `v1` and `v2` pods will be selected if both have `app: web`.

**Hands-on exercise**

1. Deploy `web` with `version: v1` (replicas: 4).
2. Deploy `web` version v2 with label `app: web, version: v2`, replicas: 1.
3. Service pointing to `app: web` should now route to both versions; check `kubectl get pods -l app=web`.
4. Inspect endpoints: `kubectl get endpoints web -o wide`.

**Commands to label resources**

* `kubectl label pod <pod-name> env=staging`
* `kubectl label deployment web version=v2 --overwrite`

**Validation**

* Use `kubectl get pods -l version=v2` and `kubectl get svc -o yaml` to confirm selector coverage.

**Cleanup**
Remove resources.

---

# Lab 7 — Releasing features with canary deployments

### Define the problem statement

Ship a new version to a small subset of users, monitor behavior, and progressively increase traffic if stable.

### Explain the challenges in the problem

* Must be able to serve both versions simultaneously (no breaking protocol changes).
* Traffic split needs to be controlled — plain Kubernetes Service does not provide weighted routing; you use replica counts or service mesh.
* Sticky session / stateful behavior may bias results.

### Provide a solution with detailed explanation

**Method A (native, simple): scale-based canary**

* Both old and new pods share `app=myapp`. New pods have `version=v2`. The Service selects `app=myapp` (ignoring `version`), so traffic is distributed across both versions in proportion to replica counts.

**Example steps**

1. Deploy v1: `replicas: 10` with label `version=v1`.
2. Deploy v2: `replicas: 1` with label `version=v2`, same `app` label.
3. Service selects `app=myapp` → roughly \~1/11 of traffic goes to v2.
4. Observe metrics and logs for errors.
5. If good, increase v2 replicas progressively (3 → 5 → 10), then scale v1 down.

**YAML snippet (service selects only `app: myapp`)**

```yaml
selector:
  app: myapp
```

**Method B (advanced): traffic splitting with a service mesh (Istio/Linkerd) or advanced ingress**

* Use VirtualService (Istio) or Traefik/NGINX annotations to weight traffic (e.g., 10% v2).
* Advantage: precise traffic percentages and header/route matching.

**Istio VirtualService example (conceptual)**

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: myapp
spec:
  hosts:
  - myapp.example.com
  http:
  - route:
    - destination:
        host: myapp
        subset: v2
      weight: 10
    - destination:
        host: myapp
        subset: v1
      weight: 90
```

*(requires Istio DestinationRule subsets)*

**Hands-on exercise (native method)**

1. Deploy v1 as `myapp:v1` replicas:10.
2. Deploy v2 as `myapp:v2` replicas:1 (same `app` label).
3. Generate traffic and monitor logs/metrics.
4. Increase v2 replicas gradually until desired percentage.
5. If issue, scale v2 to 0 to stop canary traffic immediately.

**Validation**

* Observe proportionate traffic distribution by sampling logs.
* Monitor error rate and latency metrics in your monitoring stack.

**Cleanup**
Scale down and delete canary deployment.

---

# Lab 8 — Releasing features with blue-green deployments

### Define the problem statement

Prepare a completely separate environment (green) with the new release, perform full smoke tests, then switch all traffic from blue to green instantly.

### Explain the challenges in the problem

* Must be able to run both versions simultaneously (resource cost doubled briefly).
* Database migrations: green and blue must be compatible (or use migration strategies).
* DNS / LoadBalancer switch must be atomic enough to avoid split traffic during cutover.

### Provide a solution with detailed explanation

**Blue-Green approach steps**

1. **Blue**: current active deployment selected by `Service` (selector `app: myapp, env: blue`).
2. **Green**: new deployment (labels `app: myapp, env: green`) created, but Service still points to blue.
3. Smoke test green internally (port-forward or separate test service).
4. Once green passes, **switch service selector** from `env: blue` → `env: green` (atomic change).
5. Monitor traffic; keep blue available for immediate rollback.

**Example**

* Blue deployment `myapp-blue` with label `env: blue`.
* Green deployment `myapp-green` with label `env: green`.
* Service initially:

```yaml
selector:
  app: myapp
  env: blue
```

* To cutover:

```bash
kubectl patch svc myapp -p '{"spec":{"selector":{"app":"myapp","env":"green"}}}'
```

**Hands-on exercise**

1. Deploy blue (replicas:3) and verify traffic.
2. Deploy green (replicas:3) but do not change service yet.
3. Test green via `kubectl port-forward` to a green pod and run smoke tests.
4. Patch the service selector to env: green.
5. Verify traffic now hits green pods.

**Validation**

* Cutover completed within seconds (service endpoints reflect new pods).
* Ability to patch back to `env: blue` for rollback.

**Notes**

* For external LB or DNS based routing, cutover may need LB rules or DNS TTLs set appropriately.

**Cleanup**
Delete both deployments and service.

---

# Lab 9 — Preparing for rollbacks

### Define the problem statement

If a release causes problems, you must be able to safely restore a previously working state quickly and with minimal data loss.

### Explain the challenges in the problem

* Rollbacks for code are easier than for data; DB schema changes may be irreversible or require complex compatibility.
* Rollback process must be tested and rehearsed.
* Need to identify what to revert (code, config, ingress, DB migrations).
* Rolling back an automated deployment pipeline must not reintroduce the same faulty state repeatedly.

### Provide a solution with detailed explanation

**Application rollbacks (Kubernetes)**

* Kubernetes records rollout history for Deployments.
* Commands:

  * `kubectl rollout history deployment/myapp` — view revisions
  * `kubectl rollout undo deployment/myapp` — revert to previous revision
  * `kubectl rollout undo deployment/myapp --to-revision=3` — revert to specific revision
* Always check `kubectl rollout status` after undo.

**Database & state rollback strategies**

* **Backups**: Take DB snapshot before change; ensure restore tested.
* **Expand → Migrate → Contract**: When adding a column, first expand schema (add nullable column), deploy code writing both old/new ways, backfill data, then switch read path, then remove old column.
* **Feature flags**: Keep risky features behind flags to toggle off quickly without rollback.
* **Immutable infra + versioned migrations**: Keep migration scripts versioned and reversible where possible.

**Operational practices**

* Keep previous stable image available in your registry for quick redeploy.
* Use blue-green or canary to keep previous deployment available for immediate switchback.
* Automate rollbacks in CI/CD pipelines but only after manual verification triggers (or with safe automated checks).

**Hands-on steps (Kubernetes rollback)**

1. `kubectl rollout history deployment/myapp`
2. If new revision broken:

   * `kubectl rollout undo deployment/myapp`
   * Or specify revision: `kubectl rollout undo deployment/myapp --to-revision=2`
3. Verify: `kubectl rollout status deployment/myapp` and run smoke tests.

**Validation**

* Rollback completes and service behaves as before the update.
* No data corruption observed (check DB state and logs).

**Cleanup**

* Archive logs, close incident, and create post-mortem with root cause + improvements.

---

## Common exercises to do across labs (practical checklist)

1. Simulate: break the `/healthz` endpoint → verify liveness causes restart and readiness removes Pod from endpoints.
2. Do a rolling update with `maxUnavailable: 0` and validate no requests fail.
3. Implement a canary by deploying new pods with same `app` label and low replica count; gradually increase and monitor error rates.
4. Perform a blue-green cutover by switching service selector and validate rollback by switching back.

---

## Useful commands cheat-sheet

* `kubectl apply -f <file.yaml>`
* `kubectl get pods -l app=myapp -w`
* `kubectl describe pod <pod>`
* `kubectl rollout status deployment/<name>`
* `kubectl rollout history deployment/<name>`
* `kubectl rollout undo deployment/<name> [--to-revision=N]`
* `kubectl patch svc myapp -p '{"spec":{"selector":{"app":"myapp","env":"green"}}}'`
* `kubectl port-forward svc/my-service 8080:5678` → then `curl http://localhost:8080/healthz`

---

## Cleanup recipe (general)

```bash
kubectl delete -f <manifest.yaml>
# or delete by resource
kubectl delete deployment,myservice,svc -l app=myapp
```

---

## Final notes & best practices (short)

* Always have **readiness** and **liveness** properly implemented before relying on rolling updates.
* Use **PodDisruptionBudgets** for availability during node drains/maintenance.
* Use **feature flags** to decouple code release from behavioral changes.
* For production monitoring, prefer Prometheus + Alertmanager + Grafana and use the Blackbox Exporter for HTTP uptime checks.
* Test rollback and recovery procedures regularly — they are only useful if they work under pressure.


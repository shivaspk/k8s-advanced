# Kubernetes Networking Labs with microk8s (3-Node Cluster)

These labs explore networking concepts in Kubernetes using a 3-node microk8s cluster. Each lab follows the structure:

- **Problem Statement**
- **Challenges**
- **Solution & Explanation**
- **What We Learned**

---

## Lab 1: Understanding Network Routing in Linux

### **Problem Statement**
Kubernetes networking relies heavily on Linux networking concepts like routing, iptables, and interfaces. How do packets move between pods across nodes in a microk8s cluster?

### **Challenges**
- Linux routing tables and interfaces are complex.
- Misconfigured routes lead to unreachable pods.
- Understanding how overlay networks work is key.

### **Solution**
1. **Set up a 3-node microk8s cluster**  
   Ensure you have 3 nodes: `control-plane`, `worker1`, `worker2`.

2. **Check CNI network interfaces**  
   On all nodes:
   ```bash
   ip link show
   ```
   Look for interfaces like `caliXXXXX` (Calico) or `flannel.1` (Flannel).

3. **Inspect routing tables**  
   Run:
   ```bash
   ip route
   ```
   Identify routes for pod CIDRs (e.g., `10.1.0.0/24` via `vethXXXXX`).

4. **Test connectivity between pods on different nodes**
   - Deploy a test app:
     ```bash
     kubectl create deployment net-test --image=alpine -- sleep 3600
     kubectl attach -it net-test -- ping <other-pod-IP>
     ```
   - Find pod IPs:
     ```bash
     kubectl get pods -o wide
     ```

### **What We Learnt**
- Linux routing and interfaces are foundational to Kubernetes pod networking.
- Overlay networks (like VXLAN) enable cross-node routing.
- Tools like `ip route` and `arp` are essential for debugging.

---

## Lab 2: Understanding Network Requirements

### **Problem Statement**
Kubernetes has specific networking requirements. How do these apply in a microk8s 3-node cluster?

### **Challenges**
- Ensuring no IP conflicts between pods and services.
- Meeting port and protocol requirements.
- Supporting DNS, service discovery, and network policies.

### **Solution**
1. **Review microk8s network settings**  
   Check `cluster-info` for CNI config:
   ```bash
   cat /var/snap/microk8s/current/args/cni-network
   ```
   Typically uses `10.1.0.0/16` for pods.

2. **Verify service CIDR**  
   Run:
   ```bash
   kubectl get svc -n kube-system | grep service
   ```
   Usually `10.152.183.0/24`.

3. **Test DNS resolution**
   Deploy `dnsutils`:
   ```bash
   kubectl run -i --tty dns-test --image=tutum/dnsutils --restart=Never -- sh
   ```
   Inside shell:
   ```bash
   nslookup kubernetes.default
   ```

4. **Check port requirements**
   Ensure ports like 6443 (API), 10250 (kubelet), and 10249/10250 (kube-proxy) are open between nodes.

### **What We Learnt**
- Kubernetes requires unique, non-overlapping CIDRs for pods and services.
- Core components (kube-dns, kube-proxy) must be reachable.
- DNS and network connectivity are essential for service discovery.

---

## Lab 3: Exploring the Endpoints

### **Problem Statement**
How are Services linked to Pods? Endpoints represent this mapping. Explore how endpoints are created and updated.

### **Challenges**
- Endpoints change dynamically as pods scale or restart.
- Misconfigured selectors result in empty endpoints.
- Debugging requires inspecting both Service and Pod labels.

### **Solution**
1. **Deploy a sample app with a Service**
   ```yaml
   # nginx-svc.yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: nginx-svc
   spec:
     selector:
       app: nginx
     ports:
       - protocol: TCP
         port: 80
         targetPort: 80
   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: nginx
   spec:
     replicas: 3
     selector:
       matchLabels:
         app: nginx
     template:
       metadata:
         labels:
           app: nginx
       spec:
         containers:
         - name: nginx
           image: nginx:latest
   ```
   Apply:
   ```bash
   kubectl apply -f nginx-svc.yaml
   ```

2. **Check Endpoints**
   ```bash
   kubectl get endpoints nginx-svc
   ```
   Observe IPs of running pods.

3. **Scale deployment and verify endpoint updates**
   ```bash
   kubectl scale deployment nginx --replicas=1
   kubectl get endpoints nginx-svc -w
   ```

### **What We Learnt**
- Endpoints are automatically synced based on Service selector and Pod labels.
- Services route traffic only to pods listed in their Endpoints.
- Scaling or relabeling pods updates Endpoints in real time.

---

## Lab 4: Balancing In-Cluster Traffic

### **Problem Statement**
How does Kubernetes distribute traffic within a cluster? Explore kube-proxy’s role in load balancing.

### **Challenges**
- kube-proxy can use iptables or IPVS (in newer versions).
- Load balancing is per-pod, not per-container.
- Understanding session affinity and proxy mode is important.

### **Solution**
1. **Check kube-proxy mode**
   ```bash
   kubectl get configmap -n kube-system kube-proxy -o yaml | grep mode
   ```
   Likely `iptables` or `ipvs`.

2. **Deploy a multi-pod app**
   ```yaml
   # echo-svc.yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: echo
   spec:
     replicas: 3
     selector:
       matchLabels:
         app: echo
     template:
       metadata:
         labels:
           app: echo
       spec:
         containers:
         - name: echo
           image: k8s.gcr.io/echoserver:1.4
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: echo-svc
   spec:
     selector:
       app: echo
     ports:
     - port: 80
   ```
   Apply and expose:
   ```bash
   kubectl apply -f echo-svc.yaml
   kubectl expose svc echo-svc --port=80 --target-port=8080
   ```

3. **Send repeated requests to observe round-robin**
   ```bash
   for i in {1..10}; do
     kubectl exec -it $(kubectl get pod -l app=echo -o jsonpath='{.items[0].metadata.name}') -- curl -s http://echo-svc;
     sleep 1;
   done
   ```
   Observe responses from different pods.

### **What We Learnt**
- kube-proxy implements load balancing via iptables/IPVS rules.
- Traffic is distributed across pods in the Service.
- kube-proxy does not do per-pod health checks (use readiness probes instead).

---

## Lab 5: Routing Traffic with kube-proxy

### **Problem Statement**
How does kube-proxy manage iptables/IPVS rules to route traffic to backend pods?

### **Challenges**
- Understanding iptables chains like `KUBE-SERVICES`, `KUBE-SEP-XXX`.
- Debugging rules can be complex.
- kube-proxy must sync rules across nodes.

### **Solution**
1. **SSH into a worker node**
   ```bash
   ssh user@worker1
   ```

2. **Inspect iptables rules**
   ```bash
   sudo iptables -t nat -L -n | grep KUBE-SVC
   sudo iptables -t nat -L -n | grep KUBE-SEP
   ```
   Look for rules matching your Service IP.

3. **Trace a connection**
   From a pod:
   ```bash
   kubectl run -it debug --image=curlimages/curl --rm --restart=Never -- sh
   ```
   Inside pod:
   ```bash
   curl -v http://echo-svc
   ```
   On worker node, monitor conntrack:
   ```bash
   sudo conntrack -L | grep <service-ip>
   ```

### **What We Learnt**
- kube-proxy writes iptables/IPVS rules to direct traffic to endpoints.
- Each Service gets a chain that points to per-pod endpoint chains.
- Rules are applied per-node and kept consistent via leader election.

---

## Lab 6: CRI, CNI, CSI: Interfaces for the Kubelet

### **Problem Statement**
Kubelet communicates with container runtime (CRI), network (CNI), and storage (CSI) plugins. How do these interfaces work together?

### **Challenges**
- Confusion between CRI (containerd), CNI (Calico/Flannel), and CSI (LVM, cloud providers).
- Configuration files and socket paths vary.
- Debugging requires checking logs and config files.

### **Solution**
1. **Check container runtime (CRI)**
   On any node:
   ```bash
   sudo cat /var/snap/microk8s/current/args/containerd/config.toml
   ```
   Should point to containerd socket: `containerd.sock`.

2. **Check CNI config**
   ```bash
   cat /var/snap/microk8s/current/args/cni-network
   ```
   Typically uses `10.1.0.0/16`, with config in `/etc/cni/net.d/`.

3. **Check CSI plugins**
   ```bash
   kubectl get pods -n kube-system | grep csi
   ```
   Look for drivers like `ebs-csi`, `hostpath-csi`, etc.

4. **Deploy a pod and verify interfaces**
   ```yaml
   # test-pvc.yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: test-pvc
   spec:
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: 1Gi
   ---
   apiVersion: v1
   kind: Pod
   metadata:
     name: test-pod
   spec:
     containers:
     - name: test
       image: busybox
       command: ["sh", "-c", "sleep 3600"]
       volumeMounts:
       - name: data
         mountPath: /data
     volumes:
     - name: data
       persistentVolumeClaim:
         claimName: test-pvc
   ```
   Apply and check node:
   ```bash
   kubectl apply -f test-pvc.yaml
   df -h | grep /var/snap/microk8s/common/var-lib-kubelet/pods/
   ```

### **What We Learnt**
- CRI (containerd) manages container lifecycle.
- CNI handles pod networking and IP assignment.
- CSI handles persistent storage mounting.
- These interfaces are decoupled and pluggable.

---

## Lab 7: Choosing Between Latency and Load Balancing

### **Problem Statement**
Should you optimize for low latency or high throughput/load balancing? How do Service types affect this?

### **Challenges**
- Cluster-local traffic vs. cross-region.
- kube-proxy mode (iptables vs. IPVS) impacts latency.
- NodePort/LoadBalancer introduce extra hops.

### **Solution**
1. **Deploy a latency-sensitive app**
   ```yaml
   # latency-test.yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: latency-app
   spec:
     replicas: 2
     selector:
       matchLabels:
         app: latency
     template:
       metadata:
         labels:
           app: latency
       spec:
         containers:
         - name: latency
           image: python:3.9
           command: ["python", "-m", "http.server", "8000"]
           resources:
             limits:
               cpu: 100m
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: latency-svc
   spec:
     ports:
     - port: 80
       targetPort: 8000
     selector:
       app: latency
     type: ClusterIP
   ```
   Apply:
   ```bash
   kubectl apply -f latency-test.yaml
   ```

2. **Benchmark latency using `kubectl exec`**
   ```bash
   kubectl run bench --image=alpine --restart=Never -- sh -c "apk add --no-cache curl && curl -w '%{time_total}' http://latency-svc"
   ```

3. **Change Service type to NodePort and re-test**
   Edit service:
   ```bash
   kubectl edit svc latency-svc
   ```
   Change `type: NodePort`, save, then:
   ```bash
   curl -w '%{time_total}' http://<any-node-ip>:<nodeport>
   ```

### **What We Learnt**
- ClusterIP is fastest for in-cluster traffic.
- NodePort and LoadBalancer add latency due to kube-proxy and iptables/IPVS.
- IPVS mode generally offers lower latency than iptables.

---

## Lab 8: Pros and Cons of the 4 Types of Services

### **Problem Statement**
Kubernetes supports four Service types: ClusterIP, NodePort, LoadBalancer, and ExternalName. When should each be used?

### **Challenges**
- Misuse can expose services unintentionally or cause connectivity issues.
- Cloud provider integration is required for LoadBalancer.
- ExternalName hides internal services.

### **Solution**
1. **Create all four service types**
   ```yaml
   # services.yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: clusterip-svc
   spec:
     type: ClusterIP
     selector:
       app: nginx
     ports:
     - port: 80
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: nodeport-svc
   spec:
     type: NodePort
     selector:
       app: nginx
     ports:
     - port: 80
       nodePort: 30080
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: loadbalancer-svc
   spec:
     type: LoadBalancer
     selector:
       app: nginx
     ports:
     - port: 80
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: externalname-svc
   spec:
     type: ExternalName
     externalName: my.database.example.com
   ```
   Apply:
   ```bash
   kubectl apply -f services.yaml
   ```

2. **Describe and test each**
   ```bash
   kubectl get svc
   kubectl describe svc clusterip-svc
   kubectl describe svc nodeport-svc
   kubectl describe svc loadbalancer-svc  # Note external IP if in cloud
   kubectl get svc externalname-svc
   nslookup externalname-svc
   ```

### **What We Learnt**
| Service Type      | Pros                                      | Cons                                      |
|-------------------|-------------------------------------------|-------------------------------------------|
| ClusterIP         | Internal, secure, no external exposure    | Only reachable from cluster               |
| NodePort          | Simple, works on-prem                     | Exposes port on all nodes, less control   |
| LoadBalancer      | Cloud integration, external access        | Cost, cloud dependency                    |
| ExternalName      | Maps to external DNS                      | No proxying, no load balancing            |

---

## Lab 9: Discovering Services

### **Problem Statement**
How do pods discover Services? Explore DNS, environment variables, and endpoints.

### **Challenges**
- DNS may be slow or misconfigured.
- Environment variables are set at pod creation and don’t update.
- Endpoints can be manually inspected.

### **Solution**
1. **Deploy a test service and DNS utility**
   ```bash
   kubectl run svc-discovery --image=busybox --restart=Never -- sh -c "sleep 3600"
   kubectl exec -it svc-discovery -- nslookup loadbalancer-svc
   kubectl exec -it svc-discovery -- wget -O- http://loadbalancer-svc
   ```

2. **Check environment variables**
   ```bash
   kubectl exec -it svc-discovery -- env | grep SERVICE
   ```

3. **Manually look up endpoints**
   ```bash
   kubectl get endpoints loadbalancer-svc
   ```

### **What We Learnt**
- DNS (CoreDNS) is the primary discovery mechanism.
- Environment variables are set once and not updated.
- Endpoints provide direct pod IPs for manual discovery.

---

## Lab 10: Routing Traffic with an Ingress Controller

### **Problem Statement**
How to expose multiple HTTP services via a single IP? Use Ingress and an Ingress controller.

### **Challenges**
- Ingress requires a controller (e.g., nginx, traefik).
- TLS and host-based routing need careful config.
- Debugging routing rules can be hard.

### **Solution**
1. **Install nginx Ingress controller**
   ```bash
   microk8s helm install ingress nginx/ingress-nginx
   ```

2. **Expose the controller**
   Patch service to NodePort:
   ```bash
   kubectl patch svc ingress-nginx-controller -p '{"spec": {"type": "NodePort"}}'
   ```

3. **Deploy two test apps**
   ```yaml
   # app1.yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: web1
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: web1
     template:
       metadata:
         labels:
           app: web1
       spec:
         containers:
         - name: nginx
           image: nginx:latest
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: web1-svc
   spec:
     selector:
       app: web1
     ports:
     - port: 80
   ---
   # app2.yaml (similar, app: web2, name: web2-svc)
   ```
   Apply both.

4. **Create Ingress resource**
   ```yaml
   # ingress.yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: test-ingress
     annotations:
       nginx.ingress.kubernetes.io/rewrite-target: /
   spec:
     rules:
     - host: web1.example.com
       http:
         paths:
         - path: /
           pathType: Prefix
           backend:
             service:
               name: web1-svc
               port:
                 number: 80
     - host: web2.example.com
       http:
         paths:
         - path: /
           pathType: Prefix
           backend:
             service:
               name: web2-svc
               port:
                 number: 80
   ```
   Apply:
   ```bash
   kubectl apply -f ingress.yaml
   ```

5. **Test with curl (update `/etc/hosts` or use --resolve)**
   ```bash
   curl -H "Host: web1.example.com" http://<node-ip>:<nodeport>
   curl -H "Host: web2.example.com" http://<node-ip>:<nodeport>
   ```

### **What We Learnt**
- Ingress provides HTTP(S) routing at Layer 7.
- Requires a controller (like nginx) to function.
- Host-based routing and path rewrites are powerful but require careful config.

---

## Lab 11: End-to-End Traffic Journey

### **Problem Statement**
Trace a request from outside the cluster all the way to a pod and back.

### **Challenges**
- Multiple layers: external → Ingress → Service → kube-proxy → pod → app.
- Each hop involves routing, NAT, and filtering.
- Debugging requires logs and packet inspection.

### **Solution**
1. **Deploy a simple echo app**
   ```yaml
   # echo-full.yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: echo
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: echo
     template:
       metadata:
         labels:
           app: echo
       spec:
         containers:
         - name: echo
           image: k8s.gcr.io/echoserver:1.4
           env:
           - name: POD_IP
             valueFrom:
               fieldRef:
                 fieldPath: status.podIP
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: echo-svc
   spec:
     selector:
       app: echo
     ports:
     - port: 80
   ```
   Apply.

2. **Expose via Ingress**
   ```yaml
   # ingress-echo.yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: echo-ingress
   spec:
     rules:
     - host: echo.example.com
       http:
         paths:
         - path: /
           pathType: Prefix
           backend:
             service:
               name: echo-svc
               port:
                 number: 80
   ```
   Apply.

3. **Trace the request**
   - From outside:
     ```bash
     curl -H "Host: echo.example.com" http://<ingress-ip>:<port>
     ```
   - Ingress logs:
     ```bash
     kubectl logs -l app.kubernetes.io/name=ingress-nginx
     ```
   - Service endpoints:
     ```bash
     kubectl get endpoints echo-svc
     ```
   - Pod logs:
     ```bash
     kubectl logs <echo-pod>
     ```
   - Observe request IP, host header, and path.

### **What We Learnt**
- A request flows: Internet → Ingress → Service → kube-proxy → Pod → Container.
- Each hop preserves headers and metadata.
- Tools like `kubectl logs`, `tcpdump`, and `kubectl describe` are critical for tracing.

---

# Final Takeaways

- **Networking is foundational:** From CNI to Services to Ingress, each layer plays a critical role.
- **Debugging is multi-layered:** Use `ip`, `iptables`, `kubectl describe`, and pod/logs to trace issues.
- **microk8s simplifies setup:** Built-in CNI, DNS, and Ingress make networking easy to explore.
- **End-to-end visibility matters:** Understanding traffic flow from outside to pod helps design resilient systems.

These labs provide hands-on experience with Kubernetes networking in a real-world microk8s 3-node cluster. Happy networking!
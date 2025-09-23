# Kubernetes Architecture on microk8s Labs

These labs explore the inner workings of Kubernetes deployed on microk8s. We will cover how to set up single and multi-node clusters, examine the control plane, work with etcd and RAFT, understand the event-based architecture and the kubelet, verify HA setups, create a multi-master cluster using microk8s, and explore the API without kubectl.

---

## Lab 1: Single and Multi-Node Clusters

### **Problem Statement**
You need to understand how microk8s operates as a single-node cluster and how to expand it into a multi-node cluster for resilience and load distribution.

### **Challenges**
- Single-node clusters are simple but limited in fault tolerance.
- Configuring multi-node clusters involves proper network configuration.
- Ensuring that nodes communicate securely and reliably.

### **Solution**
1. **Single-Node Setup**  
   Install microk8s on a single machine:
   ```bash
   sudo snap install microk8s --classic
   sudo microk8s status --wait-ready
   ```
   Verify the single-node cluster:
   ```bash
   sudo microk8s kubectl get nodes
   ```

2. **Expanding to a Multi-Node Cluster**  
   On the master node:
   ```bash
   sudo microk8s add-node
   ```
   This will output a join command similar to:
   ```bash
   microk8s join 192.168.1.100:25000/abcdef1234567890
   ```
   On other nodes:
   ```bash
   sudo snap install microk8s --classic
   sudo microk8s join 192.168.1.100:25000/abcdef1234567890
   ```
   Verify all nodes are connected:
   ```bash
   sudo microk8s kubectl get nodes
   ```

### **What We Learnt**
- microk8s supports easy conversion from a single-node to a multi-node cluster.
- The `add-node` command provides a simple mechanism to join worker nodes.
- Multi-node clusters provide a higher degree of fault tolerance and scalability.

---

## Lab 2: Examining the Control Plane

### **Problem Statement**
Understanding the control plane components is key to grasping how Kubernetes functions. Explore what makes up the control plane in a microk8s environment.

### **Challenges**
- The control plane’s components are often abstracted.
- Identifying and examining the components without interfering with operations.
- Microk8s documentation may hide some internal details.

### **Solution**
1. **Access microk8s logs**  
   View the logs of the Kubernetes API server:
   ```bash
   sudo journalctl -u snap.microk8s.daemon-apiserver -n 100 --no-pager
   ```
2. **List control plane components**
   Using microk8s commands:
   ```bash
   sudo microk8s kubectl get pods -n kube-system
   ```
   Look for components such as `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, and `etcd`.

3. **Examine specific component details**  
   For example, inspect the etcd pod:
   ```bash
   sudo microk8s kubectl describe pod etcd -n kube-system
   ```

### **What We Learnt**
- The control plane in microk8s is made up of standard Kubernetes components.
- Each component (API server, scheduler, controller-manager, etcd) can be inspected through logs and Kubernetes queries.
- microk8s packages these components using a snap for simplicity, but the underlying architecture remains standard.

---

## Lab 3: Persisting Changes in etcd

### **Problem Statement**
Persistent data such as cluster state is stored in etcd. It is crucial to verify that changes persist properly even when you restart or modify nodes.

### **Challenges**
- Direct interaction with etcd is complex and can risk cluster integrity.
- Understanding data persistence mechanisms requires careful handling.
- Ensuring a backup and restore strategy.

### **Solution**
1. **Verify etcd Key-Value Data**  
   With microk8s, you can access etcd data using the embedded etcdctl:
   ```bash
   sudo microk8s etcdctl get / --prefix --keys-only
   ```
2. **Test Persistence by Modifying a Resource**  
   Create a test namespace:
   ```bash
   sudo microk8s kubectl create namespace test-etcd
   ```
   List etcd keys again:
   ```bash
   sudo microk8s etcdctl get / --prefix --keys-only | grep test-etcd
   ```
3. **Restart microk8s Services**  
   ```bash
   sudo microk8s stop
   sudo microk8s start
   ```
   Re-validate that the namespace still exists:
   ```bash
   sudo microk8s kubectl get namespaces
   ```

### **What We Learnt**
- etcd stores core Kubernetes data, and you can interact with it using etcdctl.
- Changes made to the Kubernetes cluster reflect in etcd.
- Even after a service restart, persistent data (like namespaces and resource configurations) remains intact.

---

## Lab 4: Syncing Changes with RAFT

### **Problem Statement**
etcd uses the RAFT consensus algorithm to achieve distributed agreement. Understand and verify RAFT syncing between nodes in a multi-node microk8s cluster.

### **Challenges**
- RAFT is complex and introspection of its internal state is not trivial.
- Directly interacting with the RAFT log can risk cluster stability.
- Monitoring and verifying RAFT synchronization without affecting operations.

### **Solution**
1. **Access the etcd Cluster Health**  
   On the master node, run:
   ```bash
   sudo microk8s etcdctl endpoint health --cluster
   ```
   This command shows the health status of all etcd members.
2. **Examine RAFT Leader**  
   Find the leader by querying:
   ```bash
   sudo microk8s etcdctl endpoint status --write-out=table
   ```
   The output includes RAFT information indicating which node is the leader.
3. **Simulate a Change and Observe Consensus Propagation**  
   Create a new ConfigMap:
   ```bash
   sudo microk8s kubectl create configmap raft-test --from-literal=test="value"
   ```
   Then, run the health and status commands again to ensure that the update is recognized across etcd members.

### **What We Learnt**
- RAFT provides the consensus mechanism needed for a distributed etcd datastore.
- The health and endpoint status commands verify that decisions (like leader election) are correctly reflected.
- Changes in Kubernetes resources are consistently synced across the etcd cluster.

---

## Lab 5: Event-Based Architecture

### **Problem Statement**
Kubernetes is built around an event-driven model that drives internal state changes. Learn to observe these events in microk8s to debug and understand system behavior.

### **Challenges**
- High volume of events can make filtering difficult.
- Differentiating between normal and error events.
- Need to monitor events in real time.

### **Solution**
1. **List All Events**  
   View cluster events:
   ```bash
   sudo microk8s kubectl get events --all-namespaces
   ```
2. **Filter Events for a Specific Namespace**  
   For example, for the `default` namespace:
   ```bash
   sudo microk8s kubectl get events -n default
   ```
3. **Watch Events in Real Time**  
   To monitor live events:
   ```bash
   sudo microk8s kubectl get events --watch
   ```
4. **Generate Test Events**  
   Create a resource that likely triggers events, for example, creating and then deleting a pod:
   ```bash
   sudo microk8s kubectl run event-test --image=nginx --restart=Never --rm --wait --timeout=30s
   ```

### **What We Learnt**
- Kubernetes emits a wide array of events detailing operations, warnings, and errors.
- Events help in troubleshooting and understanding system behavior.
- Filtering and real-time watching of events is an effective way to monitor cluster state.

---

## Lab 6: Understanding the Kubelet

### **Problem Statement**
The kubelet is the agent running on each cluster node, ensuring containers are healthy and running as desired. We need to understand its role and how to verify its operation.

### **Challenges**
- The kubelet runs at the node level, making its logs and behavior slightly more dispersed.
- Identifying errors or warnings directly from node-level components.
- Limited documentation on deep kubelet internals for beginners.

### **Solution**
1. **Inspect Kubelet Status on a Node**  
   On any cluster node, check the kubelet service status:
   ```bash
   sudo systemctl status snap.microk8s.daemon-kubelet
   ```
2. **Examine Kubelet Logs**  
   Use journalctl (if using systemd):
   ```bash
   sudo journalctl -u snap.microk8s.daemon-kubelet -n 100 --no-pager
   ```
3. **Deploy a Pod and See Kubelet Interaction**  
   Create a simple pod:
   ```bash
   sudo microk8s kubectl run kubelet-test --image=nginx --restart=Never
   sudo microk8s kubectl get pods
   ```
   Then, check corresponding kubelet logs around the pod creation time.

### **What We Learnt**
- The kubelet is critical for pod lifecycle management and node status reporting.
- Its logs provide insight into node-specific issues and container readiness.
- Understanding kubelet operations helps diagnose node-level problems.

---

## Lab 7: Verifying "No Single Point of Failure" in microk8s

### **Problem Statement**
Ensure that the microk8s setup does not rely on any single point of failure, especially when running a multi-node or multi-master cluster.

### **Challenges**
- Single-node clusters inherently have a single point of failure.
- Simulating node or component failure without affecting the entire cluster requires careful planning.
- Monitoring tools may be necessary to validate HA behavior.

### **Solution**
1. **Set Up a Multi-Node Cluster**  
   Follow Lab 1 to create a multi-node cluster.
2. **Simulate Node Failure**  
   On one of the worker nodes, stop microk8s:
   ```bash
   sudo microk8s stop
   ```
3. **Verify Cluster Continuity**  
   From the master node, run:
   ```bash
   sudo microk8s kubectl get nodes
   sudo microk8s kubectl get pods --all-namespaces
   ```
   Observe that workloads are rescheduled (if configured for high availability) or at least remain accessible.
4. **Check HA of the Control Plane (For Multi-Master)**  
   In a multi-master configuration (see Lab 8), ensure that if one control plane node goes down, the cluster still operates.

### **What We Learnt**
- A multi-node configuration is essential for avoiding single points of failure.
- Simulated node failures help in validating high availability.
- microk8s, when configured correctly (especially in multi-master setups), maintains control plane continuity.

---

## Lab 8: Setting Up a Multi-Master Cluster Using microk8s

### **Problem Statement**
A single master can become a bottleneck or point of failure. Set up a multi-master cluster using microk8s to ensure high availability of the control plane.

### **Challenges**
- Multi-master configuration is more complex than a single master.
- Ensuring proper load balancing and control plane communication.
- Additional configurations may be required to handle etcd clustering.

### **Solution**
1. **Prepare Multiple Machines** that are ready to run microk8s.
2. **Install microk8s on Each Machine**  
   On each machine:
   ```bash
   sudo snap install microk8s --classic
   ```
3. **Enable High Availability Add-on**  
   On the first machine (considered the leader):
   ```bash
   sudo microk8s enable ha-cluster
   ```
4. **Join Additional Masters**  
   On subsequent machines, join the high availability cluster:
   ```bash
   sudo microk8s join <leader-ip>:25000/<token>
   ```
   (The leader machine will provide a join command.)
5. **Verify Multi-Master Setup**  
   On any machine, run:
   ```bash
   sudo microk8s kubectl get nodes
   ```
   Confirm that all master/control-plane nodes appear as ready.

### **What We Learnt**
- microk8s offers built-in support for high availability through the HA cluster addon.
- Joining additional masters ensures redundancy for the control plane.
- Multi-master setups distribute the load and improve fault tolerance.

---

## Lab 9: Exploring the API Without kubectl

### **Problem Statement**
While kubectl is the standard tool for interacting with Kubernetes, sometimes you need to work directly with the API to gain deeper insights or for automation purposes.

### **Challenges**
- The Kubernetes API requires authentication and appropriate permissions.
- Crafting HTTP requests manually can be error-prone.
- Understanding the API endpoints and the JSON data structure is necessary.

### **Solution**
1. **Access the API Server Certificate and Token**  
   Retrieve the service account token:
   ```bash
   TOKEN=$(sudo microk8s kubectl -n default get secret $(sudo microk8s kubectl -n default get sa/default -o jsonpath="{.secrets[0].name}") -o jsonpath="{.data.token}" | base64 --decode)
   ```
   Also, fetch the CA certificate (usually under `/var/snap/microk8s/current/certs/ca.crt`).
2. **Make an API Request with curl**  
   For example, to get all pods:
   ```bash
   curl -k \
     -H "Authorization: Bearer ${TOKEN}" \
     https://127.0.0.1:16443/api/v1/pods
   ```
   (Adjust the API server port if needed; microk8s typically exposes the API on a custom port.)
3. **Experiment with Other Endpoints**  
   Query nodes:
   ```bash
   curl -k \
     -H "Authorization: Bearer ${TOKEN}" \
     https://127.0.0.1:16443/api/v1/nodes
   ```

### **What We Learnt**
- The Kubernetes API can be directly accessed using standard HTTP clients (like curl).
- Authentication and certificate validation are critical when bypassing kubectl.
- Direct API access helps in scripting and integrating Kubernetes interactions into custom tools.

---

# Final Takeaways

- **Multi-Node vs. Single-Node**: Understanding cluster scaling is fundamental for enhancing resilience.
- **Control Plane Insights**: Diving into the logs and statuses of API server, scheduler, controller-manager, and etcd builds deep operational knowledge.
- **Data Persistence and Consensus**: etcd’s role and the RAFT algorithm ensure cluster state persistence and reliability.
- **Observability**: Events and kubelet logs are essential for monitoring and troubleshooting.
- **High Availability**: Verifying there is no single point of failure and setting up a multi-master cluster are critical for production readiness.
- **API Flexibility**: Accessing the API directly empowers you to build custom automation and gain insights beyond what kubectl provides.

These labs provide a comprehensive exploration of Kubernetes architecture with microk8s and offer practical experience in managing and troubleshooting key components. Happy clustering!
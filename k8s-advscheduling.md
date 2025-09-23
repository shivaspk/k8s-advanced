# Advanced Scheduling Labs

These labs cover topics such as the inner workings of the Kubernetes scheduler, filters and predicates, how to use nodeSelector, node affinity, pod affinity/anti-affinity, taints and tolerations, and even building or using scheduler plugins and custom schedulers.

---

## Lab 1: How the Scheduler Works in Kubernetes

### **Problem Statement**
Understand how the Kubernetes scheduler selects nodes for pod placement. Being aware of its internal workflow can help in fine-tuning deployments and troubleshooting scheduling issues.

### **Challenges**
- The scheduling process involves several phases (filtering and scoring).
- It uses a combination of built-in filters (predicates) and scores (priorities).
- Debugging scheduling issues can be nontrivial because multiple factors interact.

### **Solution**
1. **Overview of the Scheduler Process**  
   When a pod is created, the scheduler performs the following:
   - **Filtering (Predicates):** Eliminates nodes that do not meet the pod’s requirements (e.g., insufficient resources, node labels).
   - **Scoring (Priorities):** Ranks the remaining nodes to choose the most suitable one.

2. **Examine Scheduler Logs**  
   On your control plane node, check the scheduler logs for detailed scheduling information:
   ```bash
   journalctl -u kube-scheduler -n 100 --no-pager
   ```
   This log provides insights into how nodes are filtered and scored.

3. **Simulate a Scheduling Decision**  
   Create a simple pod and observe where it is scheduled:
   ```yaml
   # simple-pod.yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: simple-pod
   spec:
     containers:
     - name: nginx
       image: nginx:latest
   ```
   Apply with:
   ```bash
   kubectl apply -f simple-pod.yaml
   kubectl get pod simple-pod -o wide
   ```

### **What We Learnt**
- The Kubernetes scheduler works in two main steps: filtering out unsuitable nodes and then scoring/ranking remaining nodes.
- Scheduler logs (or events) help diagnose scheduling issues or unexpected pod placements.
- Knowing the scheduler’s process can aid in designing better pod scheduling constraints.

---

## Lab 2: Filters and Predicates

### **Problem Statement**
How does the scheduler filter out nodes that don’t meet a pod’s requirements? Understanding filters (predicates) is key for ensuring pods only land on nodes that meet essential criteria.

### **Challenges**
- The default predicates check for resource availability, node selectors, affinity rules, etc.
- Custom predicates are hard to configure without understanding internal logic.
- Debugging why a pod is not scheduled involves piecing together the seemingly disparate checks.

### **Solution**
1. **Review Built-In Predicates**  
   Some built-in filters include:
   - **PodFitsResources:** Checks if the node can satisfy resource requests.
   - **PodFitsHostPorts:** Ensures there’s no conflict in hostPort usage.
   - **PodAffinity/AntiAffinity:** Validates pod placement relative to other pods.

2. **Trigger a Filtering Scenario**  
   Create a pod that requests high resources:
   ```yaml
   # high-resources-pod.yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: high-resources-pod
   spec:
     containers:
     - name: busybox
       image: busybox
       command: ["sleep", "3600"]
       resources:
         requests:
           memory: "2Gi"
           cpu: "2"
   ```
   Apply and then check events:
   ```bash
   kubectl apply -f high-resources-pod.yaml
   kubectl describe pod high-resources-pod
   ```
   Examine the events section to identify which predicate prevented scheduling if any.

### **What We Learnt**
- Filters (predicates) play a critical role in determining node viability.
- Resource requests and conflicts (e.g., hostPort) directly affect scheduling decisions.
- Describing pods and reviewing events is essential to troubleshoot predicate failures.

---

## Lab 3: Using nodeSelector

### **Problem Statement**
You need to restrict which nodes can host certain pods. The nodeSelector mechanism provides a simple way to force pod scheduling based on key-value pairs in node labels.

### **Challenges**
- Incorrect labeling or typos in keys/values can lead to unscheduled pods.
- Over-constraining scheduling can reduce cluster flexibility.
- Ensuring labels are consistently applied across nodes.

### **Solution**
1. **Label a Node**  
   Choose a node and apply a label:
   ```bash
   kubectl label nodes <node-name> disktype=ssd
   ```
2. **Create a Pod with nodeSelector**  
   Create a pod that only runs on nodes with the label `disktype=ssd`:
   ```yaml
   # node-selector-pod.yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: node-selector-pod
   spec:
     containers:
     - name: nginx
       image: nginx
     nodeSelector:
       disktype: ssd
   ```
   Apply with:
   ```bash
   kubectl apply -f node-selector-pod.yaml
   kubectl get pod node-selector-pod -o wide
   ```

### **What We Learnt**
- The `nodeSelector` is a straightforward method to restrict scheduling based on node labels.
- Consistency in node labeling is crucial for effective scheduling.
- nodeSelector is a good starting point, but lacks the flexibility that affinities provide for more complex requirements.

---

## Lab 4: Node Affinity

### **Problem Statement**
Improve scheduling flexibility by using node affinity rules rather than the simple exact-match of nodeSelector. Node affinity lets you specify soft (preferred) and hard (required) rules.

### **Challenges**
- Creating affinity rules involves understanding the difference between `requiredDuringSchedulingIgnoredDuringExecution` and `preferredDuringSchedulingIgnoredDuringExecution`.
- Incorrect affinity configuration may lead to pods being unscheduled.
- Balancing strict requirements and cluster flexibility requires careful planning.

### **Solution**
1. **Create a Pod with Node Affinity**  
   Instead of a nodeSelector, include affinity rules:
   ```yaml
   # node-affinity-pod.yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: node-affinity-pod
   spec:
     containers:
     - name: nginx
       image: nginx
     affinity:
       nodeAffinity:
         requiredDuringSchedulingIgnoredDuringExecution:
           nodeSelectorTerms:
           - matchExpressions:
             - key: disktype
               operator: In
               values:
               - ssd
         preferredDuringSchedulingIgnoredDuringExecution:
         - weight: 1
           preference:
             matchExpressions:
             - key: zone
               operator: In
               values:
               - east
   ```
2. **Apply and Verify Scheduling**  
   Apply the configuration:
   ```bash
   kubectl apply -f node-affinity-pod.yaml
   kubectl get pod node-affinity-pod -o wide
   ```
   Observe that the pod is scheduled to a node meeting the required `disktype` and—if possible—the preferred `zone` criteria.

### **What We Learnt**
- Node affinity offers additional flexibility by distinguishing between hard and soft constraints.
- Required rules ensure critical requirements, while preferred rules help optimize placement.
- Node affinity can improve workload distribution across topology domains.

---

## Lab 5: Pod Affinity and Anti-Affinity

### **Problem Statement**
Control where pods are scheduled in relation to each other, either to co-locate (affinity) or to spread out (anti-affinity) for high availability.

### **Challenges**
- Setting up affinity rules between pods can be complex due to label selectors.
- Overly restrictive pod affinity/anti-affinity rules risk causing pods to remain unscheduled.
- Balancing high availability with performance efficiency.

### **Solution**
1. **Pod Affinity Example**  
   Create a pod that prefers to run on the same node as another pod with a specific label:
   ```yaml
   # pod-affinity.yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: pod-affinity-pod
     labels:
       app: frontend
   spec:
     containers:
     - name: nginx
       image: nginx
     affinity:
       podAffinity:
         preferredDuringSchedulingIgnoredDuringExecution:
         - weight: 100
           podAffinityTerm:
             labelSelector:
               matchExpressions:
               - key: app
                 operator: In
                 values:
                 - backend
             topologyKey: "kubernetes.io/hostname"
   ```
2. **Pod Anti-Affinity Example**  
   Create a pod that avoids nodes that already run pods with a specific label:
   ```yaml
   # pod-antiaffinity.yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: pod-antiaffinity-pod
     labels:
       app: batch
   spec:
     containers:
     - name: busybox
       image: busybox
       args: ["sleep", "3600"]
     affinity:
       podAntiAffinity:
         requiredDuringSchedulingIgnoredDuringExecution:
         - labelSelector:
             matchExpressions:
             - key: app
               operator: In
               values:
               - critical
           topologyKey: "kubernetes.io/hostname"
   ```
3. **Deploy and Verify**  
   Apply these configurations:
   ```bash
   kubectl apply -f pod-affinity.yaml
   kubectl apply -f pod-antiaffinity.yaml
   ```
   Use `kubectl describe pod <pod-name>` to see how affinity rules affected scheduling decisions.

### **What We Learnt**
- Pod affinity helps co-locate related pods for performance benefits.
- Pod anti-affinity is an effective strategy to improve availability by spreading critical workloads.
- Using label selectors and topology keys is essential for accurate scheduling instructions.

---

## Lab 6: Taints and Tolerations

### **Problem Statement**
Prevent pods from being scheduled onto certain nodes unless they explicitly tolerate the node’s taints. This is useful for isolating critical workloads or specialized hardware.

### **Challenges**
- Misconfiguration of taints or tolerations can leave nodes underutilized or cause pods to be unscheduled.
- Deciding which nodes to taint and which pods should tolerate requires careful planning.
- Balancing isolation with flexibility for workload placement.

### **Solution**
1. **Taint a Node**  
   Taint a node so that only pods with the proper toleration can run on it:
   ```bash
   kubectl taint nodes <node-name> dedicated=experimental:NoSchedule
   ```
2. **Create a Pod with Toleration**  
   Create a pod that tolerates the taint:
   ```yaml
   # toleration-pod.yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: toleration-pod
   spec:
     containers:
     - name: nginx
       image: nginx
     tolerations:
     - key: "dedicated"
       operator: "Equal"
       value: "experimental"
       effect: "NoSchedule"
   ```
3. **Verify Scheduling**  
   Apply the pod:
   ```bash
   kubectl apply -f toleration-pod.yaml
   kubectl get pod toleration-pod -o wide
   ```
   Confirm that the pod is scheduled on the tainted node (or at least only scheduled where allowed).

### **What We Learnt**
- Taints and tolerations are used to control pod placement by marking nodes as undesirable unless explicitly tolerated.
- They provide a robust mechanism to dedicate nodes to specific workloads.
- Correct use of these features enhances workload isolation and cluster reliability.

---

## Lab 7: Scheduler Plugins

### **Problem Statement**
Extend or modify the default scheduling behavior using scheduler plugins to meet custom requirements. How can you tweak or extend the scheduler logic?

### **Challenges**
- Scheduler plugins require understanding of the Kubernetes scheduling framework.
- Developing and testing plugins may involve complex debugging.
- Ensuring that custom plugins do not conflict with default behavior needs careful integration.

### **Solution**
1. **Investigate Scheduler Plugins**  
   Kubernetes 1.19+ supports scheduler framework plugins. Review the documentation on plugins and consider the types such as “PreFilter,” “Filter,” “Score,” etc.
2. **Simulate a Scheduler Plugin**  
   Use a sample plugin (or modify an existing open-source plugin). For example, a plugin that adds custom scoring might be implemented as illustrated in the [Kubernetes Scheduler Framework documentation](https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/).
3. **Deploy with a Custom Plugin**  
   Modify the scheduler configuration to include the custom plugin. For instance, update the Scheduler configuration file and pass it via the `--config` flag:
   ```yaml
   apiVersion: kubescheduler.config.k8s.io/v1beta2
   kind: KubeSchedulerConfiguration
   profiles:
   - schedulerName: default-scheduler
     plugins:
       score:
         enabled:
         - name: MyCustomPlugin
   ```
   Restart the scheduler to apply changes and monitor logs for plugin invocation.

### **What We Learnt**
- Scheduler plugins allow customization of scheduling behavior.
- The Kubernetes scheduler framework provides extension points for pre-filtering, filtering, and scoring.
- Custom plugins require careful integration and testing to align with production needs.

---

## Lab 8: Custom Scheduler

### **Problem Statement**
Some workloads need specialized scheduling logic that the default scheduler cannot meet. How do you deploy and use a custom scheduler alongside the default one?

### **Challenges**
- Running multiple schedulers in the same cluster may cause conflicts if not properly configured.
- Pods must specify which scheduler to use.
- Maintenance and debugging of a custom scheduler require additional effort.

### **Solution**
1. **Create a Custom Scheduler**  
   Write a custom scheduling program (for example, based on the Kubernetes scheduler framework). A simple version might just log pod details and assign nodes arbitrarily. Alternatively, use an open-source custom scheduler as a base.
2. **Deploy the Custom Scheduler**  
   Build a container image with your custom scheduler and deploy it as a Deployment:
   ```yaml
   # custom-scheduler-deployment.yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: custom-scheduler
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: custom-scheduler
     template:
       metadata:
         labels:
           app: custom-scheduler
       spec:
         containers:
         - name: scheduler
           image: <your-custom-scheduler-image>
           args:
           - --scheduler-name=custom-scheduler
   ```
3. **Schedule Pods with the Custom Scheduler**  
   Create a pod that specifies your custom scheduler:
   ```yaml
   # custom-scheduled-pod.yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: custom-scheduled-pod
   spec:
     schedulerName: custom-scheduler
     containers:
     - name: busybox
       image: busybox
       command: ["sleep", "3600"]
   ```
   Apply and verify:
   ```bash
   kubectl apply -f custom-scheduler-deployment.yaml
   kubectl apply -f custom-scheduled-pod.yaml
   kubectl get pod custom-scheduled-pod -o wide
   ```

### **What We Learnt**
- A custom scheduler can co-exist with the default scheduler if pods specify the appropriate scheduler name.
- Custom schedulers enable specialized logic for specific workloads.
- Deploying a custom scheduler requires careful integration, configuration, and monitoring.

---

# Final Takeaways

- **Understand the Scheduler Workflow:** The scheduling process heavily relies on filtering and scoring. Knowing how the scheduler works helps in writing effective scheduling constraints.  
- **Use Native Scheduling Tools:** Features like nodeSelector, affinities, and taints/tolerations provide powerful control over pod placement.  
- **Customize When Needed:** Scheduler plugins and custom schedulers offer ways to implement advanced or unique scheduling logic that the default scheduler cannot provide.  
- **Test and Monitor:** Always use logs, events, and pod describes to debug scheduling behavior and verify that pods are placed as intended.

These labs serve as a comprehensive guide to advanced Kubernetes scheduling techniques and how to leverage them for fine-grained control over your deployments. Happy scheduling!
# Notes to refer for Kubernetes

### K8s Architecture 

| Control-plane | Worker Node |
| --- | --- |
| Kube-api Server | Kubelet |
| Control-Manager | Kube-proxy |
| ETCD | Container-runtime|

### Difference between Docker & ContainerD.

Docker - It is full container platform that build images, manages containers, image storage, container runtime.

ContainerD - It is just a container runtime which is used in K8S cluster to manage container lifecycle.   
Workflow of containerD --    
  ` K8s --> CRI(container runtime interface) --> containerD ---> runC ---> Linux kernel`
CRI --> It is a standard API defined by k8s for different container runtime, so that k8s does not have to depend on a particular runtime.

ConatinerD --> It is container runtime daemon which responsibilty is to spin up conatainers & manage its lifeycle.

runC --> It is lower level OCI(Open Container Initiative) standard for how containers are created & run. It setup linux namepaces, cgroups(resources) , filesystems

Linux Kernel --> This is where the container really exists. It provide isolation(namespaces), resource limits(cgroups) & security (selinux/AppArmor)

### Production grade K8s cluster installion options on VM or BareMetal

1. Kubeadm
2. openshift
3. Kops
4. kubespray

### Directories containing config files & certificates for different components

1. /etc/kubernetes/
2. /var/lib/kubernetes/

### ETCD-

1. It is a key-value store.
2. kubectl exec etcd-master –n kube-system etcdctl get / --prefix –keys-only, ##Command to get etcd components details.
3. Etcd port - 2379(APISERVER <-> ETCD) , 2380(ETCD <-> ETCD in a cluster)

### Kube API-Server

1. It is reponsible for handling all the request to the K8s cluster     
2. Api server port 6443    
3. ps -aux | grep kube-apiserver ##command to view api server info       
It architecture for handling request   

    a. Authenticate user    
    b. validate request    
    c. retrieve data    
    d. update etcd    
    e. scheduler    
    f  kubelet  

### Kube Controller manager 

1. It runs various controllers which help in maintaining the desired state of controllers.     
Some controllers -   
a. Node controller - Handles node failures   
b. ReplicaSet/Deployment controller - Ensure correct pod replica   
c. Job/Cron Job Controller - Manages Batch workloads    
d. Endpoint Controller - Update Service endpoints     
2. Port - 10257
3. To enable a controller `-controllers=*,bootstrapsigner,`
4. To disable a controller `-controllers=-bootstrapsigner,-nodeipal`

##### Workflow of Controller Manager 
1. Watches API Server- to monitor K8s objects via api server
2. Detects Drift - Compares desired state(YAML specs) vs actual state(running cluster state)
3. Take action - If mismatch  found triggere corrective actions like create/delete pod, replace nodes etc    
4. Updates API server - Write changes back to api sever which than propagate to kubelet
5. Repeats continously 


### Kube Scheduler 

1. It decides where to schedules pod based on taint, tolerance, affinity, resource requirements.

### Kubelet

1. It sits on the worker nodes and register nodes, create pods & monitor node & pods     
Note:- Kubeadm does not deploy kubelet    
`wget https://storage.googleapis.com/kubernetes-release/release/v1.13.0/bin/linux/amd64/kubelet`  

### Kube-proxy 

1. It handles service networking- routes traffic to the correct pods
2. It monitor api server for service & endpoint changes and then update the network rules on iptables/IPVS.

## ReplicaSet-

1. It is the replacement for ReplicationController
2. It is the underlying layer(execution layer) which take care of execution of pod in case of deployments.
3. For scaling replicaset ` kubectl scale -–replicas=6 –f <file.yaml>` or `k scale --replicas=6 <replica-name>`

## Deployment 

1. Manages stateless application with scaling, rolling updates, rollbacks and self-healing     
Rollout Commands 
```
k rollout status
k rollout history 
k rollout undo OR  k rollout undo --revision=<revision-number>
```

## DaemonSets

1. It make sure a copy of the pod instance keep on running in every Node.

### Update Deployment strategies

`It is set by attribute strategyType`

1. Recreate - It will bring down all the pods and re-create new pod with desired changes. Require Downtime.
2. Rolling Update(Default)- It will bring few pods down based on rolling strategy and then re-create those pods with changes, once the newly created pod are up it will then update the other pods

## Namespaces

It provides logical isolation and organization for the set of resource for a particular application.  

### Network policy 
There are namespace policies which provide more control to the k8s namespace 
1. RBAC policies
2. Network policies
3. ResourceQuota
4. LimitRange - it limit min/max cpu & memory per container per pod

### DNS -
1. the DNS name for services and pod use to be in format `<<svc_name>>.<<namespace>>.svc.cluster.local` OR `<<svc_name>>.<<namespace>>.svc.<<domain>>.com`

### Commands

```
 kubectl config set-context --current --namespace=dev ##to set default namespace. 
 kubectl config view --minify | grep namespace: ##to validate
```

Imperative commands
```
k create <<object>>
k set <<field>>  #to update object
##Using set commands to modify objects before creation
kubectl create service clusterip my-svc --clusterip="None" -o yaml --dry-run=client | kubectl set selector --local -f - 'environment=qa' -o yaml | kubectl create -f -
```

## Service

It provides a stable network endpoints to access a dynamic set of pods.     
Service type:-  

1. ClusterIP - It is used when we only need the pod to communicate internally. In case of microservices in backend.
2. NodePort:- It exposes the service on each node ip + a fixed port. Used for testing
3. Load balancer :- It creates a cloud load balancer to route traffic to pods. It is used for production external access.
4. Headless Service :- No load balancing and it return directly POD's IP. Useful for statefulsets application(database)

## Scheduling 

1. No Scheduler --     
    No automatic node assignment to the POD.     
    Pod schedule by either using attribute `nodeName` in the pod yaml file or if we want to used a custom scheduler than `schedulerName`  

2. DaemonSet --    
   It makes sure that in each worked nodes the pod should be running.
   It is used to setup monitoring solution, logs viewer. In kubeadm setup kube proxy is deployed through daemonset    
   It uses Node affinity and default scheduler to schedule pods

```
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd-elasticsearch
  namespace: kube-system
  labels:
    k8s-app: fluentd-logging
spec:
  selector:
    matchLabels:
      name: fluentd-elasticsearch
  template:
    metadata:
      labels:
        name: fluentd-elasticsearch
    spec:
      containers:
      - name: fluentd-elasticsearch
        image: quay.io/fluentd_elasticsearch/fluentd:v5.0.1
```

Note :- we can use custome scheduler as well

### Node affinity 

Controls which nodes a pod can or prefers to run on, based on node labels.     
It is advanced replacement for nodeSelector

`k labels node <<nodename>> key=value`
`kubectl label <resource_type> <resource_name> <key>=<value>`

There are two option to attach pod to a particular node based on labels
1. NodeSelector(Simple exact match)
2. NodeAffinity (Advanced and flexible rules)

1. NodeSelector -   
in pod.yaml, add below attributes
```
spec:
  nodeSelector:
    key: value
```
Q) Can we use multiple labels in nodeselector? if yes, what will happen

A) Yes. In this case pod will be scheduled on node with both the labels otherwise it will be in pending state

2. NodeAffinity - 

Types of Nodeaffinity -
1. RequiredDuringSchedulingIgnoredDuringExecution- The pod will required the node to have matching labels then only will schedule the pod
```
affinity:
 nodeAffinity:
   requiredDuringSchedulingIgnoredDuringExecution:
     nodeSelectorTerms:
     - matchExpressions:
      - key: <label-key>
        operator: 
        values: 
        - <label-value>
```
2.  PreferredDuringSchedulingIgnoredDuringExecution- The pod will be preferred to schedule on the matching node but can be schedule elsewhere also.
```
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd      
      - weight: 4
        preference:
          matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd      
```
Note:
1. Higher the weight higher the preference    
2. operators in Node affinity     

| Operator | Meaning |
| --- | --- |
|  In | label value must match one of the given values |
| NotIN |  label value must not match one of the given values |
| Exists | label key must exists |
| DoesNotExist | label key must not exists |
| Gt | Label value must be greater than a number |
| Lt | Label value must be less than a number |


### Taints & Tolerance

1. It repels the pod which are not matching the taints on nodes.
2. Taints are applied on node `k taint node <node-name> key=value:effect`
3. Tolerations are applied on pods.
```
spec:
 tolerations:
  - key: "example-key"
    operator: "Exists"
    effect: "NoSchedule"
```

Different effects are -
1. NoSchedule :- It will allow only the new pods that are tolerating taints to schedule on the node. It doesnot effect the running pods on the node.
2. NoExecute:- It will effect the running pods in the node also to tolerate the taint otherwise they will be evicted.
3. PreferNoSchedule:- It is a softer version of the NoSchedule which will prefer to schedule only pods tolerating taints but it can schedule other pods as well

| Operator | Meaning |
| --- | --- |
| Equal | Key must match |
| Exists | Key must exist, value ignored |

```
tolerations:
- key: "key1"
  operator: "Equal"
  value: "value1"
  effect: "NoExecute"
  tolerationSeconds: 3600
```

tolerationSeconds- This is used with Noexecute, it provide a grace period after which the pod is eviceted after a taint noexecute is applied. After the tolerationSeconds all respective pod will be evicted.   

### Static Pods

1. This are created by kubelet.
2. Kubelet automatically scan the static pod directly `/etc/kubernetes/manifests` and schedule or applychanges on the static pod.
3. kubelet also created a mirror pod for the static pod on api server, so api server are aware of static pods but can't manage them.
4. we can view static pod conatiners using `crictl`

## Resource limits.

1. It is used to limit the resource utilize by the pods 
2. It can be set at both pod level & containers level
```
spec:
  resources:
   requests:
    cpu: 100m
    memory: 40M
   limts:
    cpu: 1000m
    memory: 80M
  containers:
   - name:
     image
    resources:
      requests:
        cpu: 100m
        memory: 40M
      limts:
        cpu: 1000m
        memory: 80M
```

## Priorityclass

1. It help to determine the priority of the pod , higher the number higher the priotity     
2. If no priority is zet, default priority is zero if no `globalDefault` attribute is set on any priorityClass   
4. value range --> -2,147,483,648 to 1,000,000,000    
3. `preemptionPolicy` -- It is used to define the behaviour of lower priority pod eviction. By default the preemptionPolicy is set to PreemptLowerPriority, which means that if a higher priority pod needs to scheduled on a node and there is a resource scarcity, it will evict the lower priority pods.         

It has two options-   
1. PreemptLowerPriority
2. Never 

```
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "This priority class should be used for XYZ service pods only."
preemptionPolicy: Never
``` 

### Admission Controller

A Kubernetes admission controller is a plugin that intercepts and processes requests to the Kubernetes API server after they are authenticated and authorized, but before the object is persisted to the etcd database.   
`Request--->Authenticate--->Authorization-->AdmissionController --->API-SERVER`
1. After a request is authenticate & authorize, If we needed to put a check on the request to meet some criteria like it should always pull images or to set a resource limit, we use admission controllers.   
    `kube-apiserver -h | grep --enable-admission-plugin   ##To view enable admmission controllers`  
2. It only apply to requests that create, delete, or modify objects.
3. There are two types of admission controllers --       
    1. Validating -- It only validate certain paremter or attribute like EventRateLimit.
    2. Mutating  --- It modifies the incoming request like DefaultTolerationSecond.
4. When an requesting is checking with admission controller first mutating will take place and then validating, if a request fails in any of the phase the request is rejected

## Network Policy

1. NetworkPolicies allow you to specify rules for traffic flow within your cluster, and also between Pods and the outside world.
2. Networkpolicies are implemented by the network plugin.`calico, cilium, weave-net, kube-router, antrea`

There are four kinds of selectors that can be specified in an ingress from section or egress to section:

podSelector: This selects particular Pods in the same namespace as the NetworkPolicy which should be allowed as ingress sources or egress destinations.

namespaceSelector: This selects particular namespaces for which all Pods should be allowed as ingress sources or egress destinations.

namespaceSelector and podSelector: A single to/from entry that specifies both namespaceSelector and podSelector selects particular Pods within particular namespaces. Be careful to use correct YAML syntax. 

```
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: test-network-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - ipBlock:
        cidr: 172.17.0.0/16
        except:
        - 172.17.1.0/24
    - namespaceSelector:
        matchLabels:
          project: myproject
    - podSelector:
        matchLabels:
          role: frontend
    ports:
    - protocol: TCP
      port: 6379
  egress:
  - to:
    - ipBlock:
        cidr: 10.0.0.0/24
    ports:
    - protocol: TCP
      port: 5978
```

```
The below rule will allow traffic only from pod with label role=client in the namespace with labels is user=slice. 
 ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          user: alice
      podSelector:
        matchLabels:
          role: client
```

ipBlock: This selects particular IP CIDR ranges to allow as ingress sources or egress destinations. These should be cluster-external IPs, since Pod IPs are ephemeral and unpredictable.








        















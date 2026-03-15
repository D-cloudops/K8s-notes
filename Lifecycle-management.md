# Notes to refer for Kubernetes

## Rolling Updates & Rollback

1. Rolling updates allow Deployments update to take place with zero downtime by incrementally updating Pods instances with new ones.     
we can update any attribute of deployments by `kube apply -f <filename.yaml>`     
commands for rolling update    
```
Kubectl rollout status deployment/<deplyment0name>
k rollout history deployment/<deplyment0name>
k rollout undo deployment/<deplyment0name>    #it will rollback to previous version
k rollout undo deployment/<deplyment0name> --to-revision=<no.> #to rollback to specific version
```
Note:-   
1. By default rolling update strategy make sure 75% of pod are up at anytime
2. We can define the rolling update strategy in the deployment defination
```
spec:
  strategy:
    type: RollingUpdate
    maxUnavailable: <<fixed number or percentage>>  #Defines the max pod to be unavailable.
    maxSurge: <<fixednumberor percentage>>  #Define the max total pod at any point in time.
```
## Command & Argument

1. K8s let us fully replace the container startup command using command & argument.
2. Command overrides the entrypoint and argument overrides the CMD
```
spec:
 containers:
  - name:
    image:
    command: ['sleep']   #replace the entrypoint of dockerfile
    args: ['60']   # replace the /cmd in dockerfile.
```

## Environment Variables

1. To set env variable for the container
2. It can be set with two attribute `env` or `envFrom`.
3. In case of envFrom, it can take data from configMaps or secrets
```
spec:
 conatiners:
 - name:
   image:
   env: 
   - name: <env_name>
     value: <env_value>
   envFrom:
   - name: <env_name>
     secreKeyRef:
       name: <secret_key_name>
       key: <key_name>
   - name: <env_name>
     configMapKeyRef:
       name: <configMap>
       key: <key_name>
```
## ConfigMap

1. It is used to store configuration for other objects to use also it can be used to store environment variables

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: 
data:
  <key1>: ""
  <key2>: ""
  game.properties: |
    values
    values
```

## Secrets

1. It is used to store sensitive data used by other objects
2. It has data or stringdata -- For using data the secrets values must be base4 encoded, while with stringdata we can use direct strings    

Types of secrets.
| Type | Description |
| --- | --- |
| opaque/generic | User-defined data |
| kubernets.io/dockercfg | registry auth credentials for pulling private images |
| kubernete.io/basic-auth | credentials for basic authentication have two keys, username & password|
| kubernetes.io/ssh-auth | stores ssh private key |
| kubernetes.io/tls | stores tls.cert & tls.key |

## InitContainers

1. These are containers that need to be runned & successfully runned before the app containers in a POD starts
2. If there are multiple init containers, the POD will execute the containers one by one in sequence and once all init containers ran then only it starts the app containers, and if any init containers failes, it will restart the conatiners based on `restartPolicy`.
```
spec:
  containers:
  - name: myapp-container
    image: busybox:1.28
    command: ['sh', '-c', 'echo The app is running! && sleep 3600']
  initContainers:
  - name: init-myservice
    image: busybox:1.28
    command: ['sh', '-c', "until nslookup myservice.$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace).svc.cluster.local; do echo waiting for myservice; sleep 2; done"]
  - name: init-mydb
    image: busybox:1.28
    command: ['sh', '-c', "until nslookup mydb.$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace).svc.cluster.local; do echo waiting for mydb; sleep 2; done"]
```

## SideCar Containers

1. It is a special type of init containers, which continue to runs alongside of application containers.
2. It support readiness probe. and it has `restartPolicy: Always`
```
spec:
      containers:
        - name: myapp
          image: alpine:latest
          command: ['sh', '-c', 'while true; do echo "logging" >> /opt/logs.txt; sleep 1; done']
          volumeMounts:
            - name: data
              mountPath: /opt
      initContainers:
        - name: logshipper
          image: alpine:latest
          restartPolicy: Always
          command: ['sh', '-c', 'tail -F /opt/logs.txt']
          volumeMounts:
            - name: data
              mountPath: /opt
      volumes:
        - name: data
          emptyDir: {}
```

## HPA (Horizontal pod autoscaler)

1. To scale pods horizontally automatically 
2. It required the resources request to be set 

Desired Replica = current replic x (current metric value/desired metric value)    

Imperative command to create autoscale -
`kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10`

```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

## VPA - Vertical Pod Autoscaler

1. It automatically vertically scale.
2. VPA is defined as CRD in K8s`k apply -f respectiverealeaselink` unlike HPA, which is part of core k8s API.
3. It has below three components -     
  a. Recommender - Which analyze the resource usage and recommend new resource requests   
  b. Updater -- Pod resource requests either by evicting Pods or modifying them in place.  
  c. VPC admission controller webhook - It applies resource recommendation to new or re-created pods.   

```
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: my-app
  updatePolicy:
    updateMode: "Recreate"
  resourcePolicy:
    containerPolicies:
    - containerName: "application"
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 2
        memory: 2Gi
      controlledResources:
      - cpu
      - memory
      controlledValues: RequestsAndLimits
```

There are different Update Mode:-
1. OFF - In this mode the VPA still recommends but the recommendation is not applied.
2. Initial - In this it only sets the request resource when pod is created, it does not affect the already running pod.   
3. Recreate -  VPA actively manages Pod resources by evicting Pods when their current resource requests differ significantly from recommendations. 
4. InPlaceOrRecreate - VPA attempts to update Pod resource requests and limits without restarting the Pod when possible. However, if in-place updates cannot be performed for a particular resource change, VPA falls back to evicting the Pod (similar to Recreate mode) and allowing the workload controller to create a replacement Pod with updated resources.

controlledValues have below options -
1. RequestsAndLimits - VPA sets both requests and limits. This is default mode
2. Requests - VPA only sets requests, leaving limits unchanged. Limits are respected and can still trigger throttling or out-of-memory kills if usage exceeds them.

## Cluster Maintenance 

### Upgrade or apply a patch on one node.

1. To do any maintenance activity on any node we particular have to first move the pods on node to other node by below commands
```
k drain <node_name> #drains the node and evict the pod in it & recreate on anothernodes.
k corndon <node_name> #make node unschedulable
k uncordon <node_name> #make node schedulable
```

### upgrade Cluster --

If using kubeadm
1. Change the community-owned package repositories (pkgs.k8s.io) to the minor release to update.   
```
/etc/apt/sources.list.d/kubernetes.list ##Debian/ubuntu 
/etc/yum.repos.d/kubernetes.repo    ##RHEL/CENTOS
```

2. Ugrading master node -- first upgrade the kubeadm 
```
sudo apt update
sudo apt-cache madison kubeadm
sudo apt-mark unhold kubeadm && \
sudo apt-get update && sudo apt-get install -y kubeadm='1.xx.x-xxx' && \
sudo apt-mark hold kubeadm
kubeadm version   ##verify version
kubeadm upgrade plan ##Verify the upgrade plan
kubeadm upgrade apply 1.xx.x   ##apply the upgrade
```

3. For other control node, repeat step 2 only with below change
```
sudo kubeadm upgrade node
instead 
kubeadm upgrade apply
```

4. Drain the node `k drain node --ignore-daemonsets && k cordon node`
5. Upgrade the kubelet & kubectl  
```
sudo apt-mark unhold kubelet kubectl && \
sudo apt-get update && sudo apt-get install -y kubelet='1.35.x-*' kubectl='1.35.x-*' && \
sudo apt-mark hold kubelet kubectl

sudo systemctl daemon-reload
sudo systemctl restart kubelet

k uncordon node
```

6. login to worker node & repeat steps 3 to 4. 







# Notes to refer for Kubernetes

## Types of volumes

### Cloud storage volumes - 

1. AWS EBS -- ebs.csi.aws.com
2. Azure disk - disk.csi.azure.com
3. Azure File - file.csi.azure.com

### configmap as volume -

```
spec:
  containers:
    - name: test
      image: busybox:1.28
      command: ['sh', '-c', 'echo "The app is running!" && tail -f /dev/null']
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
  volumes:
    - name: config-vol
      configMap:
        name: log-config
        items:
          - key: log_level
            path: log_level.conf
```

### emptyDir

The volume is created when the pod is initialized.   
Note:- When a Pod is removed from a node for any reason, the data in the emptyDir is deleted permanently.      
emptyDir volumes are stored on whatever medium that backs the node such as disk, SSD, or network storage, depending on your environment.      


```
spec:
  containers:
  - image: registry.k8s.io/test-webserver
    name: test-container
    volumeMounts:
    - mountPath: /cache
      name: cache-volume
  volumes:
  - name: cache-volume
    emptyDir:
      sizeLimit: 500Mi   #it not set memory-backed volumes are sized to node allocatable memory
      medium: memory #to use tmpfs for memory
```


## hostpath 

It mounts the file or directory on the node to the container path

```
  volumes:
  - name: example-volume
    # mount /data/foo, but only if that directory already exists
    hostPath:
      path: /data/foo # directory location on host
      type: Directory # this field is optional
```

Other options for type -

| Type | Description |
| --- | --- |
| Directory | A directory must exist at the given path |
| DirectoryOrCreate | If not, empty directory will be created, with permission set to 0755 |
| File | file  must exist at the given path |
| FileOrCreate | If not, empty directory will be created, with permission set to 0655 |
| CharDevice | (Linux nodes only) A character device must exist at the given path. |
| BlockDevice | (Linux nodes only) A block device must exist at the given path. | 

## image 

IT represents an OCI object (a container image or artifact) which is available on the kubelet's host machine.

```
 volumes:
  - name: volume
    image:
      reference: quay.io/crio/artifact:v2
      pullPolicy: IfNotPresent
```
Different PullPolicy 

1. Never - Never pull image and local for image artifact on local
2. Always - Always pull image
2. IfNotPresent - Pull image if not present on local

## NFS 

Using NFS  as volume 

```
spec:
  containers:
  - image: registry.k8s.io/test-webserver
    name: test-container
    volumeMounts:
    - mountPath: /my-nfs-data
      name: test-volume
  volumes:
  - name: test-volume
    nfs:
      server: my-nfs-server.example.com
      path: /my-nfs-volume
      readOnly: true
```


## Persistent Volume & Persistent Volume claims

Persistent Volume - It is a volume that is provisioned by the administrator or automatically by an storage class which has its life independent of the life of the POD.

PVC's - It is a request for a storage by a user.

PV provisioned by two methods -:
1. Static - In which a administrator provisioned an PV that carry the details of actual storage to be claim by PVC's
2. Dynamic -- When the PVC claims a storage which is not fulfilled by the PV then cluster create PV for that PVC with the use storageClass.   
```
Note -  
Needs to enable the DefaultStorageClass admission controller on the API server for Dynamic   
Both PV & PVC delete request will not be completed unless and until they are not claimed by any resource   
Volumes that were dynamically provisioned inherit the reclaim policy of their StorageClass, which defaults to Delete
```

### Reclaim Policy -

1. Retain - If the pvc is deleted, the PV will be in release state but still it will not be available to claim because it will hold the data.
2. Delete - If the PVC is deleted, PVC & its storage assets is also deleted.

### Reserve a pv for a particular pvc binding

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: foo-pv
spec:
  storageClassName: ""  #
  claimRef:
    name: foo-pvc
    namespace: foo

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: foo-pvc
  namespace: foo
spec:
  storageClassName: "" # Empty string must be explicitly set otherwise default StorageClass will be set
  volumeName: foo-pv
```

Q) Is it possible to extend the physical volume claim ?    

A) Yes, It is possible only if the storage class for the respective volumes is allowing extension with attribute `allowVolumeExpansion: true`   
```
Note:- 
If we edit an increase the size of PVC it will automatically increase the PV to satisfy the need, it will not create a VPC. 
Kubernetes does not support shrinking a PVC to less than its current size.
``` 

### Access modes of PV & PVC

1. ReadWriteOnce -- It allow the PVC to be mounted with read write access only on one node. and all the pods in that node can access it.
2. ReadOnlyMany --  Mounted as read only on many nodes.  
3. ReadWriteMany -- mounted with read write access on many nodes   
4. ReadWriteOncePod -- Mounted with read write only on one POD.


### Storage Class

It is used to dynamically provision PV based on PVC.    
Each storage class has the below fields --    
1. Provisioner -- what volume plugin to use while creating volume - AWS, AZURE, Local etc.  
2. Parameters -- This are specific to the provisioners, like EBS TYPE in AWS.
3. reclaimPolicy -- Option available Same as PV -  Retain or Delete


```
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: low-latency
  annotations:
    storageclass.kubernetes.io/is-default-class: "false"
provisioner: csi-driver.example-vendor.example
reclaimPolicy: Retain # default value is Delete
allowVolumeExpansion: true
mountOptions:
  - discard # this might enable UNMAP / TRIM at the block storage layer
volumeBindingMode: WaitForFirstConsumer    ### Wait till the PVC is claimed to provision an PV    
                                            ## Immediate - as the name.
parameters:
  guaranteedReadWriteLatency: "true" # provider-specific
```

## Networking 

### Switch -- 

1. It is a device which work on layer 2(Data link layer) that connect to multiple device in LAN and which forward a traffic to destination addresses and port of intended device.
2. Switching is process to receive data on one port and forwarding it to the correct port based on destination MAC addresses.  
3. It maintain a MAC address table and learn automatically when devices send traffic.
4. It happens with a same network 

### Routing 

1. It is a process of forwarding packets from one network to another network using IP addresses.  
2. Works at layer 3(Network layer)
3. The device that connect the multiple networks is router.

### Gateway-

1. It is a device which is used to connect two different networks.
2. Default gateway is the IP addrees where traffic is sent when the destination is outside the default network.  

### Networking steps for an pod/containers in a server

1. Create a network namespace.
2. create a virtual ethernet cable
3. Attach it to the namespace.
4. Attach other end veth to a bridge network 
5. Assign IP address 
6. enable NAT 

Combining the above steps createed a bridge program that does all these things, when docker or rkt need to provision a container network.

The set of standard to make sure ever program follow the exact protocol when solving network program is called CNI (Custom Network Interface)     
CNI define how network plugins should be developed and how Container runtime will envoke them.

How does K8s Works ?  
 The K8S create containers with a none network and then the network plugins to take care of rest of the task.  

### POD Networking --

K8s Expectation is we drive a solution that each pod created on all nodes should have an IP address assigned to it and each pod should be able to communicate with each other.

This is taken care by various CNI options.


### setting upi CNI.

1. All network pluging are installed in dir /opt/cni/bin
2. Which plugin to use Container runtime found it in /etc/cni/net.d

We have to manually deploy the network pluging like weave on the cluster.

### Weave Pluging --

1. It deploys a weave agent on each node and it create it own bridge network. and take care of network of pods.
2. whenever a POD send a packet it reach to the weave agent and then it take cares of rest.
3. If the packet need to go to the pod in different node it encapsulate the packets and then send it to the agent  on another node, the other agent decapsulate it and then send it to the particular POD.

### Service Networking.

1. It is taken care by Kube-proxy.   
2. Service is not create on node level, it is created on Cluster level it is just a virtual object.   
3. The IP addreeses assigned to a service through a kube-api-server which has a flag in its configuration as --service-cluster-ip-range.    
4. Once an IP is assigned kube-proxy updated the forwarding rule for the respective IP & PORT to the POD IP in the IPtable/userspace/ipvs
5. these option are set in kube proxy with flag --proxy-mode


### DNS

1. Default kubernets DNS component is kube-dns.    
2. Whenever a service is created Kube DNS createa an entry in zone file. 
3. DNS enrty for POD's are not enabled by default but we can enable it as well.

| name | namespace | type | root domain | IP address |
| --- | --- | --- | --- | --- |
| service| app | svc | cluster.local| 10.244.23.15 |
| 19-144-24-36 | app | pod | cluster.local | 19.144.24.36 |   

### Core DNS -

1. It is the internal DNS service for the cluster. It is responsible for resolving service names to IP's.    
2. It run as an Deployment under the kube-system namespaces & exposed via clusterIP service.   
3. It is by default added into POD's /etc/resolv.conf file.   
4. It uses a core dns config file /etc/coredns/, this corefile is also passed to the POD using a configmap 
5. Core DNS is accessible by pod through kube-dns service  
```
.:53 {
    errors
    log
    health
    rewrite name foo.example.com foo.default.svc.cluster.local
    kubernetes cluster.local 10.0.0.0/24
    forward . /etc/resolv.conf
    cache 30
}
```


### Ingress 

1. It is a controller to direct traffic to different path and handle ssl certificates.
2. This controllers are deployed as deployment in cluster
Different ingress controllers (Ingress controllers are not built in, we need to deploy)  
a. GCP HTTPS LOAD Balancer GCE   
b. Nginx   
c. HAPROXY    
3. Ingress controllers are also deployed as an deployment 
4. 

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-ingress
  annotations:
    kubernetes.io/ingress.class: nginx # Optional, depends on configuration
spec:
  ingressClassName: nginx # Ensures this Ingress is managed by the NGINX controller
  rules:
  - host: "myapp.example.com"
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-service # Name of your target service
            port:
              number: 80 # Port of your target service
```
pathType in ingress -
1. ImplementationSpecific: With this path type, matching is up to the IngressClass. Implementations can treat this as a separate pathType or treat it identically to Prefix or Exact path types.
2. Exact: Matches the URL path exactly and with case sensitivity.
3. Prefix: Matches based on a URL path prefix split by /

### Ingress class -   

Ingress class reference to an IngressClass resource that contains additional configuration including the name of the controller that should implement the class.

```
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: external-lb
spec:
  controller: example.com/ingress-controller
  parameters:
    apiGroup: k8s.example.com
    kind: IngressParameters
    name: external-lb
    scope: Cluster   #the ingress class scope can be cluster wide or namespace specific
```

### HTTPS ingress resource 

Create a tls secret for certificate and key 
```
apiVersion: v1
kind: Secret
metadata:
  name: testsecret-tls
  namespace: default
data:
  tls.crt: base64 encoded cert
  tls.key: base64 encoded key
type: kubernetes.io/tls
```

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-example-ingress
spec:
  tls:
  - hosts:
      - https-example.foo.com
    secretName: testsecret-tls
  rules:
  - host: https-example.foo.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service1
            port:
              number: 80
```

## Gateway API - 

Ingress limitation --> 
1. It does not support multi tenancy means if is managing two hostpath maintained by different teams.
2. Ingress resource only support http, https & host, path based routing, some of the additional features like tcp, udp routing, rate limiting is passed by ingress controllers with annotations

Gateay API works on layer 4 & layer 7. It has below objects
1. GatewayClass - Which define the infrastructure provider like nginx
2. Gateway -  Cluster providers then deploy gateway which instance of gateway class
3. HTTPROute,TCPROUTE, GCPROUTE- Created by application developer


Note:- We need a gateway controller also to provision gatewayclass

```
# gatewayclass.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: example-gateway-class
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: example-gateway
  namespace: example-namespace
spec:
  gatewayClassName: example-gateway-class
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    hostname: "www.example.com"
    allowedRoutes:
      namespaces:
        from: Same
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: example-httproute
spec:
  parentRefs:
  - name: example-gateway
  hostnames:
  - "www.example.com"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /login
    backendRefs:
    - name: example-svc
      port: 8080
```




# Notes on K8s

## First level of security 

We have to check who can authenticate kube api server & what are authorization it has.

Authentication   
1. Static token file
2. TLS certificate
3. External Auth providers - LDAP   
4. Service Accounts -- For other applications

Authorization 
1. RBAC -- role based access control
2. ABAC -- attribute based access control
3. Node Authorization
4. Webhook mode  


## Users in Api server.

All users are authenticated in api servers using static token file(Not recommended), TLS or third party auth providers like Kerbos, LDAP

## TLS in K8s 

Server certificates in K8S   
1. Kubeapi server
2. etcd sertver
3. Kubelet

Client certificates in k8s  
1. Admin/user
2. scheduler
3. kube-controller manager
4. Kube-proxy 


## Generate Certificate 

### CA certificate 

1. private key `openssl genrsa -out ca.key 2048`
2. CSR(certificate signing request) Request `openssl req -new -key ca.key -subj "/CN=KUBERNETES-CA" -out ca.csr` 
3. Signing the CSR `openssl x509 -req -in ca.csr -signkey ca.key -out ca.crt`

### Client Certificate

A. Admin User    

1. private key `openssl genrsa -out admin.key 2048`
2. CSR(certificate signing request) Request `openssl req -new -key admin.key -subj "/CN=kube-admin/OU=system-masters" -out admin.csr`   ## /OU is added for group attribute of user to differentiate admin user with normal users
3. Signing the CSR `openssl x509 -req -in admin.csr -CA ca.crt -CAkey ca.key -out admin.crt`

![Certificate_connection](certificate_connections.png)


### Certificate API (CA)

k8s has a built in certificate API that generate the certificate and rotate the certificate   
When a user generate a CSR it is send the request through an API and generate certificateSigningRequest object, which can be viewed by admin and approve 

Steps to generate a CSR object 
1. Generate a new public key 
2. Generate a CSR (openssl)
3. Send the CSR to the admin and he will create a certificateSigningRequest object YAML.
4. K get csr
5. k certificate approve csr
6. K get csr csr_name -o yaml ##to get certificate

Note:-- All certificate related operation done by controller manager - CSR signing, CSR approving

### Kubeconfig

It is a file that has the info of cluster, certificate, key and ca certificate.  
Whenever we apply k get pod, it get server and auth details from the kubeconfig file which is mainly stores under .kube/ under user home directory

Kubeconfig has below infos.
1. Clusters - It define the clusters available like, production, staging
2. contexts - It joins the users & cluster by defining which user can access which cluster
3. Users - It contains user details like, certificate, key, ca files

Note-: It does not create any new users, it just uses the existing users & its privilages to access a definite clusters

```
apiVersion: v1
kind: Config
current-context: dev-user@dev-cluster # Specifies the active context
contexts:
- name: dev-user@dev-cluster
  context:
    cluster: dev-cluster
    user: dev-user
    namespace: development    ##to specify a particular namespace in a cluster
- name: prod-admin@prod-cluster
  context:
    cluster: prod-cluster
    user: prod-admin
    namespace: production
clusters:
- name: dev-cluster
  cluster:
    certificate-authority-data: LS0SDS1...S0tCg== # Base64 encoded CA data
    server: https://dev-cluster-api.example.com:6443
- name: prod-cluster
  cluster:
    certificate-authority: certificate-location
    server: https://prod-cluster-api.example.com:6443
users:
- name: dev-user
  user:
    token: ABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890 # Authentication token
- name: prod-admin
  user:
    client-certificate-data: LS0SDS1...S0tCg== # Base64 encoded client cert
    client-key-data: LS0SDS1...S0tCg==         # Base64 encoded client key
```

Commands
```
K config view ## to view config file details
k config view -kubeconfig=<custom-config-location>
k config use-context prod-admin@prod-cluster ##change context of cluster
```


## API Groups 

The API in k8s is grouped into categories like version, /api, /metrics, /logs. etc

core API -- Where the core k8s components are groupes like namespaces, secrets, pods, event, bindings etc   

Named group API -- All the new API will come under this. It is more organized

/apps--> /v1
1. Deployments
2. replicasets
3. statefulsets

/storage.k8s.io

/networking.k8s.io --> v1 
1. networkpolicy

##to get api groups in cluster  `curl https://localhost:6443 -k`
##to get resource under a api group `curl https://localhost:6443/apis -k | grep name`


## Authorization

Different authorization mechanism   

1. Node authorizor -- It handles only node requests. It provide access to specific defined system groups for example kubelet when trying to access api server it needs to read the cluster info and also write about the node/pod status. it is why it is given name system:node:node01 in certificate so it added to node group.

2. ABAC -- Attribute based access control. in this we create a json file which has user & group with the desired access. Not recommended

3. RBAC - role based access control, In this we create a role and assign the role to specific user or group

4. Webhook - if we wanted to manage authorization externally for example by Open Policy Agent

5. AlwayAllow -- It always allow all requests without any authorization checks 

6. AlwaysDeny -- It alwasys deny all request 

Note:- Authorization mode is set in kube-apiserver config file `--authorization-mode=AlwaysAllow(default)`

## RBAC 

Role - Define the permission

```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader-role
rules:
- apiGroups: [""] # "" indicates the core API group
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
  resourceNames: ["blue", "orange"] #Not mandatory
```

RoleBinding - To link a role to users
```
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: default
subjects:
- kind: ServiceAccount
  name: pod-reader-sa
  namespace: default
roleRef:
  kind: Role
  name: pod-reader-role
  apiGroup: rbac.authorization.k8s.io
```

### Checking Access 

`k auth can-i create deploymenrts --as <user-name> --namespace <name>`

Note:- Roles & rolebindings are namespaced means created within a namespace    

Cluster Scoped objects - Nodes, PV, CSR, Namespace    

Command to view namespaced & cluster scoped objects
```
K api-resources --namespaced=true
k api-resources --namespaced=false
```

ClusterRole & ClusterRole Bindings
```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  # "namespace" is omitted since ClusterRoles are not namespaced
  name: secret-reader
rules:
- apiGroups: [""] # "" indicates the core API group
  resources: ["secrets"]
  verbs: ["get", "watch", "list"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-admin-role-binding
subjects:
- kind: User
  name: cluster-admin # Name is case sensitive
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```

## Service Account 

1. It is used by application/machine to access the k8s cluster like prometheus, Jenkins
2. By default k8s create a default service account - `k get serviceAccount`
3. By default all pod created are added to this default service account.
4. Service account is mounted in a pod as a projected volume(Dynamic directory) at location /var/run/secrets/kuberneters.io/serviceaccount.
5. Service account authenticate using Token, K8s temporarily create a token and keep it in mount directory in POD. We can also create a token for a service account `k create token <serviceaccount> --duration 2h`    
6. To disable auto inject token `automountServiceAccountToken: true` it can be done both at SA or pod and deployment
7. The custom token is not stored anywhere and it is default valid for one hour

### Service account with projected volume for token 

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      serviceAccountName: default # or a specific ServiceAccount name
      automountServiceAccountToken: true # This can be set to true or omitted (as it defaults to true in newer k8s versions)
      containers:
      - name: container-test
        image: busybox:1.28
        command: ["sleep", "3600"]
        volumeMounts:
        - name: token-vol
          mountPath: "/service-account"
          readOnly: true # Ensures the token file cannot be modified
      volumes:
      - name: token-vol
        projected:
          sources:
          - serviceAccountToken:
              audience: api # The intended recipient of the token (optional, defaults to the API server identifier)
              expirationSeconds: 3600 # Token validity duration (optional, defaults to 1 hour, min 10 mins)
              path: token # Relative path to the mount point of the projected volume
```


## Image Security 

Naming convention -  `image: registry/user/Account/image/repositry`    
`image: docker.io/library/nginx`   

Case of Private repositry -   
1. We create docker-registry secret and pass it to the POD yaml

```
kubectl create secret docker-registry my-registry-secret \
  --docker-server=<DOCKER_REGISTRY_SERVER> \
  --docker-username=<DOCKER_USER> \
  --docker-password=<DOCKER_PASSWORD> \
  --docker-email=<DOCKER_EMAIL> \
  --dry-run=client -o yaml > docker-secret.yaml

---
apiVersion: v1
kind: Pod
metadata:
  name: private-reg-pod
spec:
  containers:
  - name: private-reg-container
    image: <your-private-image-path> # e.g., ://your.private.registry.com
  imagePullSecrets:
  - name: my-registry-secret
```

### Security Context 

It include which user to run our pod or container as and what are the linux capabilities to include 
```
apiVersion: v1
kind: Pod
metadata:
  name: security-context-demo
spec:
  securityContext: # Pod-level
    runAsUser: 1000
    runAsNonRoot: true
  containers:
    - name: sec-ctx-demo
      image: busybox:1.28
      securityContext: # Container-level
        allowPrivilegeEscalation: false #
        readOnlyRootFilesystem: true #
        capabilities:
          drop: ["ALL"] #
          add: 
          - sys_time
          - chown
```
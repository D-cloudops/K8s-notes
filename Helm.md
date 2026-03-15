# Notes for Helm

Helm is like package manager for k8s which help us to install, upgrade or uninstall our application 

## Installing helm

Refer Documentation according to system 

## Helm chart

It is a package collection of k8s YAM manifests used to deploy an application 

Chart struture --
1. chart.yaml
2. values.yaml
3. templates/
a. deploy.yaml   
b. service.yaml   
c. ingress.yaml   
4. charts/

Notes:-  
1. Whenever helm install an application it creates a release, and a release can have multiple revision, different state of application.
2. Helm stores the info of metadata of release in our k8s cluster as a secret.
3.  Public repo for helm charts - articalhub.io        

Install an app 
`helm install release-name chart-name` 

charts --

```
apiVersion: v2 # The chart API version (required) for helm 3 charts
name: mychart # The name of the chart (required)
description: A Helm chart for Kubernetes testing
type: application # The type of the chart (e.g., application or library)
version: 0.1.0 # The version of the chart (required, follows SemVer 2)
appVersion: "1.16.0" # The version of the application being deployed
# Optional fields:
# kubeVersion: A SemVer range of compatible Kubernetes versions
# keywords:
#   - list
#   - of
#   - keywords
dependencies:
 - condition: mariadb.enabled
   name: mariadb
   repository: 
   version:
``` 

## Commands

To search a chart -   
```
helm search hub wordpress ## to search in artifacthub.io or own hub instance
helm search repo keyword ## search repositry for keywords in chart
```

Deploying application 

1. Add repo `helm add repo <name> <url_of_repo>`
2. Deploy `helm install <release_name> <repo>`

Note:- when a chart is deployed it is deployed as an release

3. To list release `helm list `
4. to uninstall `helm uninstall <release_name>`
5. To list repo `helm repo list`
6. to update repo `helm update repo`
7. `helm install --set param_name=value  <release_name> <repo>` ## to set paramter value from CLI OR ` helm install --values custom-values.yaml  <release_name> <repo>` for taking from a particular file
8. For upgrade `helm upgrade <release-name>  <repo>`
9. Details of revision `helm history <release-name>`
10. For rollback `helm rollback <release-name> <revision-number>`
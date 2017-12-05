## Installation and configuration
Enable AKS preview for your Azure subscription :

    $ az provider register -n Microsoft.ContainerService

## Build and run
Create a resource group :

    $ az group create --name tomcatResourceGroup --location westeurope

Create and run a cluster :

    $  az aks create --resource-group tomcatResourceGroup --name tomcatCluster --generate-ssh-keys --agent-count 1

Build the docker image :

    $ docker build . --tag tomcatinthecloud.azurecr.io/samples/tomcatinthecloud

Push the image :

    $ docker push tomcatinthecloud.azurecr.io/samples/tomcatinthecloud

Run it :

    $ kubectl run tomcat-azure-1 --image=tomcatinthecloud.azurecr.io/samples/tomcatinthecloud --port=8080

Scale to 3 replicas :

    $ kubectl scale deployment tomcat-azure-1 --replicas=3

Expose on port 80 :

    $ kubectl expose deployment tomcat-azure-1 --type=LoadBalancer --port 80 --target-port 8080

## References
* Deploy an Azure Container Service (AKS) cluster                              
https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough
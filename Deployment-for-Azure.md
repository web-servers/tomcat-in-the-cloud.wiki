## Installation of the Azure CLI (Rhel, Cent OS, Feodra)
Import the Microsoft repository key

    $ sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc

Create local `azure-cli` repository information

    $ sudo sh -c 'echo -e "[azure-cli]\nname=Azure CLI\nbaseurl=https://packages.microsoft.com/yumrepos/azure-cli\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/azure-cli.repo'

Install with the `yum install` command

    $ sudo yum install azure-cli

## Configuration
Enable AKS preview for your Azure subscription :

    $ az provider register -n Microsoft.ContainerService

## Build and run
Create a resource group :

    $ az group create --name tomcatResourceGroup --location westeurope

Create and run a cluster :

    $  az aks create --resource-group tomcatResourceGroup --name tomcatCluster --generate-ssh-keys

Build the docker image (the war file must be located at the root of the repo) :

    $ docker build --build-arg war=<war file> --build-arg registry_id=default --tag <azure-account>.azurecr.io/samples/tomcatinthecloud .

Push the image :

    $ docker push <azure-account>.azurecr.io/samples/tomcatinthecloud

Configure local kube config :

    $ az aks get-credentials --resource-group tomcatResourceGroup --name tomcatCluster

Run it :

    $ kubectl run tomcat-azure-1 --image=<azure-account>.azurecr.io/samples/tomcatinthecloud --port=8080

Scale to 3 replicas :

    $ kubectl scale deployment tomcat-azure-1 --replicas=3

Expose on port 80 :

    $ kubectl expose deployment tomcat-azure-1 --type=LoadBalancer --port 80 --target-port 8080

## References
* Install Azure CLI 2.0 with yum                              
https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-yum?view=azure-cli-latest
* Deploy an Azure Container Service (AKS) cluster                              
https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough
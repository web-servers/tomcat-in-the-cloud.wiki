## Enable Kubernetes Engine API
1. Visit the [Kubernetes Engine page](https://console.cloud.google.com/projectselector/kubernetes) in the Google Cloud Platform Console.
2. Create or select a project.
3. Wait for the API and related services to be enabled. This can take several minutes.
4. [Enable billing](https://cloud.google.com/billing/docs/how-to/modify-project?visit_id=1-636474745958210931-1883118929&rd=1#enable-billing) for your project.
5. Connect to your cluster : `$ gcloud container clusters get-credentials [clusterName] --zone [zone] --project [project_id]`

## Install and initialize the Google Cloud SDK
Run the following script to install the Google Cloud SDK :

    # Update YUM with Cloud SDK repo information:
    sudo tee -a /etc/yum.repos.d/google-cloud-sdk.repo << EOM
    [google-cloud-sdk]
    name=Google Cloud SDK
    baseurl=https://packages.cloud.google.com/yum/repos/cloud-sdk-el7-x86_64
    enabled=1
    gpgcheck=1
    repo_gpgcheck=1
    gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg
           https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
    EOM
    
    # The indentation for the 2nd line of gpgkey is important.
    
    # Install the Cloud SDK
    yum install google-cloud-sdk

To initialize _gcloud_, run command bellow and follow the instruction on screen :
    
    $ gcloud init

Set a PROJECT_ID environment variable :

    $ export PROJECT_ID="$(gcloud config get-value project -q)"

## Deploy to Google Compute Engine
Build the docker image :

    $ docker build -t gcr.io/${PROJECT_ID}/tomcat-in-the-cloud:v1 .

Push the image to the Container Registry :

    $ gcloud docker -- push gcr.io/tomcat-in-the-cloud/tomcat-in-the-cloud:v1

Create a Kubernetes Container Cluster :

    $ gcloud container clusters create tomcat-cluster --num-nodes=3

> Note: If you are using an existing Kubernetes Engine cluster or if you have created a cluster through Google Cloud Platform Console, you need to run the following command to retrieve cluster credentials and configure kubectl command-line tool with them:
> `$ gcloud container clusters get-credentials [cluster_name]`
> If you have already created a cluster with the command listed above, this step is not necessary.

Deploy application, listening on port 8080 :

    $ kubectl run tomcat-web --image=gcr.io/${PROJECT_ID}/tomcat-in-the-cloud:v1 --port 8080

Expose webapp on the internet (port 80) :

    $ kubectl expose deployment tomcat-web --type=LoadBalancer --port 80 --target-port 8080

Get application external IP :

    $ kubectl get service

Scale to 3 replicas :

    $ kubectl scale deployment tomcat-web --replicas=3

## References
* Quickstart for Red Hat and Centos               
https://cloud.google.com/sdk/docs/quickstart-redhat-centos
* Deploying a containerized web application   
https://cloud.google.com/kubernetes-engine/docs/tutorials/hello-app
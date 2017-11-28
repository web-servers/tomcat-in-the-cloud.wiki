# Deployment for Google Compute Engine
Set the project_id :

    $ export PROJECT_ID="$(gcloud config get-value project -q)"

Build the docker image :

    $ docker build -t gcr.io/${PROJECT_ID}/tomcat-in-the-cloud:v1 .

Push the image to the Container Registry

    $ gcloud docker -- push gcr.io/tomcat-in-the-cloud/tomcat-in-the-cloud:v1

Create a Kubernetes Container Cluster :

    $ gcloud container clusters create tomcat-cluster --num-nodes=3

> Note: If you are using an existing Kubernetes Engine cluster or if you have created a cluster through Google Cloud Platform Console, you need to run the following command to retrieve cluster credentials and configure kubectl command-line tool with them:
> `$ gcloud container clusters get-credentials [cluster_name]`
> If you have already created a cluster with the `gcloud container clusters create` command listed above, this step is not necessary.

Deploy application, listening on port 8080 :

    $ run tomcat-web --image=gcr.io/${PROJECT_ID}/tomcat-in-the-cloud:v1 --port 8080

Expose webapp on the internet (port 80) :

    $ kubectl expose deployment tomcat-web --type=LoadBalancer --port 80 --target-port 8080

Get application external IP :

    $ kubectl get service

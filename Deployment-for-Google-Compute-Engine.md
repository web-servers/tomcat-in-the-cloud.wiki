## Enable Kubernetes Engine API
1. Visit the [Kubernetes Engine page](https://console.cloud.google.com/projectselector/kubernetes) in the Google Cloud Platform Console.
2. Create or select a project.
3. If not already done, create a cluster.
4. Wait for the API and related services to be enabled. This can take several minutes.
5. [Enable billing](https://cloud.google.com/billing/docs/how-to/modify-project?visit_id=1-636474745958210931-1883118929&rd=1#enable-billing) for your project.

## Install and initialize the Google Cloud SDK
Run the following script to install the Google Cloud SDK
```sh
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
```

To initialize `gcloud`, run command below and follow the instruction on the screen
```sh
gcloud init
```

Set a PROJECT_ID environment variable
```sh
export PROJECT_ID="$(gcloud config get-value project)"
```

Finally, clone and build the tomcat-in-the cloud project on your machine
```sh
git clone https://github.com/web-servers/tomcat-in-the-cloud.git && cd tomcat-in-the-cloud && mvn install
```
## Deploy to Google Compute Engine
Build the docker image :
```sh
docker build --build-arg war=[filename.war] --build-arg registry_id=[namespace] . -t gcr.io/${PROJECT_ID}/tomcat-in-the-cloud:v1
```
>If you didn't create a specific namespace for your project, kubernetes will use default.

Configure the docker client with your Google Cloud credentials
```sh
gcloud auth configure-docker
```

Push the image to the container registry
```sh
docker push gcr.io/${PROJECT_ID}/tomcat-in-the-cloud:v1
```

Configure kubectl with your remote cluster
```sh
gcloud container clusters get-credentials [cluster_name]
```

Set your user `cluster-admin` privilages
```sh
kubectl create -f - <<EOF
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: cluster-admins
subjects:
- kind: User
  name: [email address of your account]
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: ""
EOF
```

Create a service account with a role that allows the pods to view their peers
```sh
kubectl create -f serviceaccount.yaml
```

Create deployment on port 8080 using the previously created service account. We'll call our deployment "tomcat-web" but feel free to give it the name you'd like.
```sh
kubectl run tomcat-web kubectl run tomcat-web --image=gcr.io/${PROJECT_ID}/tomcat-in-the-cloud:v1 --port 8080 --serviceaccount="tomcat-in-the-cloud"
```

Expose the webapp on port 80
```sh
kubectl expose deployment tomcat-web --type=LoadBalancer --port 80 --target-port 8080
```

## Manage your application
Access the application by retrieving its external IP using the following command:
```sh
kubectl get service
```

Scale your deployment to multiple replicas to try out the session replication and the load balancing. The following command scale the deployment to three replicas:
```sh
kubectl scale deployment tomcat-web --replicas=3
```

## References
* Quickstart for Red Hat and Centos
https://cloud.google.com/sdk/docs/quickstart-redhat-centos
* Deploying a containerized web application
https://cloud.google.com/kubernetes-engine/docs/tutorials/hello-app

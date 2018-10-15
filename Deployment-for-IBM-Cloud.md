## Set up IBM Cloud
1. If not already done, start by creating a [new registration](https://console.bluemix.net/registration/) of your choice on IBM Cloud. Then follow the proceedure and create your first cluster.
2. Download and install a few CLI tools and the IBM Kubernetes Service plug-in.
```sh
curl -fsSL https://clis.ng.bluemix.net/install/linux | sh
```
3. Log in to your IBM Cloud account.
```sh
ibmcloud login -a https://api.eu-de.bluemix.net --sso [federated ID]
```
4. Download your kubeconfig from [your cluster admin page](https://console.bluemix.net/docs/cli/reference/ibmcloud/download_cli.html#install_use) (under access after selecting your cluster) and export them in `~/.bluemix/`

5. Set the `KUBECONFIG` environment variable.
```sh
export KUBECONFIG=/home/$USER/.bluemix/kubeconfig/kube-config-mil01-tomcat-cluster.yml
```
6. Verify that you can connect to your cluster by listing your worker nodes.
```sh
kubectl get nodes
```
## Build and push the docker image to the cloud
1. The github repository "tomcat-kubernetes" has everything needed to create a Tomcat Docker image to run in the cloud
```sh
git clone https://github.com/jfclere/tomcat-kubernetes.git
```
2. Get the latest tomcat snapshot of tomcat:
```sh
mvn clean
mvn install
```
3. Build the Docker image:
```sh
docker build -t docker.io/<user>/tomcat-in-the-cloud --build-arg registry_id=default .
```
or (to add your sample.war webapp to my existing image).
```sh
docker build -f Dockerfile.webapp -t docker.io/<user>/tomcat-in-the-cloud-war --build-arg war=/sample.war --build-arg registry_id=default .
```
4. Push the image on docker (use tomcat-in-the-cloud-war for the war one)
```sh
docker login
docker push <user>/tomcat-in-the-cloud
```
## Configure IBM Cloud Kubernetes
1. Set your user cluster-admin privileges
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
2. Create a service account with a role that allows the pods to view their peers.
```sh
kubectl create -f serviceaccount.yaml
```
3. Create deployment on port 8080 using the previously created service account. We'll call our deployment "tomcat-web" but feel free to give it the name you'd like.
```sh
kubectl run tomcat-web --image=docker.io/maxbeck/tomcat-in-the-cloud --port 8080 --serviceaccount="tomcat-in-the-cloud"
```
4. Expose the webapp on port 80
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
* Tomcat wiki:                           
https://cloud.google.com/sdk/docs/quickstart-redhat-centos
* Installing the stand-alone IBM Cloud CLI:                     
https://console.bluemix.net/docs/cli/reference/ibmcloud/download_cli.html#install_use

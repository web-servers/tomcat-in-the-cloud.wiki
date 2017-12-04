## Installation and configuration
**Install AWS CLI :**

    $ pip install awscli --upgrade --user

**Configure AWS CLI :**

    $ aws configure
      AWS Access Key ID [None]: [Access Key ID]
      AWS Secret Access Key [None]: [Secret Access Key]
      Default region name [None]: eu-central-1
      Default output format [None]: json

AWS Access Key ID and AWS Secret Access Key are your account credentials the following sub-chapiter gives you a procedure on how to get them.

### Get Access Key ID and Secret Access Key
1. Open the [IAM console](https://console.aws.amazon.com/iam/home)
2. In the navigation pane of the console, choose Users.
3. Choose your IAM user name (not the check box).
4. Choose the Security credentials tab and then choose Create access key.
5. To see the new access key, choose **Show**. Your credentials will look something like this:
    * Access key ID: AKIAIOSFODNN7EXAMPLE
    * Secret access key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

## Build and push a docker image
**Get docker login :**

    $ aws ecr get-login --no-include-email --region eu-central-1

**Run the command retrieved by previous step :**

    $ docker login -u AWS -p [password]

**Create repository :**

    $ aws ecr create-repository --repository-name tomcat-in-the-cloud-repo
    {
        "repositories": [
            {
                "registryId": "794491693827",
                "repositoryName": "tomcat-in-the-cloud-repo",
                "repositoryArn": "arn:aws:ecr:eu-central-1:794491693827:repository/tomcat-in-the-cloud-repo",
                "createdAt": 1511784847.0,
                "repositoryUri": "794491693827.dkr.ecr.eu-central-1.amazonaws.com/tomcat-in-the-cloud-repo"
            }
        ]
    }

**Build docker image :**

    $ docker build . -t 794491693827.dkr.ecr.eu-central-1.amazonaws.com/tomcat-in-the-cloud-repo:v1

**Push image on the repository :**

    $ docker push 794491693827.dkr.ecr.eu-central-1.amazonaws.com/tomcat-in-the-cloud-repo:v1

## Create a Kubernetes cluster
**Install kops :**

    wget https://github.com/kubernetes/kops/releases/download/1.7.0/kops-linux-amd64
    chmod +x kops-linux-amd64
    mv kops-linux-amd64 /usr/local/bin/kops

**The [IAM user](https://console.aws.amazon.com/iam/home#/users) to create the Kubernetes cluster must have the following permissions :**

    AmazonEC2FullAccess
    AmazonRoute53FullAccess
    AmazonS3FullAccess
    IAMFullAccess
    AmazonVPCFullAccess

Add them under the permissions tab of the corresponding user.

**Create a bucket :**

    $ aws s3api create-bucket --bucket tomcat-bucket --region eu-central-1 --create-bucket-configuration LocationConstraint=eu-central-1
    {
        "Location": "http://tomcat-bucket.s3.amazonaws.com/"
    }

**Enable versioning on the bucket :**

    $ aws s3api put-bucket-versioning --bucket tomcat-bucket --versioning-configuration Status=Enabled

**Define an environment variable pointing to the bucket, this variable will be used later by kops CLI :**

    $ export KOPS_STATE_STORE=s3://tomcat-bucket

**Install jq :**

    $ brew install jq

**Create and run the cluster :**

    $ kops create cluster --name tomcat-bucket.k8s.local --zones eu-central-1a --state s3://tomcat-bucket --yes

> If the cluster name end up with `k8s.local` it will create a gossip-based cluster allowing you to skip the configuration of a [DNS](https://github.com/kubernetes/kops/blob/master/docs/aws.md#configure-dns) through a [Route 53](https://aws.amazon.com/blogs/compute/kubernetes-clusters-aws-kops/).

**Validate the cluster :**

    $ kops validate cluster
      Using cluster from kubectl context: cluster-1.tomcat-bucket.k8s.local
      
      Validating cluster cluster-1.tomcat-bucket.k8s.local
      
      INSTANCE GROUPS
      NAME			ROLE	MACHINETYPE	MIN	MAX	SUBNETS
      master-eu-central-1a	Master	m3.medium	1	1	eu-central-1a
      nodes			Node	t2.medium	2	2	eu-central-1a

      NODE STATUS
      NAME						ROLE	READY
      ip-172-20-38-210.eu-central-1.compute.internal	master	True
      ip-172-20-43-168.eu-central-1.compute.internal	node	True
      ip-172-20-47-179.eu-central-1.compute.internal	node	True

## Run the webapp
**Run docker image :**

      $ kubectl run tomcat-aws-1 --image=794491693827.dkr.ecr.eu-central-1.amazonaws.com/tomcat-in-the-cloud-repository:latest --port=8080

**Scale cluster to 3 replicas :**

      $ kubectl scale deployment tomcat-aws-1 --replicas=3

**Expose as _LoadBalancer_ on port 80 :**

      $ kubectl expose deployment tomcat-aws-1 --type=LoadBalancer --port 80 --target-port 8080

**Check if the cluster is running and has an external-ip :**

      $ kubectl get services
        NAME           	TYPE           	CLUSTER-IP       	EXTERNAL-IP      	PORT(S)        	AGE
        kubernetes     	ClusterIP      	100.64.0.1       	<none>             	443/TCP        	16m
        tomcat-aws-1   LoadBalancer   	100.70.254.128   	a97394ff4d519...  	80:30508/TCP   	9m

**Check the service details :**

      $ kubectl describe services/tomcat-aws-1
        Name:                     tomcat-aws-1
        Namespace:                default
        Labels:                   run=tomcat-aws-1
        Annotations:              <none>
        Selector:                 run=tomcat-aws-1
        Type:                     LoadBalancer
        IP:                       100.70.254.128
        LoadBalancer Ingress:     a97394ff4d51911e7b35a020bc17f44a-196847240.eu-central-1.elb.amazonaws.com
        Port:                     <unset>  80/TCP
        TargetPort:               8080/TCP
        NodePort:                 <unset>  30508/TCP
        Endpoints:                100.96.1.10:8080,100.96.1.7:8080,100.96.2.4:8080
        Session Affinity:         None
        External Traffic Policy:  Cluster
        Events:                   <none>

## References
* Configuring the AWS CLI                   
http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html
* Deploying with Docker and Kubernetes                     
http://christopher5106.github.io/continous/deployment/2016/05/02/deploy-instantly-from-your-host-to-AWS-EC2-and-Google-Cloud-with-kubernetes.html
* Using the AWS CLI with Amazon ECR                         
http://docs.aws.amazon.com/AmazonECR/latest/userguide/ECR_AWSCLI.html
* How to deploy docker container                            
https://aws.amazon.com/getting-started/tutorials/deploy-docker-containers/
* Running Kubernetes on AWS EC2                                 
https://kubernetes.io/docs/getting-started-guides/aws/
* Manage Kubernetes Clusters on AWS Using Kops                    
https://aws.amazon.com/blogs/compute/kubernetes-clusters-aws-kops/

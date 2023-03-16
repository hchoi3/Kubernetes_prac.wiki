Terraform set up:

Jenkins setup:
Install git, terraform,& Cloudbee aws credential plugins
Set up worker node with terraform and git installed 
This can be done with any linux OS 
Ensure to have java 11 downloaded and any tools used in worker node as well 
Build Configurations:
Ensure you copy your git repository link for the pipeline and specify the path to Jenkinsfile in it 
You can also specify the git branch you want 
 

EKS:
Used eks module 17.24.0 
Did not support kubernetes 1.19 changed to 1.21
Must include cluster_ca_certificate and token which helps in connecting the worker group or node to the control plane
Must include at least 2 subnets for cluster and 1 vpc id(I used my default vpc)
https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/17.24.0

ECR:
Added data aws_ecr_authorization_token to grab the registry credentials to output
Added when condition to Jenkinsfile to ensure the registry credential output only runs when running ECR terraform
Used terraform output -raw to pass as a variable for docker login 
https://developer.hashicorp.com/terraform/cli/commands/output
https://itnext.io/jenkins-tutorial-part-5-when-conditions-76e61fc8ac0e#:~:text=Jenkins%20%E2%80%9Cwhen%E2%80%9D%20Directive%3A&text=Jenkins%20supports%20a%20set%20of,for%20that%20stage%20being%20executed.
Add script{} for the def variables inside for it to work 
VPC:
Used vpc module to define azs, cidr and subnets.
https://www.sammeechward.com/terraform-vpc-subnets-ec2-and-more

IAM:
Use jsonencode instead of <<EOF EOF for json policy 
If string required for user in aws_iam_user_policy resource error appears make sure to add .name like this aws_iam_user.dev.name
Created access key with aws_iam_access_key resource and output for access ket id and secret with output function
Add [] to action:[“ec2:*”,] make sure its there and beginning of Statement: []
https://registry.terraform.io/providers/hashicorp/aws/4.54.0/docs/resources/iam_user_policy

Jenkinsfile:
Used dir() to change directory of stage to run commands utilized to switch between different terraform
Use input command to make terraform destroy stage manual
Ran terraform init, terraform plan, terraform apply & destroy to run terraform files
Git checkout as the 1st stage to grab the repository code 

Jenkins docker worker setup:
Create Dockerfile that installs necessary tools and add jenkins user with password 
Dockerfile must also EXPOSE 22 for port 22 and install ssh
Install Docker plugin in Jenkins and add necessary configurations:
Add Docker Host url
Enable it and expose Docker host 
Also enable docker template and add your worker image
Add Remote File System Root ours is /home/jenkins 
Replace ExecStart in /lib/systemd/system/docker.service with this ExecStart=/usr/bin/dockerd -H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock

Local kubernetes setup(install kudeadm, kubectl, kubelet):
Install containerd.io https://docs.docker.com/engine/install/ubuntu/
Must remove /etc/containerd/config.toml
Kubeadm reset to redo kubeadm join setup or init 
Remember to untaint for deployment to be ready



Monitoring:

https://mohamedmsaeed.medium.com/monitoring-jenkins-with-grafana-and-prometheus-a7e037cbb376

Docker-java-Kubernetes project:
Created Jenkinsfile to build using maven and build image off the artifact or package then push to registry
Downloaded docker pipeline plugin as docker push command on jenkins was not working This did not work. 
docker.Withregistry() did not work without script {} or in general so removed and replaced with WithDockerRegistry()
Downloaded Cloubee docker build and publish plugin. 
https://github.com/shazforiot/docker-Java-kubernetes-project

Maven migrating java 8 to 11:
Did not use but could be useful
https://medium.com/globant/migrating-to-java-11-from-java-8-bd6343107ea6

Kubernetes jenkin integration:
https://chathura-siriwardhana.medium.com/configure-jenkins-with-kubernetes-e3175e02ca8
Private notes:
Scripting for bootstrapping a virtual machine to reconfigure the image to connect to active directory or security settings like password expiration or PAM or user management  or adding public key like ansible ssh configuration instead of ssh-copy we use a script to copy the public ssh key to the VM. Script to install necessary software.  

Scripting for system start up scripts for our applications. 

Custom AMI:
Instead of using ec2 user data in terraform I created a custom AMI that has jenkins & java pre-installed make sure to make it public as it defaults to being private


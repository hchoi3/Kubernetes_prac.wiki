Welcome to the Kubernetes_prac wiki!

Documentation for EKS & Fargate
eksctl create cluster —name my-cluster —region us-east-1 —fargate
Command used to create an eke with fargate on AWS cloud shell or any cli if connected to was acc 
NOT USED

Used UI 
Before creating eks cluster make sure to create cluster role and fargate role
In ui created eka cluster then go to compute settings to add a fargate profile and make sure you have a private subnet as fargate profile can only use private

Create custom vpc with public and private subnets
Created security group 

aws eks --region us-east-1 update-kubeconfig --name FG-cluster
Use this command to connect cloud shell to eks
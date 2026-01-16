# EKS CloudFormation Setup (ap-southeast-2)

## Prerequisites
- AWS CLI configured
- kubectl installed
- IAM admin access

## Deployment Order
1. eks-vpc.yaml
2. eks-iam.yaml
3. eks-cluster.yaml
4. eks-nodegroup.yaml

## Commands
aws cloudformation deploy --stack-name eks-vpc --template-file eks-vpc.yaml
aws cloudformation deploy --stack-name eks-iam --template-file eks-iam.yaml --capabilities CAPABILITY_NAMED_IAM
aws cloudformation deploy --stack-name eks-cluster --template-file eks-cluster.yaml
aws cloudformation deploy --stack-name eks-nodegroup --template-file eks-nodegroup.yaml

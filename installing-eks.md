# Install EKS

Please follow the prerequisites doc before this.

## Install using Fargate

```
eksctl create cluster --name demo-cluster --region us-east-1 --fargate

OR

eksctl create cluster --name mycluster --region ap-south-1 --node-type t3.small

```

## Delete the cluster

```
eksctl delete cluster --name demo-cluster --region us-east-1
```




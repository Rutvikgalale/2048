# The AWS Load Balancer Controller is required because Kubernetes Ingress resources do not automatically create AWS Application Load Balancers (ALBs). This controller watches your Ingress objects and provisions/configures ALBs in AWS on your behalf.



1. Associate IAM OIDC Provider

eksctl utils associate-iam-oidc-provider --region ap-south-1 --cluster mycluster --approve

verify:
aws eks describe-cluster \
  --name mycluster \
  --region ap-south-1 \
  --query "cluster.identity.oidc.issuer" \
  --output text


# The AWS Load Balancer Controller runs as a Pod inside Kubernetes.
# Instead of giving AWS permissions to the entire worker node, AWS recommends IAM Roles for Service Accounts (IRSA).
# For IRSA to work:
# Pod ↓ Service Account ↓ OIDC Identity ↓ IAM Role ↓ AWS API Calls
# Without OIDC:
❌ Controller cannot assume IAM Role
❌ Controller cannot create ALBs


2. Create IAM Policy
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json

aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy
  --policy-document file://iam_policy.json

Get Account ID:
aws sts get-caller-identity --query Account --output text

# this policy contains elasticloadbalancing:* , ec2:Describe* , acm:DescribeCertificate , iam:CreateServiceLinkedRole , wafv2:GetWebACL
# The controller needs these permissions to Create Load Balancer, Register Pods, Open ports, Path-based routing, HTTPS support, Web Application Firewall integration



3. Create Service Account
eksctl create iamserviceaccount --cluster=mycluster --namespace=kube-system --name=aws-load-balancer-controller --role-name AmazonEKSLoadBalancerControllerRole --attach-policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy --approve --region ap-south-1


# When the controller Pod runs it uses this Service Account The Service Account assumes the IAM Role The IAM Role has permissions





4. Install Controller
Add Helm repo:
helm repo add eks https://aws.github.io/eks-charts
helm repo update

Install:
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system --set clusterName=mycluster --set serviceAccount.create=false --set serviceAccount.name=aws-load-balancer-controller --set region=ap-south-1 --set vpcId=$(aws eks describe-cluster --name mycluster --region ap-south-1 --query "cluster.resourcesVpcConfig.vpcId" --output text)

Verify:
kubectl get pods -n kube-system | grep aws-load-balancer-controller


5. Update Your Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: game-2048-ingress
  namespace: 2048-ns
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80}]'
    kubernetes.io/ingress.class: alb
spec:
  ingressClassName: alb
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: 2048-svc
            port:
              number: 80







eksctl get cluster
kubectl get nodes -o wide

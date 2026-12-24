#AWS-EKS-Install-Process.

#PreRequisites.
1.Ubuntu-Server--1 (cpu-2,RAM-4gb)
2.IAM- Create user and access-keys and Roles-attached to Ubuntu server.
3.AWS-Cli-Install and Inject-AccessKey and SecretKey also.

# Update the system and install the basic tools needed below
```
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl unzip wget tar gnupg apt-transport-https ca-certificates
```

# AWS CLI - INSTALL
# Download, unzip, and install the AWS command-line tool
```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
apt install unzip -y
unzip awscliv2.zip
sudo ./aws/install
aws --version
```
# AWS credentials 
# Asks for your Access Key, Secret Key, region, and output format
```
aws configure
```
# Confirm the credentials work (shows your account and user)
```
aws sts get-caller-identity
```

# kubectl 
# Download the latest stable kubectl and put it in /usr/local/bin
```
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
echo $ARCH   # should print amd64 (or arm64)

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/${ARCH}/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

# eksctl 
# Download eksctl (the tool that creates EKS clusters) and install it
```
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
PLATFORM=$(uname -s)_$ARCH

curl -fsSLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_${PLATFORM}.tar.gz"
tar -xzf "eksctl_${PLATFORM}.tar.gz" -C /tmp
rm "eksctl_${PLATFORM}.tar.gz"

sudo mv /tmp/eksctl /usr/local/bin/eksctl
sudo chmod +x /usr/local/bin/eksctl

eksctl version
```
# Create the cluster 
# Builds a managed EKS cluster with 2-4 worker nodes (takes ~15-20 minutes)
```
eksctl create cluster \
  --name my-eks-cluster \
  --region ap-southeast-2 \
  --version 1.33 \
  --nodegroup-name my-nodes \
  --node-type t3.small \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 4 \
  --managed
```
# EKS-Cluster-Verify 
```
kubectl get nodes -o wide     # worker nodes and their status
kubectl get pods -A           # all pods in all namespaces
kubectl cluster-info          # cluster endpoint info
```

# Delete-EKS Cluster 
```
eksctl delete cluster --name my-eks-cluster --region ap-southeast-2
```
# Nginx-Server Deployment- Commands.
```
kubectl apply -f deployment.yaml
```
```
kubectl apply -f servive-lb.yaml
```
```
kubectl get svc
```
```
kubectl delete deployments --all
```
```
kubectl apply -f service-nodeport.yaml
```
```
kubectl get svc
```
```
Public-IP-Worker-node : container-port-num(30000 - 32767)
```
# EBS Volume Drivers Installation and IAM Permission for K8S Cluster to Access EBS Volumes.
1. Associate IAM OIDC Provider. [Replace with your Cluster & Region details].
```
eksctl utils associate-iam-oidc-provider \
  --cluster my-eks-cluster \
  --region ap-southeast-2 \
  --approve
  ```
2. Create IAM Role for EBS CSI Driver.
```
eksctl create iamserviceaccount \
  --cluster my-eks-cluster \
  --region ap-southeast-2 \
  --namespace kube-system \
  --name ebs-csi-controller-sa \
  --role-name AmazonEKS_EBS_CSI_DriverRole \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
  --approve
  ```
3. Install AWS EBS CSI Add-on.
```
aws eks create-addon \
  --cluster-name my-eks-cluster \
  --addon-name aws-ebs-csi-driver \
  --service-account-role-arn arn:aws:iam::205506433860:role/AmazonEKS_EBS_CSI_DriverRole \
  --region ap-southeast-2 \
  --resolve-conflicts OVERWRITE
  ```
4. Verify EBS CSI Driver Installation.
```
kubectl get pods -n kube-system | grep ebs
```
5. Check EKS add-on status.
```
aws eks describe-addon \
  --cluster-name my-eks-cluster \
  --addon-name aws-ebs-csi-driver \
  --region ap-southeast-2 \
  --query 'addon.status' \
  --output text
  ```

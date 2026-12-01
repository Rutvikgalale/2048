# prerequisites

1. installation of kubectl

# Update packages
sudo apt update -y

# Install dependencies
sudo apt install -y apt-transport-https ca-certificates curl gpg

# Download Kubernetes signing key
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.34/deb/Release.key | \
sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Add Kubernetes repository
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /' | \
sudo tee /etc/apt/sources.list.d/kubernetes.list

# Update package index
sudo apt update -y

# Install kubectl
sudo apt install -y kubectl


2. installation of eksctl
curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" && tar -xzf eksctl_Linux_amd64.tar.gz && sudo mv eksctl /usr/local/bin && eksctl version

3. installation of awscli 
curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip && sudo apt-get update -y && sudo apt-get install -y unzip && unzip -q awscliv2.zip && sudo ./aws/install --update && aws --version

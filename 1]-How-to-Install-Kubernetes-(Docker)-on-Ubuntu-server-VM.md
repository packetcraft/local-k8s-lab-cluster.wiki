# How to Install Kubernetes (Docker) on Ubuntu server VM

Kubernetes (k8s) is a free and open-source container orchestration tool. It is used for deploying, scaling and managing containerized based applications. In my lab setup (on my laptop) I have used three Ubuntu 20.04 LTS server machines. 

**System requirements on each Ubuntu server VM.**

    Minimum of 2 GB RAM
    2 Core (2 vCPUs)
    15 GB Free Space on /var
    Privileged user with sudo rights

Following are the details of my lab setup:

    Machine 1 (Ubuntu 20.04 LTS Server) – K8smaster – 192.168.64.24
    Machine 2 (Ubuntu 20.04 LTS Server) – K8snode0 – 192.168.64.25
    Machine 3 (Ubuntu 20.04 LTS Server) – K8snode1 – 192.168.64.26

Now let’s jump into the Kubernetes installation steps

## Step1) Set hostname and add entries in /etc/hosts file

Use hostnamectl command to set hostname on each node, example is shown below:

    $ sudo hostnamectl set-hostname "k8smaster"    // Run this command on master node
    $ sudo hostnamectl set-hostname "k8snode0"     // Run this command on node-0
    $ sudo hostnamectl set-hostname "k8snode1"     // Run this command on node-1

Add the following entries in /etc/hosts files on each node,

    $ nano /etc/hosts
    192.168.64.24 k8smaster
    192.168.64.25 k8snode0
    192.168.64.26 k8snode1

## Step 2) Install Docker (Container Runtime) on all 3 nodes

Login to each node and run the following commands to install docker, to update the apt package index and install packages to allow apt to use a repository over HTTPS:

    $ sudo apt update
    $ sudo apt-get install \
        apt-transport-https \
        ca-certificates \
        curl \
        gnupg-agent \
        software-properties-common

Add Docker’s official GPG key:

    $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

Verify that you now have the key with the fingerprint **9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88**, by searching for the last 8 characters of the fingerprint.

    $ sudo apt-key fingerprint 0EBFCD88

Use the following command to set up the stable repository.

    $ sudo add-apt-repository \
       "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
       $(lsb_release -cs) \
       stable"

Update the apt package index, and List the versions available in your repo:

    $ sudo apt-get update
    $ apt-cache madison docker-ce
    $ apt-cache madison docker-ce-cli

Install a specific version using the version string from the second column, for example, **5:18.09.1~3-0~ubuntu-xenial**.

    $ sudo apt-get install docker-ce=<VERSION_STRING> docker-ce-cli=<VERSION_STRING> containerd.io
    
    (for ubuntu 20.04)# 
    $ sudo apt-get install docker-ce=5:19.03.15~3-0~ubuntu-focal docker-ce-cli=5:19.03.15~3-0~ubuntu-focal containerd.io
    $ sudo apt-get install docker-ce=5:20.10.12~3-0~ubuntu-focal docker-ce-cli=5:20.10.12~3-0~ubuntu-focal containerd.io

    (for ubuntu 18.04) 
    $sudo apt-get install docker-ce=5:19.03.15~3-0~ubuntu-bionic docker-ce-cli=5:19.03.15~3-0~ubuntu-bionic containerd.io
    $sudo apt-get install docker-ce=5:20.10.12~3-0~ubuntu-bionic docker-ce-cli=5:20.10.12~3-0~ubuntu-bionic containerd.io

Now start and enable docker service on each node using beneath systemctl command,

    $ sudo systemctl enable docker.service --now

Run the following command to verify the status of docker service and its version,

    $ systemctl status docker
    (ctrl-c to exit)
    $ docker --version

Verify that Docker Engine is installed correctly by running the hello-world image.

    $ sudo docker run hello-world

## Step 3) Disable swap and enable IP forwarding on all nodes

To disable swap, edit /etc/fstab file and comment out the line which includes entry either swap partition or swap file

    $ sudo swapoff -a
    $ sudo nano /etc/fstab
      (comment out any lines which includes entry either swap partition or swap file)
      (Save & exit the file)

To enable the ip forwarding permanently, edit the file “/etc/sysctl.conf” and look for line “net.ipv4.ip_forward=1” and un-comment it. After making the changes in the file, execute the following command

    $ sudo sysctl -p
    $ sudo nano /etc/sysctl.conf
      (uncomment line >>  net.ipv4.ip_forward = 1)
      (Save & exit the file)

## Step 4) Install Kubectl, kubelet and kubeadm on all nodes

Run the following commands on all 3 nodes to install kubectl , kubelet and kubeadm utility

    $ sudo apt install -y apt-transport-https curl
    $ curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
    $ sudo apt-add-repository "deb http://apt.kubernetes.io/ kubernetes-xenial main"
    $ sudo apt update
    $ apt-cache madison kubeadm

find the preferred version in the list
it should look like 1.18.x-00, where x is the latest patch

    $ sudo apt install -y kubelet=1.18.x-00 kubectl=1.18.x-00 kubeadm=1.18.x-00

    $ sudo apt install -y kubelet=1.18.20-00 kubectl=1.18.20-00 kubeadm=1.18.20-00

## Step 5) Initialize Kubernetes Cluster using kubeadm (from master node)

Login to your master node (k8s-master) and run below ‘kubeadm init‘ command to initialize Kubernetes cluster,

    k8smaster:~$  sudo kubeadm config images pull
    k8smaster:~$  sudo kubeadm init

Once the cluster is initialized successfully, we will get the following output
[ screenshot]

To start using the cluster as a regular user, let’s execute the following commands, commands are already there in output just copy paste them.

    k8smaster:~$  mkdir -p $HOME/.kube
    k8smaster:~$  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    k8smaster:~$  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Now Join the worker nodes (k8snode0/k8snode1) to cluster, command to join the cluster is already there in the output. Copy “kubeadm join” command and paste it on both nodes (worker nodes).

Login to Node-0 and run following command,

    k8snode0:~$ sudo kubeadm join 192.168.64.24:6443 --token xxxxxyyyyyxxxxx --discovery-token-ca-cert-hash sha256:xxxxxxxxxxxxxyyyyyyyyyyyyzzzzzzzzzzz

Login to Node-0 and run following command,

    k8snode1:~$ sudo kubeadm join 192.168.64.24:6443 --token xxxxxyyyyyxxxxx --discovery-token-ca-cert-hash sha256:xxxxxxxxxxxxxyyyyyyyyyyyyzzzzzzzzzzz

From the master node run “kubectl get nodes” command to verify nodes status

    k8smaster:~$  kubectl get nodes
    k8smaster:~$  kubectl get nodes -o wide

[screenshot] 

As we can see both worker nodes and master node have joined the cluster, but status of each node is “NotReady”. To make the status “Ready” we must deploy Container Network Interface (CNI) based Pod network add-ons like calico, kube-router and weave-net. As the name suggests, pod network add-ons allow pods to communicate each other.

## Step 6) Deploy Calico Pod Network Add-on (Master Node)

From the master node, run the following command to install Calico pod network add-on,

    k8smaster:~$ kubectl apply -f https://docs.projectcalico.org/v3.14/manifests/calico.yaml

Check the staus of calico pods, wait till they have  STATUS as Running 

    k8smaster:~$  kubectl get pods --all-namespaces

Once it has been deployed successfully then nodes status will become ready, let’s re-run kubectl command to verify nodes status

    k8smaster:~$  kubectl get nodes
    k8smaster:~$  kubectl get nodes -o wide

[screenshot] 

Run below command to verify status of pods from all namespaces

    k8smaster:~$  kubectl get pods --all-namespaces

Perfect, above confirms that all the pods are running and are in healthy state. Let’s try to deploy pods, service and deployments to see whether our Kubernetes cluster is working fine or not.

### if you want to run a single node cluster / or allow pods to be scheduled master
List all taints on kubernetes nodes

    kubectl get nodes -o json | jq '.items[].spec.taints'

Remove taint from master

    kubectl taint nodes k8smaster  node-role.kubernetes.io/master:NoSchedule-

If later you want to Taint the master again

    kubectl taint nodes k8smaster  node-role.kubernetes.io/master:NoSchedule



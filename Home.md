# How to Install Kubernetes (k8s) on Ubuntu server VM

Kubernetes (k8s) is a free and open-source container orchestration tool. It is used for deploying, scaling and managing containerized based applications. In my lab setup (on my laptop) I have used three Ubuntu 20.04 LTS server machines. 

**System requirements on each Ubuntu server VM.**

    Minimum of 2 GB RAM
    2 Core (2 vCPUs)
    15 GB Free Space on /var
    Privileged user with sudo rights

Following are the details of my lab setup:

    Machine 1 (Ubuntu 20.04 LTS Server) – K8s-master – 192.168.64.24
    Machine 2 (Ubuntu 20.04 LTS Server) – K8s-node-0 – 192.168.64.25
    Machine 3 (Ubuntu 20.04 LTS Server) – K8s-node-1 – 192.168.64.26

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
    192.168.64.26 k8snode2

## Step 2) Install Docker (Container Runtime) on all 3 nodes

Login to each node and run the following commands to install docker,

    $ sudo apt update
    $ sudo apt install -y docker.io

Now start and enable docker service on each node using beneath systemctl command,

    $ sudo systemctl enable docker.service --now

Run the following command to verify the status of docker service and its version,

    $ systemctl status docker
    (ctrl-c to exit)
    $ docker --version

## Step 3) Disable swap and enable IP forwarding on all nodes

To disable swap, edit /etc/fstab file and comment out the line which includes entry either swap partition or swap file

    $ sudo nano /etc/fstab
      (comment out any lines which includes entry either swap partition or swap file)
      (Save & exit the file)

To enable the ip forwarding permanently, edit the file “/etc/sysctl.conf” and look for line “net.ipv4.ip_forward=1” and un-comment it. After making the changes in the file, execute the following command

    $ sudo sysctl -p
    $ nano /etc/sysctl.conf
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

    $ sudo apt install -y kubelet kubectl kubeadm=1.18.x-00


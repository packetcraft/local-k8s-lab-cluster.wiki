# How to Install Kubernetes (k8s) on Ubuntu server VM

Kubernetes (k8s) is a free and open-source container orchestration tool. It is used for deploying, scaling and managing containerized based applications. In my lab setup (on my laptop) I have used three Ubuntu 20.04 LTS server machines. 

**System requirements on each Ubuntu server VM.**
```
Minimum of 2 GB RAM
2 Core (2 vCPUs)
15 GB Free Space on /var
Privileged user with sudo rights
```

Following are the details of my lab setup:
```
Machine 1 (Ubuntu 20.04 LTS Server) – K8s-master – 192.168.64.24
Machine 2 (Ubuntu 20.04 LTS Server) – K8s-node-0 – 192.168.64.25
Machine 3 (Ubuntu 20.04 LTS Server) – K8s-node-1 – 192.168.64.26
```

Now let’s jump into the Kubernetes installation steps
## Step1) Set hostname and add entries in /etc/hosts file

Use hostnamectl command to set hostname on each node, example is shown below:

```
$ sudo hostnamectl set-hostname "k8smaster"    // Run this command on master node
$ sudo hostnamectl set-hostname "k8snode0"     // Run this command on node-0
$ sudo hostnamectl set-hostname "k8snode1"     // Run this command on node-1
```

Add the following entries in /etc/hosts files on each node,
    $ nano /etc/hosts
    192.168.64.24 k8smaster
    192.168.64.25 k8snode0
    192.168.64.26 k8snode2

## Step 2) Install Docker (Container Runtime) on all 3 nodes

Login to each node and run the following commands to install docker,
    $ sudo apt update
    $ sudo apt install -y docker.io


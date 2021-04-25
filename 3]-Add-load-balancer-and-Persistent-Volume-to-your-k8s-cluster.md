Kubernetes is designed to integrate with major cloud providers' load balancers to provide public IP addresses and direct traffic into a cluster. Some professional network equipment manufacturers also offer controllers to integrate their physical load-balancing products into Kubernetes installations in private data centers. For an enthusiast running a Kubernetes cluster at home, however, neither of these solutions is very helpful.

Kubernetes does not have a built-in network load-balancer implementation. A bare-metal cluster, such as a Kubernetes cluster installed on Virtual-Machine for a private-cloud homelab, or really any cluster deployed outside a public cloud and lacking expensive professional hardware, needs another solution. MetalLB fulfills this niche, both for enthusiasts and large-scale deployments.

MetalLB is a network load balancer and can expose cluster services on a dedicated IP address on the network, allowing external clients to connect to services inside the Kubernetes cluster.

## Install MetalLB
Installing MetalLB is straightforward. Download or copy two manifests from MetalLB's GitHub repository and apply them to Kubernetes. These two manifests create the namespace MetalLB's components will be deployed to and the components themselves: the MetalLB controller, a "speaker" daemonset, and service accounts.

### Install the components

    k8smaster:~$ kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.9.3/manifests/namespace.yaml
    k8smaster:~$ kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.9.3/manifests/metallb.yaml

After applying the manifests, create a random Kubernetes secret for the speakers to use for encrypted communications:

    k8smaster:~$ kubectl create secret generic -n metallb-system memberlist --from-literal=secretkey="$(openssl rand -base64 128)"

Completing the steps above will create and start all the MetalLB components, but they will not do anything until they are configured. To configure MetalLB, create a configMap that describes the pool of IP addresses the load balancer will use.

### Configure the address pools

MetalLB needs one last bit of setup: a configMap with details of the addresses it can assign to the Kubernetes Service LoadBalancers. However, there is a small consideration. The addresses in use do not need to be bound to specific hosts in the network, but they must be free for MetalLB to use and not be assigned to other hosts.

create a configMap to tell MetalLB to use that pool of addresses:
````
# Create the config map
k8smaster:~$ cat <<EOF | kubectl create -f -
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: metallb-system
  name: config
data:
  config: |
    address-pools:
    - name: address-pool-1
      protocol: layer2
      addresses:
      - 192.168.56.200-192.168.56.250
EOF
````

Once the configMap is created, MetalLB will be active. Time to try it out!

## Test MetalLB

You can test the new MetalLB configuration by deploying a sample application - **Azure Vote**
````
# git clone https://github.com/Azure-Samples/azure-voting-app-redis
# cd azure-voting-app-redis/
$ kubectl create namespace azure-vote
$ kubectl apply -f azure-vote-all-in-one-redis.yaml -n azure-vote
$ kubectl get svc -n azure-vote
````

wait till the **EXTERNAL-IP** is assigned to the azure-vote-front pod

    open http://<external-ip>/
    # sudo apt-get install elinks
    # elinks <<azure-vore-front External IP>>

## Set up a storage solution
List the StorageClasses in your cluster:

    $ kubectl get storageclass

You will want to have more flexibility than provided by Kubernetes default storage types like hostPath and local. We will use Rancher Labs' recent contribution to the storage fray - a new OSS project called Longhorn. One great thing about it is that it can just use directory paths of already-formatted disk. So I am easily able to mount partitions and even use directory paths mounted on root if I want - and not have to set up raw partitions. This is just ideal for a non-production home lab situation.

Simple Kubectl way to install

    $ kubectl apply -f https://raw.githubusercontent.com/longhorn/longhorn/master/deploy/longhorn.yaml

One thing I did to make things simpler is to set the longhorn storage class to be the default on my cluster. Make sure the relevant annotation for the storage class is set to true
````
    annotations:
      storageclass.kubernetes.io/is-default-class: "true"
````

kubectl patch storageclass standard -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

Now when you or one of your managed packages creates a PersistentVolumeClaim, Longhorn will generate the volume from the disk you have allocated for its use - with automatic replication, monitoring and options for backup and restore!





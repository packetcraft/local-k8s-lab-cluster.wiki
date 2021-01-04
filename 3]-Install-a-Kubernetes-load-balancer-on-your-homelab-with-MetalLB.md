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
      - 192.168.2.128/25
EOF
````

The example configMap above uses CIDR notation, but the list of addresses can also be specified as a range:
````
addresses:
 - 192.168.2.128-192.168.2.254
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

## Deploy Sock-Shop microservices app

````
kubectl create namespace sock-shop   
kubectl apply -f sock-shop.yaml   
kubectl get svc -n sock-shop 
````

wait till the **EXTERNAL-IP** is assigned to the front-end pod

    open http://<external-ip>/

## Deploy a sample Crypto miner

create a Deployment file yaml file
````
$ nano xmrig-k8s.yaml
---
apiVersion: v1
kind: Namespace
metadata:
 name: xmrig
 labels:
   name: xmrig
---
apiVersion: apps/v1
kind: Deployment
metadata:
 namespace: xmrig
 name: xmrig-deployment
 labels:
   app: xmrig
spec:
 replicas: 1
 selector:
   matchLabels:
     app: xmrig
 template:
   metadata:
     labels:
       app: xmrig
   spec:
     containers:
       - name: xmrig
         image: brannondorsey/alpine-xmrig:v2.14.1
         imagePullPolicy: Always
         command:
           - ./xmrig
           - --donate-level
           - '1'
           - --max-cpu-usage
           - '25'
           - -o
           - xmr.pool.minergate.1.1.1.1:45700
           - -u
           - temp@dump.com
````

Deploy the sample miner with dummy credentials

    $ kubectl apply -f xmrig.yaml
    $ kubectl delete -f xmrig.yaml















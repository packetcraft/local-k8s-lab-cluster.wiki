## Remove Taint from Master k8s node 
By Default the pods are not schudeled on Master Node, This behaviour is not useful if you plan to have 1-nod/1-VM test cluster for your lab/laptop. 

If you want to schedule onto master node, you need remove taint in master node.

List all taints on kubernetes nodes

    $ kubectl get nodes -o json | jq '.items[].spec.taints'

Remove taint from master

    $ kubectl taint nodes master  node-role.kubernetes.io/master:NoSchedule-

You can re-Taint the master again 

    $ kubectl taint nodes master  node-role.kubernetes.io/master:NoSchedule

## Deploy Portainer for Kubernetes UI
Portainer is a lightweight management UI which allows you to easily manage your Kubernetes, Docker host or Swarm cluster. read more >> [https://github.com/portainer/portainer-k8s](https://github.com/portainer/portainer-k8s)

Portainer allows you to manage your Kubernetes, Docker stacks, containers, images, volumes, networks and more ! It is compatible with the standalone Docker engine and with Docker Swarm.

If your cloud provider supports external load balancers, you can use the following commands to deploy Portainer inside your cluster and access it via an external load balancer

    $ curl -LO https://raw.githubusercontent.com/portainer/portainer-k8s/master/portainer.yaml
    $ kubectl apply -f portainer.yaml
    $ kubectl get svc --all-namespaces

This will deploy the Portainer application and create an external load balancer which you'll be able to use to access Portainer on port 9000. wait till the EXTERNAL-IP is assigned
 
    open http://<external-ip>:9000/


## Deploy Sock-Shop microservices app

````
$ kubectl create namespace sock-shop   
$ kubectl apply -f sock-shop.yaml   
$ kubectl get svc -n sock-shop 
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

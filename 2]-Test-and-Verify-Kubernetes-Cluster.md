
# Creating a service for an application deployment

$ nano hello-world-lb.yaml

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/name: load-balancer-example
  name: hello-world
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: load-balancer-example
  template:
    metadata:
      labels:
        app.kubernetes.io/name: load-balancer-example
    spec:
      containers:
      - image: gcr.io/google-samples/node-hello:1.0
        name: hello-world
        ports:
        - containerPort: 8080
```
### Run a Hello World application in your cluster:

    k8smaster:~$ kubectl apply -f hello-world-lb.yaml

The preceding command creates a Deployment and an associated ReplicaSet. The ReplicaSet has five Pods each of which runs the Hello World application.

### Display information about the Deployment:

    k8smaster:~$ kubectl get deployments hello-world
    k8smaster:~$ kubectl describe deployments hello-world

### Display information about your ReplicaSet objects:

    k8smaster:~$ kubectl get replicasets
    k8smaster:~$ kubectl describe replicasets

### Create a Service object that exposes the deployment:

    k8smaster:~$ kubectl expose deployment hello-world --type=LoadBalancer --name=my-service

### Display information about the Service:

    k8smaster:~$ kubectl get services my-service

### Display detailed information about the Service:

    k8smaster:~$ kubectl describe services my-service

In the preceding output, you can see that the service has several endpoints:  172.16.145.227:8080,172.16.145.228:8080,172.16.145.229:8080 + 2 more. These are internal addresses of the pods that are running the Hello World application. To verify these are pod addresses, enter this command:

    k8smaster:~$ kubectl get pods --output=wide

Use the external IP address (LoadBalancer Ingress) to access the Hello World application:

    curl http://192.168.56.201:8080/

Let’s scale up the deployment, set replicas as 3. Run the following command,

    k8smaster:~$ kubectl scale --replicas=3 deployment hello-world

Now verify status of your deployment using following commands,

    k8smaster:~$ kubectl get deployments.apps hello-world
    k8smaster:~$ kubectl describe deployments.apps hello-world

Above confirms that nginx based deployment has been scale up successfully. 

    k8smaster:~$ kubectl delete deployments.apps hello-world



=======

# create a deployment nginx-web and scale it up
Let’s create a deployment named nginx-web with nginx container image in the default namespace, run the following kubectl command from the master node,

    k8smaster:~$ kubectl create deployment nginx-web --image=nginx
    deployment.apps/nginx-web created

Run below command to verify the status of deployment

    k8smaster:~$ kubectl get deployments.apps
    k8smaster:~$ kubectl get deployments.apps  -o wide
    k8smaster:~$ kubectl get  pods

As we can see that deployment has been created successfully with default replica.

Let’s scale up the deployment, set replicas as 4. Run the following command,

    k8smaster:~$ kubectl scale --replicas=4 deployment nginx-web

Now verify status of your deployment using following commands,

    k8smaster:~$ kubectl get deployments.apps nginx-web
    k8smaster:~$ kubectl describe deployments.apps nginx-web

Above confirms that nginx based deployment has been scale up successfully. 

    k8smaster:~$ kubectl delete deployments.apps nginx-web

# create a pod named “http-web” and expose it via service / NodePort
Let’s perform one more test, create a pod named “http-web” and expose it via service named “http-service” with port 80 and NodePort as a type.

Run the following command to create a pod,

    k8smaster:~$ kubectl run http-web --image=httpd --port=80

Create a service using beneath command and expose above created pod on port 80,

    k8smaster:~$ kubectl expose pod http-web --name=http-service --port=80 --type=NodePort 
    k8smaster:~$ kubectl get service http-service
    k8smaster:~$ kubectl describe service http-service

Delete the PoD

    k8smaster:~$ kubectl delete service http-service
    k8smaster:~$ kubectl delete pod http-web



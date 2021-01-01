# How to Setup NGINX Ingress Controller in Kubernetes

Ingress is one of the important concepts in Kubernetes, which allows external users to access containerized application using FQDN (fully qualified domain name). Though Ingress is not enabled and installed by default in Kubernetes cluster. We must enable to this core concept using third party ingress controllers like Nginx, Traefik, HAProxy and Istio etc.

Kubernetes cluster is up and running.

    k8smaster:~$  kubectl get nodes

Go to master node or control plane node and execute following kubectl command,

    k8smaster:~$ kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/deploy/static/provider/baremetal/deploy.yaml

Run following kubectl command to verify the status of nginx-ingress controller pods,

    k8smaster:~$  kubectl get pods -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx

[screenshot]
Perfect, above output confirms that NGINX Ingress Controller has been deployed successfully and it’s pod is currently running.

## Test Ingress Controller

To test Ingress controller, we will create two applications based on httpd and nginx container and will expose these applications via their respective services and then will create ingress resource which will allow external users to access these applications using their respective urls.

Deploy httpd based deployment and its service with NodePort type listening on the port 80, Create the following yaml file which includes deployment and service section,

```
k8smaster:~$ nano httpd-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpd-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      run: httpd-deployment
  template:
    metadata:
      labels:
        run: httpd-deployment
    spec:
      containers:
      - image: httpd
        name: httpd-webserver

---
apiVersion: v1
kind: Service
metadata:
  name: httpd-service
spec:
  type: NodePort
  selector:
    run: httpd-deployment
  ports:
    - port: 80
```

Save and close the file.

Run kubectl command to deploy above httpd based deployment and its service,

    k8smaster:~$  kubectl create -f httpd-deployment.yaml

Deploy our next NGINX based deployment and its service with NodePort as its type and port as 80, Content of yaml file listed below,
````
k8smaster:~$ nano nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      run: nginx-deployment
  template:
    metadata:
      labels:
        run: nginx-deployment
    spec:
      containers:
      - image: nginx
        name: nginx-webserver

---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    run: nginx-deployment
  ports:
    - port: 80
````
Save and exit the file

Now run following kubectl command to deploy above nginx based deployment and its service,

    k8smaster:~$  kubectl create -f nginx-deployment.yaml

Run below command to verify the status of both deployments and their services

    k8smaster:~$  kubectl get deployments.apps httpd-deployment
    k8smaster:~$  kubectl get deployments.apps nginx-deployment
    k8smaster:~$  kubectl get service nginx-service httpd-service

## Create and Deploy Ingress Resource
Create the following ingress resource yaml file which will route the request to the respective service based url or path. In our example we be using url or fqdn.

```
k8smaster:~$ nano myweb-ingress.yaml
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: name-based-virtualhost-ingress
spec:
  rules:
  - host: httpd.example.com
    http:
      paths:
      - backend:
          serviceName: httpd-service
          servicePort: 80

  - host: nginx.example.com
    http:
      paths:
      - backend:
          serviceName: nginx-service
          servicePort: 80
```
save and close the file.

Execute beneath kubectl command to create above ingress resource,

    k8smaster:~$  kubectl create -f myweb-ingress.yaml

Run following to verify the status of above created ingress resource

    k8smaster:~$  kubectl get ingress name-based-virtualhost-ingress
    k8smaster:~$  kubectl describe ingress name-based-virtualhost-ingress


Before accessing these urls from outside of the cluster please make sure to add the following entries in hosts file of your system from where you intended to access these.

    $ sudo nano /etc/hosts
    192.168.1.190                httpd.example.com
    192.168.1.190                nginx.example.com

Now try to access these URLs from web browser, type

    http://httpd.example.com
    http://nginx.example.com


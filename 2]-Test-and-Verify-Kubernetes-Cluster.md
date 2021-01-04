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



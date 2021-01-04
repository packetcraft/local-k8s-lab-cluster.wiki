## Multipass

Multipass is a lightweight VM manager for Linux, Windows and macOS. It's designed for developers who want a fresh Ubuntu environment with a single command. It uses KVM on Linux, Hyper-V on Windows and HyperKit on macOS to run the VM with minimal overhead. It can also use VirtualBox on Windows and macOS. Multipass will fetch images for you and keep them up to date. [more [https://github.com/canonical/multipass](https://github.com/canonical/multipass)]

Launch an ubuntu VM on you laptop with multipass 

    $ multipass launch --name k8master --cpus 2 --mem 3g --disk 20g 20.04
    $ multipass connect k8master

## Remove Taint from Master k8s node 
By Default the pods are not schudeled on Master Node, If you want to schedule onto master node, you need remove taint in master node.

List all taints on kubernetes nodes

    $ kubectl get nodes -o json | jq '.items[].spec.taints'

Remove taint from master

    $ kubectl taint nodes master  node-role.kubernetes.io/master:NoSchedule-

You can re-Taint the master again 

    $ kubectl taint nodes master  node-role.kubernetes.io/master:NoSchedule


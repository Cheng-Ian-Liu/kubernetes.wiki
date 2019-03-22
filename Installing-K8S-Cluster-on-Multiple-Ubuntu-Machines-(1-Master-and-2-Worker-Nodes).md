Recently I have been experimenting with K8S cluster setup on my lab machines by following K8S documentation and some great online tutorials (reference below). Here are my installation steps, which include some issues that I ran into and how I solved them. Would like to share with folks.

## Environment

 * Three Ubuntu 16.04 VMs running on VirtualBox hypervisor environment on top of a powerful TensorBook laptop (6 pCPU/12vCPU, 32G RAM)
 * Each Ubuntu VM has 2 vCPUs, 8G RAM, 60G Storage, 3 vNIC (one NAT (for Internet), one Bridged (for Management Interface), and one Internal Network (for inter-VM communication))

## Pre-Installation Steps On Both Master & Slaves/Workers (To Install Kubernetes)

The following steps have to be executed on both the master and node machines. Let’s call the the master as 'k8smaster' and node as 'k8sworker1' and 'k8sworker2'. 

    $ sudo su
    # apt-get update

Next, we have to turn off the swap space because Kubernetes will start throwing random errors otherwise. After that you need to open the ‘fstab’ file and comment out the last line which has mention of swap partition.

    # swapoff -a
    # vim /etc/fstab

If you did not name the 3 VMs properly when you created them, you can always change their names using the command below

    [Optional] # vim /etc/hostname

Note down the IP addresses of the 3 VMs which you would like to use for inter-VM (inter-node) communication, in my case, it is the 3rd vNIC interface (VirtualBox internal network) I created. Now go to the ‘hosts’ file on both the master and worker nodes and add an entry specifying their respective IP addresses along with their names ‘k8smaster’ and ‘k8sworker1’, ‘k8sworker2’. This is used for referencing them in the cluster. 

    # vim /etc/hosts

Should look like this (Master node as an example, do the same for all other nodes)

    # cat /etc/hosts
    127.0.0.1       localhost
    127.0.1.1       k8smaster
    20.0.1.2        k8smaster    <----- added
    20.0.1.3        k8sworker1   <----- added
    20.0.1.4        k8sworker2   <----- added
    # The following lines are desirable for IPv6 capable hosts
    ::1     ip6-localhost ip6-loopback
    ...
    ...

Also make sure these interfaces's IP addresses are fixed (manually assigned), instead of DHCP assigned. That's part of the reason why I used the 3rd vNIC interface (internal network) as the inter-node communication interface.

Install open-ssh server

     # apt-get install openssh-server  

Install Docker

     # apt-get update 
     # apt-get install -y docker.io

Next we have to install these 3 essential components for setting up Kubernetes environment: **kubeadm, kubectl, and kubelet**.

Run the following commands before installing the Kubernetes environment.

    # apt-get update && apt-get install -y apt-transport-https curl
    # curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
    # cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
    deb http://apt.kubernetes.io/ kubernetes-xenial main
    EOF
    # apt-get update

Now its time to install the 3 essential components. **Kubelet** is the lowest level component in Kubernetes. It’s responsible for what’s running on an individual machine. **Kuebadm** is used for administrating the Kubernetes cluster. **Kubectl **is used for controlling the configurations on various nodes inside the cluster.

    # apt-get install -y kubelet kubeadm kubectl 

Next, we will change the configuration file of Kubernetes a little bit. Run the following command:

    # vim /etc/systemd/system/kubelet.service.d/10-kubeadm.conf

This will open a text editor, enter the following line after the last “Environment Variable”:

    Environment="cgroup-driver=systemd/cgroup-driver=cgroupfs"

### [Special Attention]  
Make sure all 3 VMs can pull images from Docker Hub, by testing pulling a hello-world image from Docker Hub

    # Docker pull hello-world

If you cannot access Docker hub, check your Internet access. If Internet access is Ok, but just Docker pull not working, please add nameservers in the /etc/resolve.conf file

    # vim /etc/resolv.conf

Add the following two lines in the file

	nameserver 8.8.8.8
	nameserver 8.8.4.4

Then run the following to restart docker

    sudo systemctl daemon-reload 
    sudo systemctl restart docker
    sudo systemctl status docker


Huuray! You have successfully installed Kubernetes environment on all the machines now!

As of now, only the Kubernetes environment has been setup. But now, it is time to install Kubernetes completely, by moving onto the next 2 phases, where we will individually set the configurations in all the machines.

## Steps on Master Node Only (pay attention, quite a lot changed from Tutorial)

We will now start our Kubernetes cluster from the master’s machine. Since I used Flannel CNI instead of Calico CNI for networking, we need to set /proc/sys/net/bridge/bridge-nf-call-iptables to 1 by running 

    # sysctl net.bridge.bridge-nf-call-iptables=1 

to pass bridged IPv4 traffic to iptables’ chains. This is a requirement for some CNI plugins to work, for more information please see [https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/#pod-network](https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/#pod-network)

Now run the following command to initiate the cluster using kubeadm (an administration tool by K8S). Note that the --pod-network-cidr=10.244.0.0/16 is required by Flannel CNI. Calico will use a different subnet.

    # kubeadm init --apiserver-advertise-address=<ip-address-of-k8smaster-vm> --pod-network-cidr=10.244.0.0/16

This command can take some time to run. After successfully running the above command, do two things 

(1) note down the final section of the output where it says: "you can now join any number of machines by running the following command on each node as root". You need this at later steps for Worker Node to join the cluster.

    [Just For Example, Do Not Copy] kubeadm join 20.0.1.2:6443 --token 5o0l5u.dqt17heerrluxwgm --discovery-token-ca-cert-hash sha256:9e52ab903234baa0c1ff8dabde48ec0dc34f5222dcde34a722f20c4e23461710

(2) run the following commands mentioned from the above output as a non-root user. These commands allow a non-root user to use the kubectl tool for configuring the cluster.

    # Ctrl + C to exit root user
    $ mkdir -p $HOME/.kube
    $ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    $ sudo chown $(id -u):$(id -g) $HOME/.kube/config

To verify, if kubectl is working or not, run the following command. 

    $ kubectl get pods -o wide --all-namespaces

You should see several system pods already running. But CoreDNS Pod is not running, because it is waiting for the CNI networking pod to be instantiated.

To install the Flannel pod network, run the following command:

    $ kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/a70459be0084506e4ec919aa1c114638878db11b/Documentation/kube-flannel.yml

After some time, you will notice that all pods shift to the running state

Next, we will install the dashboard. To install the Dashboard, run the following command: (tutorial used an obsolete .yaml link)

    $ kubectl create -f https://raw.githubusercontent.com/kubernetes/dashboard/master/aio/deploy/recommended/kubernetes-dashboard.yaml  

After a couple of minutes, your dashboard is now ready with it’s the pod in the running state.

By default dashboard will not be visible on the Master VM. Run the following command in the command line to open a proxy to allow access

    $ kubectl proxy

This command will take a terminal, so you need to open a new terminal

To view the dashboard in the browser, navigate to the following address in the browser of your Master VM: 

    http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/

You will then be prompted with this page, to enter the credentials:

In this step, we will create the service account for the dashboard and get it’s credentials for the token

Run the following commands:

This command will create a service account for dashboard in the default namespace

    $ kubectl create serviceaccount dashboard -n default

This command will add the cluster binding rules to your dashboard account

    $ kubectl create clusterrolebinding dashboard-admin -n default \
      --clusterrole=cluster-admin \
      --serviceaccount=default:dashboard

This command will give you the token required for your dashboard login

    $ kubectl get secret $(kubectl get serviceaccount dashboard -o jsonpath="{.secrets[0].name}") -o jsonpath="{.data.token}" | base64 --decode

You should get the token like this:

    [example only, do not copy] eyJhbGciOiJSUzI1NiIsImtpZCI6IiJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJkZWZhdWx0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZWNyZXQubmFtZSI6ImRhc2hib2FyZC10b2tlbi03cGw0biIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50Lm5hbWUiOiJkYXNoYm9hcmQiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiJhNzYxYzQ0NS0zZjhkLTExZTktYWFiOS0wODAwMjc4MmJhYWIiLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6ZGVmYXVsdDpkYXNoYm9hcmQifQ.XtX-ocOMrO2VPvNkeUCgOVz0uA125SmXen9F4GYtH0JJU1_sI4hBfXA04u492n-jDd6WA4-_uBFhdecjK2L-ocY25QJJoaZ2W8Ofe2t1kn8U1mt-JwSxq_6c_Q7NSkzISHXld-TGDNffZg0y8avaU3NEUhzXueQ2NDM4E6B0cxw9zix0BhHJm9RfavGYsIw8f4_RpOsctM3G21FqJHFLFC9gWFSQa_9QdjtgChy81hL2EfMhU6keMu6lcZEPT7QUhQY-Vj5mb-elfFZefOHk4ihVXlOYDddwJ9CgE9XNXDtXHHPZv58QLS5y9b4m4BA4o4qA__opXgBJNAAmhFgIcg

And copy the token to the dashboard login page to log in. Now you should have successfully logged into your dashboard! You can use Dashboard to monitor your cluster's status.

## Steps For Worker Nodes Only (k8sworker 1 and k8sworker2)

Again we need to set /proc/sys/net/bridge/bridge-nf-call-iptables to 1 by running 

    $ sudo su
    # sysctl net.bridge.bridge-nf-call-iptables=1 

Then check if a 10-flannel.conflist file has been placed in the /etc/cni/net.d folder. Since this file will be needed when the worker node joins the cluster, and flannel cni pod got installed on worker nodes. [see this issue report: [https://github.com/rancher/rancher/issues/13484](https://github.com/rancher/rancher/issues/13484)]

    # cd /etc/cni/net.d

If no files there or even the folder does not exist. Run the following to create the 10-flannel.conflist and place it under the /etc/cni/net.d folder

    # mkdir -p /etc/cni/net.d
    # cat > /etc/cni/net.d/10-flannel.conflist <<EOF
    {
        "name": "cbr0",
        "plugins": [
            {
                "type": "flannel",
                "delegate": {
                    "hairpinMode": true,
                    "isDefaultGateway": true
                }
            },
            {
                "type": "portmap",
                "capabilities": {
                    "portMappings": true
                }
            }
        ]
    }
    EOF

Then the worker node is ready to join the cluster. Copy the "kubeadm join ..." command you saved earlier

    [example, do not copy directly] kubeadm join 20.0.1.2:6443 --token 5o0l5u.dqt17heerrluxwgm --discovery-token-ca-cert-hash sha256:9e52ab903234baa0c1ff8dabde48ec0dc34f5222dcde34a722f20c4e23461710

Then go back to Master Node and check the status. It may take a few minutes for the worker node to fully join the cluster (both Kubeproxy and Flannel pod are instantiated).

Bingo! If you get the following pod status, that means your one-master, two-worker cluster is set up successfully. You can also view your K8S dashboard to see more details.

<pre><code>ubuntu@k8smaster:~$ kubectl get pod -o wide --all-namespaces
NAMESPACE     NAME                                   READY   STATUS    RESTARTS   AGE     IP           NODE         NOMINATED NODE   READINESS GATES
kube-system   coredns-86c58d9df4-l6vbp               1/1     Running   0          7h6m    10.244.0.2   k8smaster    <none>           <none>
kube-system   coredns-86c58d9df4-sfj44               1/1     Running   0          7h6m    10.244.0.3   k8smaster    <none>           <none>
kube-system   etcd-k8smaster                         1/1     Running   0          7h5m    20.0.1.2     k8smaster    <none>           <none>
kube-system   kube-apiserver-k8smaster               1/1     Running   0          7h5m    20.0.1.2     k8smaster    <none>           <none>
kube-system   kube-controller-manager-k8smaster      1/1     Running   0          7h5m    20.0.1.2     k8smaster    <none>           <none>
kube-system   kube-flannel-ds-amd64-9jmgv            1/1     Running   2          5h56m   20.0.1.3     k8sworker1   <none>           <none>
kube-system   kube-flannel-ds-amd64-b4t8l            1/1     Running   0          7h4m    20.0.1.2     k8smaster    <none>           <none>
kube-system   kube-flannel-ds-amd64-gxgd6            1/1     Running   2          109m    20.0.1.4     k8sworker2   <none>           <none>
kube-system   kube-proxy-m2lk8                       1/1     Running   0          5h56m   20.0.1.3     k8sworker1   <none>           <none>
kube-system   kube-proxy-pcpmr                       1/1     Running   0          7h6m    20.0.1.2     k8smaster    <none>           <none>
kube-system   kube-proxy-svjc5                       1/1     Running   0          109m    20.0.1.4     k8sworker2   <none>           <none>
kube-system   kube-scheduler-k8smaster               1/1     Running   0          7h5m    20.0.1.2     k8smaster    <none>           <none>
kube-system   kubernetes-dashboard-57df4db6b-bcmkv   1/1     Running   0          7h1m    10.244.0.4   k8smaster    <none>           <none>
</code></pre>
    
## Debug Tricks

* Check Node High-Level Status

<pre><code>ubuntu@k8smaster:~$ kubectl get nodes

NAME         STATUS   ROLES    AGE     VERSION
k8smaster    Ready    master   7h11m   v1.13.4
k8sworker1   Ready    <none>   6h1m    v1.13.4
k8sworker2   Ready    <none>   114m    v1.13.4
</code></pre>

* Check Node Detailed Status

<pre><code>ubuntu@k8smaster:~$ kubectl describe node/k8sworker1

Name:               k8sworker1
Roles:              <none>
Labels:             beta.kubernetes.io/arch=amd64
                    beta.kubernetes.io/os=linux
                    kubernetes.io/hostname=k8sworker1
Annotations:        flannel.alpha.coreos.com/backend-data: {"VtepMAC":"5a:f4:fb:06:bf:1a"}
                    flannel.alpha.coreos.com/backend-type: vxlan
                    flannel.alpha.coreos.com/kube-subnet-manager: true
                    flannel.alpha.coreos.com/public-ip: 10.0.2.15
                    kubeadm.alpha.kubernetes.io/cri-socket: /var/run/dockershim.sock
                    node.alpha.kubernetes.io/ttl: 0
                    volumes.kubernetes.io/controller-managed-attach-detach: true
CreationTimestamp:  Tue, 05 Mar 2019 16:26:24 -0600
Taints:             <none>
Unschedulable:      false
Conditions:
  Type             Status  LastHeartbeatTime                 LastTransitionTime                Reason                       Message
  ----             ------  -----------------                 ------------------                ------                       -------
  MemoryPressure   False   Tue, 05 Mar 2019 22:28:53 -0600   Tue, 05 Mar 2019 20:26:51 -0600   KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure     False   Tue, 05 Mar 2019 22:28:53 -0600   Tue, 05 Mar 2019 20:26:51 -0600   KubeletHasNoDiskPressure     kubelet has no disk pressure
  PIDPressure      False   Tue, 05 Mar 2019 22:28:53 -0600   Tue, 05 Mar 2019 20:26:51 -0600   KubeletHasSufficientPID      kubelet has sufficient PID available
  Ready            True    Tue, 05 Mar 2019 22:28:53 -0600   Tue, 05 Mar 2019 20:28:52 -0600   KubeletReady                 kubelet is posting ready status. AppArmor enabled
Addresses:
  InternalIP:  20.0.1.3
  Hostname:    k8sworker1
Capacity:
 cpu:                4
 ephemeral-storage:  60809268Ki
 hugepages-2Mi:      0
 memory:             8069636Ki
 pods:               110
Allocatable:
 cpu:                4
 ephemeral-storage:  56041821297
 hugepages-2Mi:      0
 memory:             7967236Ki
 pods:               110
System Info:
 Machine ID:                 153bd14a3e944762a552ae104fe8c216
 System UUID:                5B08BE38-7D9C-4671-B958-63CEE3BE7899
 Boot ID:                    d71d62b5-7a66-4ef1-bee7-efa9aebb5a8a
 Kernel Version:             4.15.0-29-generic
 OS Image:                   Ubuntu 16.04.5 LTS
 Operating System:           linux
 Architecture:               amd64
 Container Runtime Version:  docker://18.6.1
 Kubelet Version:            v1.13.4
 Kube-Proxy Version:         v1.13.4
PodCIDR:                     10.244.1.0/24
Non-terminated Pods:         (2 in total)
  Namespace                  Name                           CPU Requests  CPU Limits  Memory Requests  Memory Limits  AGE
  ---------                  ----                           ------------  ----------  ---------------  -------------  ---
  kube-system                kube-flannel-ds-amd64-9jmgv    100m (2%)     100m (2%)   50Mi (0%)        50Mi (0%)      6h2m
  kube-system                kube-proxy-m2lk8               0 (0%)        0 (0%)      0 (0%)           0 (0%)         6h2m
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests   Limits
  --------           --------   ------
  cpu                100m (2%)  100m (2%)
  memory             50Mi (0%)  50Mi (0%)
  ephemeral-storage  0 (0%)     0 (0%)
Events:              <none>
</code></pre>


* Read Node's Detailed Real-Time Log

Log in at the corresponding worker node which you want to inspect its log, and run the following command (journalctl, -f means starts from latest log):

    ubuntu@k8sworker2:~$ journalctl -f
    -- Logs begin at Mon 2019-03-04 18:49:23 CST. --
    Mar 05 21:16:33 k8sworker2 kernel: input: VirtualBox USB Tablet as /devices/pci0000:00/0000:00:06.0/usb1/1-1/11:1.0/0003:80EE:0021.0005/input/input11
    Mar 05 21:16:33 k8sworker2 kernel: hid-generic 0003:80EE:0021.0005: input,hidraw0: USB HID v1.10 Mouse [VirtualBox USB Tablet] on usb-0000:00:06.0-1/input0

   
    
# Reference:
(Website Link: [https://www.edureka.co/blog/install-kubernetes-on-ubuntu](https://www.edureka.co/blog/install-kubernetes-on-ubuntu)
Video Link: [https://www.youtube.com/watch?v=UWg3ORRRF60](https://www.youtube.com/watch?v=UWg3ORRRF60)). 
But since the K8S version has been changed (1.11 to latest 1.13) from the online tutorial, there were several issues I encountered while following the online tutorial, so please follow my steps in this wiki page, and pay special attention to the steps that I highlighted.

Recently I am experimenting with K8S installation by following this great tutorial online (Website Link: [https://www.edureka.co/blog/install-kubernetes-on-ubuntu](https://www.edureka.co/blog/install-kubernetes-on-ubuntu), Video Link: [https://www.youtube.com/watch?v=UWg3ORRRF60](https://www.youtube.com/watch?v=UWg3ORRRF60)). But since the K8S version has been changed, I had encountered numerous issues before I finally set up a one-master, two-worker cluster. Here would like to share my experience.

* Environment

  * Three Ubuntu 16.04 VMs running on VirtualBox hypervisor environment on top of a powerful TensorBook laptop (6 pCPU/12vCPU, 32G RAM)
  * Each Ubuntu VM has 2 vCPUs, 8G RAM, 60G Storage, 3 vNIC (one NAT (for Internet), one Bridged (for Management Interface), and one Internal Network (for inter-VM communication))




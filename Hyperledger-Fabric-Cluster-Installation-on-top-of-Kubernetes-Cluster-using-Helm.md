# Pre-req:
Please follow my previous article to set up a K8S cluster: 

# Helm Installation

Please refer to the official document: https://docs.helm.sh/using_helm/#installing-helm

## Introduction of Helm

Helm is a package manager for Kubernetes. It simplifies the deployment and management of Kubernetes applications. Helm has three important concepts:

* **Chart**: defines a package format that can be deployed on Kubernetes. A Chart contains a set of files that describe Kubernetes related resources.
* **Config**: used to store the configuration information of the software, used together with Chart to create a Release.
* **Release**: a running instance of a Chart.

Helm consists of two important functional components: the Helm Client and the Tiller Server.

* **Helm Client** is a command-line tool for end users. It is used primarily for developing local charts, managing Chart repositories, and interacting with Tiller Server.
* **Tiller Server** is installed in the Kubernetes cluster. It accepts requests from the Helm Client and interacts with the Kubernetes API Server, including responding to Helm Client requests, combining Chart and Config to create Releases, installing Charts into Kubernetes and keeping track of status.

# Preparing a NFS server



# Reference:
* https://www.think-foundry.com/hyperledger-fabric-deployment-using-helm-chart/
* https://vitux.com/install-nfs-server-and-client-on-ubuntu/
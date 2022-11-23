# K3s installation
K3s - is known as Lightweight Kubernetes, it is easy to install, only requires less than 100MB.

K3s is great for :
*  Edge
*  IoT
*  CI
*  Development
*  ARM
* Embedding K8s
* Situation where a PhD in K8s clusterology is infeasible
What is K3s? It is fully compliant with Kubernetes distribution with the following changes :

It is packaged as a single binary
It adds support for sqlite3 as the default storage backend. Etcd3, MySQL, and Postgres are also supported.
It wraps Kubernetes and other components in a single, simpler launcher.
It is secure by default with reasonable defaults for lightweight environments.
It has minimal to no OS dependencies (just a sane kernel and cgroup mounts needed).
It eliminates the need to expose a port on Kubernetes worker nodes for the kubelet API by exposing this API to the Kubernetes control plane nodes over a WebSocket tunnel.
Why use K3s?

**Perfect for Edge**

K3s is a highly available, certified Kubernetes distribution that can run in unattended, resource-constrained locations or inside IoT devices.

**Simplified & Secure**

This 60MB binary package simplifies the installation, configuration, and auto-update of production Kubernetes clusters by reducing dependencies and steps.

**Optimized for ARM**

There are binaries and multiarch images available for both ARM64 and ARMv7. It works well on anything from a Raspberry Pi to an AWS a1.4xlarge 32GB server.

Before Installing K3s make sure to meet the Requirements for a successful installation. Please see **https://docs.k3s.io/installation/requirements** - to check the full documentation of K3s requirement

Quick Start - Install Script

The **install.sh ** script provides a convenient way to download K3s and add a service to systemd or openrc.

To install k3s as a service, run :

**curl -sfl https://get.k3s.io/ | sh -**

A kubeconfig file is written to /etc/rancher/k3s/k3s.yaml the service is automatically started or restarted. The install script will install k3s and additional utilities, such as kubectl,** crictl**, k3s-killall.sh and k3s-uninstall.sh , for example:

**sudo kubectl get nodes**

K3s_TOKEN is created to /var/lib/rancher/k3s/server/node-token on your server. To install on worker nodes, pass K3s_URL along with K3s_TOKEN or K3s_CLUSTER_SECRET environment variables, for example:

**curl -sfl https://get.k3s.io/ | K3S_URL=https://myserver:6443/ K3S_TOKEN=XXX sh -**

MANUAL DOWNLOAD

Download K3s from the latest release, X86_64, armhf,arm64 and S390x are supported.
Run the server.
**sudo k3s server &**

Kubeconfig is written to /etc/rancher/k3s/k3s.yaml
**sudo k3s kubectl get nodes**

On a different node run the below. NODE_TOKEN comes from
/var/lib/rancher/k3s/server/node-token on your server
**sudo k3s agent --server htpps://myserver:6443 --token ${NODE_TOKEN}**



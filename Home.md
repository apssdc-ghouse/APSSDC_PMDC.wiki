**# Kubernetes Installation:**
Kubernetes works in server-client setup, 
## Deployment on CentOS 7
We will need 3 servers, running on CentOS 7.1 64 bit with minimal install. All components are available directly from the CentOS extras repository which is enabled by default. 

**## # Kubernetes has several components:**

etcd - A highly available key-value store for shared configuration and service discovery.
flannel - An etcd backed network fabric for containers.
kube-apiserver - Provides the API for Kubernetes orchestration.
kube-controller-manager - Enforces Kubernetes services.
kube-scheduler - Schedules containers on hosts.
kubelet - Processes a container manifest so the containers are launched according to how they are described.
kube-proxy - Provides network proxy services.

**Note: We will call server as master and clients/clusters as minion

**Prerequisites:**
1. Disable iptables on each node to avoid conflicts with Docker iptables rules:
   1. $ systemctl stop firewalld
   2. $ systemctl disable firewalld

2. Install NTP and make sure it is enabled and running:
   1. $ yum -y install ntp
   2. $ systemctl start ntpd
   3. $ systemctl enable ntpd

**Setting up the Kubernetes Master**### 
1. Install etcd and Kubernetes through yum:
   1.$ yum -y install etcd kubernetes

2. Configure etcd to listen to all IP addresses inside /etc/etcd/etcd.conf. Ensure the following lines are uncommented, and assign the following values:
   1 ETCD_NAME=default
   2 ETCD_DATA_DIR="/var/lib/etcd/default.etcd"
   3 ETCD_LISTEN_CLIENT_URLS="http://0.0.0.0:2379"
   4 ETCD_ADVERTISE_CLIENT_URLS="http://localhost:2379"

3. Configure Kubernetes API server inside /etc/kubernetes/apiserver. Ensure the following lines are uncommented, and assign the following values:

   1 KUBE_API_ADDRESS="--address=0.0.0.0"
   2 KUBE_API_PORT="--port=8080"
   3 KUBELET_PORT="--kubelet_port=10250"
   4 KUBE_ETCD_SERVERS="--etcd_servers=http://127.0.0.1:2379"
   5 KUBE_SERVICE_ADDRESSES="--service-cluster-ip-range=10.254.0.0/16"
   6 KUBE_ADMISSION_CONTROL="-- admission_control=NamespaceLifecycle,NamespaceExists,LimitRanger,SecurityContextDeny,ResourceQuota"
   7 KUBE_API_ARGS=""

4. Start and enable etcd, kube-apiserver, kube-controller-manager and kube-scheduler:

  1. $ for SERVICES in etcd kube-apiserver kube-controller-manager kube-scheduler; do
  2. systemctl restart $SERVICES
  3. systemctl enable $SERVICES
  4. systemctl status $SERVICES 
done
5. Define flannel network configuration in etcd. This configuration will be pulled by flannel service on minions:

1
$ etcdctl mk /atomic.io/network/config '{"Network":"172.17.0.0/16"}'
6. At this point, we should notice that nodes' status returns nothing because we haven’t started any of them yet:

1
2
$ kubectl get nodes
NAME             LABELS              STATUS


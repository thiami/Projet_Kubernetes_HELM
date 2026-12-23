# -*- mode: ruby -*-
# vi: set ft=ruby :

# Cluster Kubernetes (kubeadm) : 1 master + 2 workers
# Prérequis : VirtualBox + Vagrant, ~6 Go de RAM libre
#
# Utilisateur "ibra" (mot de passe : ibra) créé sur chaque VM, avec sudo sans mot de passe
# et kubectl configuré. Connexion :
#   vagrant ssh k8s-master -- -l ibra
#   ssh ibra@192.168.56.101        (mot de passe : ibra)

K8S_VERSION = "1.31"            # branche des paquets pkgs.k8s.io
POD_CIDR    = "10.244.0.0/16"   # attendu par flannel
BOX         = "bento/ubuntu-22.04"
USER_NAME   = "ibra"

MASTER_IP = "192.168.56.101"
WORKERS = {
  "k8s-worker1" => "192.168.56.102",
  "k8s-worker2" => "192.168.56.103",
}

# ---------------------------------------------------------------------------
# Script commun (master + workers)
# args : $1 = IP du nœud, $2 = nom d'utilisateur, $3 = version k8s,
#        $4 = IP master, $5.. = "ip=nom" des workers
# ---------------------------------------------------------------------------
COMMON = <<-'SCRIPT'
set -euxo pipefail
NODE_IP="$1"
USER_NAME="$2"
K8S_VERSION="$3"
MASTER_IP="$4"
shift 4
export DEBIAN_FRONTEND=noninteractive

# 1. Utilisateur applicatif (sudo sans mot de passe, clé SSH de vagrant, mot de passe = nom)
if ! id -u "$USER_NAME" >/dev/null 2>&1; then
  useradd -m -s /bin/bash -G sudo "$USER_NAME"
fi
echo "${USER_NAME}:${USER_NAME}" | chpasswd
echo "${USER_NAME} ALL=(ALL) NOPASSWD:ALL" >"/etc/sudoers.d/90-${USER_NAME}"
chmod 440 "/etc/sudoers.d/90-${USER_NAME}"
mkdir -p "/home/${USER_NAME}/.ssh"
cp /home/vagrant/.ssh/authorized_keys "/home/${USER_NAME}/.ssh/authorized_keys"
chown -R "${USER_NAME}:${USER_NAME}" "/home/${USER_NAME}/.ssh"
chmod 700 "/home/${USER_NAME}/.ssh"
chmod 600 "/home/${USER_NAME}/.ssh/authorized_keys"
echo "PasswordAuthentication yes" >/etc/ssh/sshd_config.d/01-password.conf
systemctl restart ssh

# 2. Résolution des noms entre nœuds
sed -i '/k8s-/d' /etc/hosts
echo "${MASTER_IP} k8s-master" >>/etc/hosts
for entry in "$@"; do
  echo "${entry%%=*} ${entry##*=}" >>/etc/hosts
done

# 3. Désactiver le swap (obligatoire pour kubelet)
swapoff -a
sed -i '/ swap / s/^/#/' /etc/fstab

# 4. Modules noyau + sysctl
cat >/etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
modprobe overlay
modprobe br_netfilter

cat >/etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sysctl --system >/dev/null

# 5. containerd (avec SystemdCgroup)
apt-get update
apt-get install -y containerd apt-transport-https ca-certificates curl gpg
mkdir -p /etc/containerd
containerd config default >/etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl restart containerd
systemctl enable containerd

# 6. kubeadm, kubelet, kubectl + dépendances exigées par kubeadm (conntrack, socat, ebtables)
mkdir -p /etc/apt/keyrings
curl -fsSL "https://pkgs.k8s.io/core:/stable:/v${K8S_VERSION}/deb/Release.key" \
  | gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v${K8S_VERSION}/deb/ /" \
  >/etc/apt/sources.list.d/kubernetes.list
apt-get update
apt-get install -y kubelet kubeadm kubectl conntrack socat ebtables ethtool
apt-mark hold kubelet kubeadm kubectl

# 7. Forcer l'IP du réseau privé (sinon kubelet prend l'IP NAT 10.0.2.15)
echo "KUBELET_EXTRA_ARGS=--node-ip=${NODE_IP}" >/etc/default/kubelet
systemctl enable kubelet
SCRIPT

# ---------------------------------------------------------------------------
# Script master : kubeadm init + flannel + export de la commande join
# args : $1 = IP master, $2 = pod CIDR, $3 = utilisateur
# ---------------------------------------------------------------------------
MASTER = <<-'SCRIPT'
set -euxo pipefail
MASTER_IP="$1"
POD_CIDR="$2"
USER_NAME="$3"

# Supprimer un ancien join.sh (cluster précédent)
rm -f /vagrant/join.sh

if [ ! -f /etc/kubernetes/admin.conf ]; then
  kubeadm config images pull
  kubeadm init \
    --apiserver-advertise-address="${MASTER_IP}" \
    --pod-network-cidr="${POD_CIDR}" \
    --node-name k8s-master
fi

# kubectl pour root, vagrant et l'utilisateur applicatif
for home in /root /home/vagrant "/home/${USER_NAME}"; do
  mkdir -p "${home}/.kube"
  cp -f /etc/kubernetes/admin.conf "${home}/.kube/config"
done
chown -R vagrant:vagrant /home/vagrant/.kube
chown -R "${USER_NAME}:${USER_NAME}" "/home/${USER_NAME}/.kube"

export KUBECONFIG=/etc/kubernetes/admin.conf

# CNI flannel, en forçant l'interface eth1 (réseau privé)
curl -fsSL https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml -o /tmp/kube-flannel.yml
sed -E -i 's/^( *)- --kube-subnet-mgr/&\n\1- --iface=eth1/' /tmp/kube-flannel.yml
kubectl apply -f /tmp/kube-flannel.yml

# Commande join partagée avec les workers via /vagrant
kubeadm token create --print-join-command >/vagrant/join.sh
chmod +x /vagrant/join.sh
SCRIPT

# ---------------------------------------------------------------------------
# Script worker : attend join.sh puis rejoint le cluster
# ---------------------------------------------------------------------------
WORKER = <<-'SCRIPT'
set -euxo pipefail
if [ -f /etc/kubernetes/kubelet.conf ]; then
  echo "Nœud déjà joint au cluster"
  exit 0
fi
for i in $(seq 1 90); do
  [ -f /vagrant/join.sh ] && break
  sleep 5
done
[ -f /vagrant/join.sh ] || { echo "join.sh introuvable : le master est-il prêt ?"; exit 1; }
bash /vagrant/join.sh
SCRIPT

# Arguments "ip=nom" passés aux scripts pour remplir /etc/hosts
HOSTS_ARGS = WORKERS.map { |name, ip| "#{ip}=#{name}" }

Vagrant.configure("2") do |config|
  config.vm.box = BOX
  config.vm.box_check_update = false

  # --- Master ---
  config.vm.define "k8s-master", primary: true do |master|
    master.vm.hostname = "k8s-master"
    master.vm.network :private_network, ip: MASTER_IP

    master.vm.provider :virtualbox do |v|
      v.name   = "k8s-master"
      v.memory = 2048
      v.cpus   = 2
      v.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
    end

    master.vm.provision "shell", inline: COMMON,
      args: [MASTER_IP, USER_NAME, K8S_VERSION, MASTER_IP] + HOSTS_ARGS
    master.vm.provision "shell", inline: MASTER,
      args: [MASTER_IP, POD_CIDR, USER_NAME]
  end

  # --- Workers ---
  WORKERS.each do |name, ip|
    config.vm.define name do |node|
      node.vm.hostname = name
      node.vm.network :private_network, ip: ip

      node.vm.provider :virtualbox do |v|
        v.name   = name
        v.memory = 2048
        v.cpus   = 2
        v.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
      end

      node.vm.provision "shell", inline: COMMON,
        args: [ip, USER_NAME, K8S_VERSION, MASTER_IP] + HOSTS_ARGS
      node.vm.provision "shell", inline: WORKER
    end
  end
end

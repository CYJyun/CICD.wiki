参考文档
https://kubernetes.io/zh/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

https://blog.csdn.net/shenhonglei1234/article/details/111415835?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522163653366016780271530047%2522%252C%2522scm%2522%253A%252220140713.130102334.pc%255Fall.%2522%257D&request_id=163653366016780271530047&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~first_rank_ecpm_v1~rank_v31_ecpm-2-111415835.first_rank_v2_pc_rank_v29&utm_term=ubuntu+k8s+1.21%E9%9B%86%E7%BE%A4%E5%AE%89%E8%A3%85&spm=1018.2226.3001.4187


Ubuntu20版本的安装 k8s
https://blog.csdn.net/m0_57053326/article/details/120136621?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522163670436116780262575930%2522%252C%2522scm%2522%253A%252220140713.130102334.pc%255Fall.%2522%257D&request_id=163670436116780262575930&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~first_rank_ecpm_v1~rank_v31_ecpm-5-120136621.first_rank_v2_pc_rank_v29&utm_term=ubuntu20.4+k8s%E5%AE%89%E8%A3%85%E9%83%A8%E7%BD%B2%E6%AD%A5%E9%AA%A4&spm=1018.2226.3001.4187

1.准备环境
 3个master+3个slave
 Ubuntu20.04
 8CPU  32G   
 /根卷 100
 命名规则
 das1k8s-master-001-cyj  
 das1k8s-master-002-cyj 
 das1k8s-master-003-cyj  
 das1k8s-slave-001-cyj   
 das1k8s-slave-002-cyj  
 das1k8s-slave-003-cyj  
 
sudo hostnamectl set-hostname das1k8s-master-003-cyj
 sudo hostnamectl set-hostname das1k8s-slave-003-cyj
 
cat > /etc/hosts <<EOF
10.4.175.56  das1k8s-master-001-cyj
10.4.175.198 das1k8s-master-002-cyj
10.4.175.61  das1k8s-master-003-cyj
10.4.175.45  das1k8s-slave-001-cyj
10.4.175.254 das1k8s-slave-002-cyj
10.4.175.24  das1k8s-slave-003-cyj
EOF 

检查版本
lsb_release -a
 
1.关闭swap分区
  swapoff -a   临时关闭
  cat /proc/swaps  
  vim /etc/fstab 
    #注释掉swap那一行，每台机器都要配置

 
检查网络流量
ubuntu@ip-10-4-175-214:~$ sudo cat /sys/class/dmi/id/product_uuid
ec26080e-2256-349e-e569-7e82209c0a60

关闭防火墙
sudo ufw disable
关交换分区
sudo swapoff -a上

修改主机名
sudo vim /etc/hostname
sudo hostnamectl set-hostname das1k8s-master-001-cyj

2.更改net.bridge.bridge-nf-call-iptables的值为1.（Ubuntu 20.04默认为1）
登陆root用户：
桥接的IPV4流量传递到iptables 的链
cat > /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl --system #生效
sysctl -p  查看

ID=`aws ec2 describe-instances --filter "Name=tag-value,Values=das1k8s-master-001-cyj" |grep "InstanceId" |awk -F\" '{print $4}'`

terraform_14 import aws_instance.das1k8s-master-001-cyj $ID

rmod -aG docker user_name

2.安装docker环境
 2.1卸载原有的
sudo apt-gety -y autoremove docker docker-ce docker-engine docker.io containerd runc
dpkg -l | grep docker
dpkg -l |grep ^rc|awk ‘{print $2}’ |sudo xargs dpkg -P 
sudo apt-get -y autoremove docker-ce-*
apt-get -y autoremove docker-compose
sudo rm -rf /etc/systemd/system/docker.service.d
sudo rm -rf /var/lib/docker
 2.2安装新的
sudo apt-get update
sudo apt-get -y install ca-certificates curl gnupg lsb-release
dpkg --print-architecture
echo  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get -y install docker-ce docker-ce-cli containerd.io
systemctl start docker 
systemctl enable docker


3.调整系统参数
3.1内核
内核调参部分
https://blog.csdn.net/u014459738/article/details/110477340?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522163712608316780271577818%2522%252C%2522scm%2522%253A%252220140713.130102334.pc%255Fall.%2522%257D&request_id=163712608316780271577818&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~first_rank_ecpm_v1~rank_v31_ecpm-4-110477340.first_rank_v2_pc_rank_v29&utm_term=Ubuntu+kubernetes&spm=1018.2226.3001.4187
调整内核参数，对于K8s
必备三调参数：开启bridge网桥模式，关闭ipv6协议
cat > kubernetes.conf << EOF
net.bridge.bridge-nf-call-iptables=1
net.bridge.bridge-nf-call-ip6tables=1
net.ipv4.ip_forward=1
net.ipv4.tcp_tw_recycle=0
vm.swappiness=0
vm.overcommit_memory=1
vm.panic_on_oom=0
fs.inotify.max_user_instances=8192
fs.inotify.max_user_watches=1048576
fs.file-max=52706963
fs.nr_open=52706963
net.ipv6.conf.all.disable_ipv6=1
net.netfilter.nf_conntrack_max=2310720
EOF
cp kubernetes.conf /etc/sysctl.d/kubernetes.conf
sysctl -p /etc/sysctl.d/kubernetes.conf  

3.2调整系统时区
# 设置系统时区为 中国/上海
timedatectl set-timezone Asia/Shanghai
# 将当前的UTC时间写入硬件时钟
timedatectl set-local-rtc 0
# 重启依赖于系统时间的服务
systemctl restart rsyslog
systemctl restart crond

3.3
echo "* soft nofile 655360" >> /etc/security/limits.conf
echo "* hard nofile 655360" >> /etc/security/limits.conf
echo "* soft nproc 655360"  >> /etc/security/limits.conf
echo "* hard nproc 655360"  >> /etc/security/limits.conf
echo "* soft  memlock  unlimited"  >> /etc/security/limits.conf
echo "* hard memlock  unlimited"  >> /etc/security/limits.conf
echo "DefaultLimitNOFILE=1024000"  >> /etc/systemd/system.conf 
echo "DefaultLimitNPROC=1024000"  >> /etc/systemd/system.conf

3.4换源
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo vim  /etc/apt/source.list
deb http://mirrors.aliyun.com/ubuntu/ focal main restricted
deb http://mirrors.aliyun.com/ubuntu/ focal-updates main restricted
deb http://mirrors.aliyun.com/ubuntu/ focal universe
deb http://mirrors.aliyun.com/ubuntu/ focal-updates universe
deb http://mirrors.aliyun.com/ubuntu/ focal multiverse
deb http://mirrors.aliyun.com/ubuntu/ focal-updates multiverse
deb http://mirrors.aliyun.com/ubuntu/ focal-backports main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ focal-security main restricted
deb http://mirrors.aliyun.com/ubuntu/ focal-security universe
deb http://mirrors.aliyun.com/ubuntu/ focal-security multiverse

  将当前用户加入docker用户组中，便于用户使用
  sudo use

kubeadm config images list --kubernetes-version=v1.22.1
k8s.gcr.io/kube-apiserver:v1.22.1
k8s.gcr.io/kube-controller-manager:v1.22.1
k8s.gcr.io/kube-scheduler:v1.22.1
k8s.gcr.io/kube-proxy:v1.22.1
k8s.gcr.io/pause:3.5
k8s.gcr.io/etcd:3.5.0-0
k8s.gcr.io/coredns/coredns:v1.8.4

4.安装kubelet=1.22.1-00 kubeadm=1.22.1-00 kubectl=1.22.1-00
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb http://apt.kubernetes.io/ kubernetes-xenial main
EOF
apt-get update
apt-get install -y kubelet=1.22.1-00 kubeadm=1.22.1-00 kubectl=1.22.1-00


apt-get update && apt-get install -y apt-transport-https
curl https://mirrors.aliyun.com/kubernetes/apt/doc/apt-key.gpg | apt-key add - 
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb https://mirrors.aliyun.com/kubernetes/apt/ kubernetes-xenial main
EOF  

apt-get update
apt-cache madison kubelet


# 配置自启动
sudo systemctl enable kubelet && sudo systemctl start kubelet


5.kubeadm初始化
命令中的各选项简单说明如下：
(1) --kubernetes-version选项的版本号用于指定要部署的Kubenretes程序版本，它需要与当前的kubeadm支持的版本保持一致；
(2) --pod-network-cidr选项用于指定分Pod分配使用的网络地址，它通常应该与要部署使用的网络插件（例如flannel、calico等）的默认设定保持一致，10.244.0.0/16是flannel默认使用的网络；
(3) --service-cidr用于指定为Service分配使用的网络地址，它由kubernetes管理，默认即为10.96.0.0/12；
(4) --apiserver-advertise-address 向集群成员通知 apiserver 消息的 IP 地址。这个地址必须能够被集群中其他成员访问。如果 IP 地址为空，将会使用 --bind-address，如果未指定 --bind-address，将会使用主机的默认接口地址。
(5) 最后一个选项“--ignore-preflight-errors=Swap”仅应该在未禁用Swap设备的状态下使用。
更多选项请参考官方文档：
https://kubernetes.io/zh/docs/reference/command-line-tools-reference/kube-apiserver

*****创建一个NLB，把3个master加入NLB后端，监听6443端口   
--control-plane-endpoint k8s-test-cluter-init-7b2571549d873550.elb.ap-southeast-1.amazonaws.com:6443 
--apiserver-advertise-address=10.4.175.56 （master节点）

#kubeadm init --kubernetes-version=1.22.1 --control-plane-endpoint k8s-test-cluter-init-7b2571549d873550.elb.ap-southeast-1.amazonaws.com:6443 --upload-certs --apiserver-advertise-address=10.4.175.56 --service-cidr=10.96.0.0/12 --pod-network-cidr=10.244.0.0/16 

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

You can now join any number of the control-plane node running the following command on each as root:

  kubeadm join k8s-test-cluter-init-7b2571549d873550.elb.ap-southeast-1.amazonaws.com:6443 --token fs7hoi.d3a0td998ski2ynq \
        --discovery-token-ca-cert-hash sha256:66b36f737264594cdfd731e9fa5f13a659e0f8e24577761c69e08173944671f2 \
        --control-plane --certificate-key 6980c530fdde5ce12ca4e8429a62b44ec38f271a531b10bb1584bb15a326ce5f

Please note that the certificate-key gives access to cluster sensitive data, keep it secret!
As a safeguard, uploaded-certs will be deleted in two hours; If necessary, you can use
"kubeadm init phase upload-certs --upload-certs" to reload certs afterward.

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join k8s-test-cluter-init-7b2571549d873550.elb.ap-southeast-1.amazonaws.com:6443 --token fs7hoi.d3a0td998ski2ynq \
        --discovery-token-ca-cert-hash sha256:66b36f737264594cdfd731e9fa5f13a659e0f8e24577761c69e08173944671f2


--------
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

6.下载flannel插件
下载flannel网络插件
在一个master节点
kubectl apply -f kube-flannel.yml
wget https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

kubectl restart kubelet

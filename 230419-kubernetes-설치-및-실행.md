### k8s 1.23.10

docker version : 23.1, container runtime(dockershim + docker Engine)

* 1.24 이후에는 dockershim not supported, container runtime : containerd only supported

### k8s 1.27.1

container runtime: containerd, **cri-dockerd**


# kubernetes 설치

## 사전 준비

### swap 기능 비활성화 하기
`swapoff -a`
`vi /etc/fstab` swap 부분에 # 주석처리

### br_netfilter Kernel Module 기능 켜기

`modprobe br_netfilter`

`echo '1' > /proc/sys/net/bridge/bridge-nf-call-iptables`

`vi /etc/sysctl.conf`

아래처럼 수정

`net.bridge.bridge-nf-call-iptables = 1`
`net.bridge.bridge-nf-call-ip6tables = 1`

그리고 reboot

## Kubernetes Repository 구성하기

### 수동으로 하기
`vi /etc/yum.repos.d/kubernetes.repo`

* 내용



`[kubernetes]`

`name=Kubernetes`

`baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64`

`enabled=1`

`gpgcheck=1`

`repo_gpgcheck=0`

`gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg` `https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg`

### 스크립트 통하여
1. `cd /etc/yum.repos.d`
1. `wget http://down.cloudshell.kr/k8s/kubernetes.repo`
1. `yum repolist -y`


### docker 설치하기 및 cgroup 변경

`curl -sSL http://get.docker.com | bash`

`vi /usr/lib/systemd/system/docker.service` 이 명령어 실행 후

`ExecStart=/usr/bin/dockerd` 이 뒤에 `--exec-opt native.cgroupdriver=systemd` 추가

`systemctl daemon-reload` , `systemctl restart docker` 후

`docker info | grep -i cgroup` 이후 systemd 변경 확인.


## go language 및 cri-dockerd 설치

### 스크립트 통하여 하기
`curl http://down.cloudshell.kr/k8s/cri-dockerd.sh | bash`

### go language

`sudo wget https://storage.googleapis.com/golang/getgo/installer_linux`

`sudo chmod +x ./installer_linux`

`sudo ./installer_linux`

`source ~/.bash_profile`

### cri-dockerd
`git clone https://github.com/Mirantis/cri-dockerd.git`

`cd cri-dockerd`

`mkdir bin`

`go build -o bin/cri-dockerd`

`mkdir -p /usr/local/bin`

`install -o root -g root -m 0755 bin/cri-dockerd /usr/local/bin/cri-dockerd`

`cp -a packaging/systemd/* /etc/systemd/system`

`sed -i -e 's,/usr/bin/cri-dockerd,/usr/local/bin/cri-dockerd,' /etc/systemd/system/cri-docker.service`

`systemctl daemon-reload`

`systemctl enable cri-docker.service`

`systemctl enable --now cri-docker.socket`


## k8s 설치

`yum install -y kubelet kubeadm kubectl`

`systemctl daemon-reload `

`systemctl enable kubelet --now`


## k8s 클러스터링 구성하기

## 마스터 

`kubeadm init --apiserver-advertise-address=192.168.56.121 --pod-network-cidr 10.244.0.0/16 --cri-socket unix://var/run/cri-dockerd.sock`

작업 이후 표시되는 kubeadm join 구문 뒤에 `--cri-socket unix://var/run/cri-dockerd.sock` 를 붙여서 기록해둔다(워커 조인용)


### pod network 구성하기
pod 간의 통신을 위해 구성하는 것이다. 

`kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml`

`kubectl get pods -A`로 확인한다.


## 워커 노드

`kubeadm join 192.168.219.120:6443 --token v9bekv.xnunyj3yntpg0h73 -- discovery-token-ca-cert-hash sha256:1dd1a00bd2dd4b970aafe5ce6ff93bcb3908e925ee507ddb9ef0e6180 1051062 --cri-socket unix://var/run/cri-dockerd.sock`

와 같은 형식의 명령어를 실행한다.



## 쿠버네티스 명령어

### 디플로이먼트 관련 명령어 

디플로이먼트를 생성

`kubectl create deployment deployment-name --image=image-name`

생성한 디플로이먼트의 상태 확인.

`kubectl get deployments`

생성한 디플로이먼트의 상세 정보를 확인. "deployment-name"은 조회할 디플로이먼트의 이름.

`kubectl describe deployment deployment-name`

디플로이먼트를 삭제합니다.

`kubectl delete deployment deployment-name`

디플로이먼트 스케일 늘리기

`kubectl scale deployment deployment-name --replicas=3`


### 서비스 관련 명령어

서비스를 생성

`kubectl create service <service-type> <service-name> --tcp=<port>`

서비스 정보 확인

`kubectl get services`

서비스 포트 포워딩

`kubectl port-forward <pod-name> <local-port>:<pod-port>`






***

### 자동 완성


`• cd ; curl -sSL http://down.cloudshell.kr/down/k8slab.sh | bash`
`• cd k8s ; sh ./kubelet_alias_bash_completion.sh`

***


## trouble shooting

### 완전 초기화 하기
(워커 노드가 꼬였을때 이런식으로 초기화 하고 다시 재설치)

1. `systemctl stop kubelet`
1. `systemctl stop docker`
1. `yum remove kubectl kubelet kubeadm kubernetes-cni -y`
1. `rm -rf /etc/kubernetes /var/lib/kubelet /var/lib/etcd`
1. `docker rm $(docker ps -aq) -f`
1. `docker rmi $(docker images -q) -f`
1. `rm -rf /var/lib/kubelet/*`



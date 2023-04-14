# 도커 네트워크 종류

## Bridge
* docker0는 DHCP 기능과 내부에서 외부로 나갈 때는 NAT 기능을 하고, 외부에서 내부로(Container로) 들어 올 때는 Port Forwarding으로 처리
* 동일한 Port로 서비스하는 여러 대의 컨테이너들이 있는 경우에는 약점이 있지만 Reverse Proxy를 운영하면 어느정도 극복할 수 있다

## Host
* Container가 호스트의 IP를 직접 사용하는 것으로서, 외부에서 접속할 때 호스트 IP를 사용하므로 Port Forwarding을 하지 않아서 좋다
* Host에 웹서비스를 올리지 않고 Container에 web Service를 올려서 80포트로 접속할 수 있게 한다

### 장점
* 높은 성능: 호스트 네트워크 모드를 사용하면 컨테이너가 머신의 네트워크 스택을 공유하므로, 컨테이너에서 호스트 머신과 동일한 성능을 발휘할 수 있습니다. 이는 컨테이너에서 네트워크 I/O 작업을 수행할 때 빠른 속도를 보장합니다.
* 접근성: 호스트 네트워크 모드는 호스트 머신과 동일한 IP 주소와 포트를 사용하므로, 컨테이너에서 호스트 머신의 서비스에 쉽게 액세스할 수 있습니다. 이는 웹 어플리케이션을 구동하는 경우 유용합니다.
* 네트워크 설정 단순화: 호스트 네트워크 모드를 사용하면, 컨테이너에서 호스트 머신의 네트워크 인터페이스에 직접적으로 액세스하므로, Docker 네트워크 설정을 간단화할 수 있습니다. 이는 Docker 컨테이너가 높은 트래픽을 처리해야 할 때 유용합니다.

### 주의할 점
> 호스트 네트워크 모드를 사용할 경우, 컨테이너와 호스트 머신의 네트워크 스택이 완전히 공유되므로, 컨테이너에서 호스트 머신의 다른 서비스에 대한 보안 위협이 될 수 있습니다. 따라서 보안을 고려할 필요가 있습니다.

## MacVlan
> 호스트의 NIC에 여러개의 IP 주소를 지정하여 각 IP 주소 마다 다른 Mac Address를 할당하여 Container가 사용하도록 하는 것이다
> 이를 위해서 호스트의 NIC에 promiscuous mode를 설정하여 하나의 물리적인 NIC에 여러 개의 논리적인 IP를 할당하도록 한다
> 이렇게 하면 각 Container는 호스트가 사용하는 동일한 네트워크 대역의 IP를 사용하게 된다

### 장점
* 외부 접근성: Macvlan 네트워크를 사용하면 컨테이너에 외부 IP 주소를 할당할 수 있습니다. 이는 컨테이너에 직접적인 외부 접근이 필요한 경우 유용합니다.
* 호스트와 동일한 네트워크: Macvlan 네트워크를 사용하면 호스트 머신과 동일한 네트워크에서 컨테이너를 실행할 수 있습니다. 이는 호스트 머신과 컨테이너 간의 빠른 통신을 보장합니다.
* 네트워크 분리: Macvlan 네트워크를 사용하면 각 컨테이너에 고유한 MAC 주소와 IP 주소를 할당할 수 있으므로, 컨테이너 간의 네트워크 분리를 쉽게 할 수 있습니다. 이는 보안을 강화하는 데 유용합니다.
* 높은 성능: Macvlan 네트워크는 호스트 머신의 네트워크 인터페이스를 직접 사용하므로, 컨테이너에서 호스트 머신과 동일한 성능을 발휘할 수 있습니다.

### 주의할 점
> Macvlan 네트워크를 사용하는 경우, 컨테이너와 호스트 머신의 네트워크 스택이 분리되므로, 컨테이너에서 호스트 머신의 다른 서비스에 대한 액세스 권한이 없습니다. 그러나 Macvlan 네트워크를 설정하는 것은 복잡하고, 호스트 머신에서 다른 Macvlan 네트워크를 설정하는 경우, 호스트 머신의 네트워크 인터페이스가 충돌할 수 있습니다. 이러한 문제를 해결하려면, 정확한 설정 및 호스트 머신의 네트워크 구성을 이해해야 합니다.


## Overlay
* The overlay network driver creates a distributed network among multiple Docker daemon hosts. This network sits on top of (overlays) the host-specific networks, allowing containers connected to it (including swarm service containers) to communicate securely when encryption is enabled. Docker transparently handles routing of each packet to and from the correct Docker daemon host and the correct destination container.

### Encrypt traffic on an overlay network

> All swarm service management traffic is encrypted by default, using the [AES algorithm](https://en.wikipedia.org/wiki/Galois/Counter_Mode) in GCM mode. Manager nodes in the swarm rotate the key used to encrypt gossip data every 12 hours.

> To encrypt application data as well, add `--opt encrypted` when creating the overlay network. This enables IPSEC encryption at the level of the vxlan. This encryption imposes a non-negligible performance penalty, so you should test this option before using it in production.

> When you enable overlay encryption, Docker creates IPSEC tunnels between all the nodes where tasks are scheduled for services attached to the overlay network. These tunnels also use the AES algorithm in GCM mode and manager nodes automatically rotate the keys every 12 hours.






## Null
* Container들을 다른 컨테이너 또는 외부로 통신을 못하게 하는 것이다


## 다양한 도커 네트워크 생성하기
### bridge
container를 실행할 때 --net 옵션을 사용하지 않거나 --net bridge를 사용하면 기본적으로 제공되는 bridge를 사용하는 것이다
docker run --name mycentos1 -it centos bash

container를 실행할 때 --net 옵션을 사용하여 연결할 network를 지정하면 그 네트워크 연결된 container간에는 통신이 된다
docker network create -d bridge mybridge


### host
container를 실행할 때 --net 옵션을 사용하여 DRIVER를 host에 연결하면 해당 container는 docker host의 외부로 통신 가능

docker run --name mycentos5 -it --net host centos bash


### null
container를 실행할 때 --net 옵션을 사용하여 DRIVER를 null에 연결하면 해당 container는 IP를 받지 못하여 통신 불가
docker run --name mycentos7 -it --net none centos bash


### macvlan

> 호스트의 NIC를 부모로 하는 Sub Interface를 여러개 만들어 각각 Mac Address를 할당하여 운영한다
> 이것은 호스트의 NIC가 여러 개의 IP Address를 할당할 수 있어야 하므로 해당 NIC를 promiscuous mode로 지정해야 한다
> 이러한 네트워크를 만들어 Container를 만들면 외부에서 Container에 접속할 때 Port Forwarding을 할 필요가 없다
> Bridge 네트워크보다 throughput은 더 좋고 CPU 점유율이 낮아서 좋다 하지만 호스트의 NIC(부모 인터페이스)가 고장나면 Sub Interface가 모두 사용할 수 없게 되고, 호스트와는 통신이 불가능하며, 복잡한 네트워크 구성이 어려운 한계점이 있다



### macvlan 사용하기

1. vm 머신의 무작위 모드를 허용하기
1. 도커 호스트의 nic 확인하기 : ip addr show
1. 무작위 모드 설정하기 : ip link set nicname promisc on


1. macvlan 네트워크 생성하기
1. docker network create -d macvlan --subnet 172.30.1.0/24 --ip-range 172.30.1.128/25 --gateway 172.30.1.254 -o parent=enp0s3 mymacvlan

1. macvlan을 사용하는 Alpine Container 생성하기
1. docker run --name con1 -itd --network mymacvlan alpine /bin/sh

1. IP 주소를 수동으로 지정하여 Container 생성하기
1. docker run -d --name nginxcon --net mymacvlan --ip 172.30.1.221 -p 80:80 nginx




***
### * Container의 IP Address 확인하기

docker inspect container_name

### * Bridge에 연결된 Container들 찾기

docker network inspect bridge_name

### * Container가 어느 Bridge에 연결되어 있는지 확인하기

docker inspect c1 | grep NetworkMode

### * Container에 IP Address를 수동으로 지정하기

해당 docker network가 생성될 때, 반드시 subnet 정보가 수동으로 지정되어 있어야 한다

docker network create 2ndnet --subnet=172.100.1.0/24

docker run -it --name=c30 --network=2ndnet --ip=172.100.1.30 centos /bin/bash

### * 사용하지 않는 docker network를 한꺼번에 삭제하기

docker network prune -f

### * docker 서비스가 시작하면 자동으로 container 실행하기

--restart=always



***

### Ansible 활용하기

* yum install ansible -y : 설치
* vi /etc/ansible/hosts : hosts 파일 편집
* ansible all -m ping : 핑을 날려서 연결 확인
* ansible all -m shell -a "docker run -itd --name test1 centos /bin/bash" :모든 사용자에게 test1 이름의 centos 이미지로 컨테이너를 만들고 백그라운드에서 실행하게 만든다.

* ansible all -m shell -a 'docker exec test1 touch 123.txt' : 모든 사용자에게 test1 컨테이너 속 123.txt 파일을 생성시킨다

* ansible all -m shell -a 'docker rm test1 -f' : 모든 사용자의 test1 컨테이너를 강제로 삭제한다


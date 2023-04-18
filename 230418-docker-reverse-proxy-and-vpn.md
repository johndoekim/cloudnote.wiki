## Bridge 네트워크의 한계
내부에서 외부로 나갈 때는 NAT 기능을 하고, 외부에서 내부로(Container로) 들어 올 때는 Port Forwarding으로 처리하므로 동일한 Port가 내부에 여러 개가 있을 때는 문제가 될 수 있다


## Proxy Server
### Reverse Proxy
* 일반적으로 보안, 성능 및 안정성을 높이기 위해 구현되며, 주로 서버 관리자가 로드 밸런싱과 고가용성(high availability)를 얻기위해 사용한다
* 하나 이상의 웹 서버 앞에 위치하며,인터넷에서 요청을 가져와서 해당 웹서버로 전달하는 역할(대리자)을 한다. 즉, 클라이언트가 해당 origin 서버와 직접 통신하지 않도록한다
* 대부분의 방문자는 웹 사이트가 Reverse Proxy를 사용하고 있다는 것을 알지 못한다
* Nginx는 Web Server와 Reverse Proxy를 동시에 사용할 수 있다
* 잘 알려진 오픈소스 Reverse Proxy는 HAProxy가 있다

## NGinX Proxy Manager

* NGinX Proxy Manager(NPM)는 Docker Container로서 NGinX reverse proxied website를 구성하기 위한 Browser 기반 GUI로 실행된다
* 외부에서 docker host로 80이나 443으로 접속하면 cotainer로 실행중인 NPM이 그 요청을 받아서 내부에 있는 Container로 Proxy 한다
* www.student.local이나 sales.student.local로 접속할 때 docker host의 IP로 접속하게 되면 거기서 실행중인 NPM이 그 요청을 내부의 Container로 보내는 것이다
* DNS Server를 운영해야 정상적으로 처리할 수 있다(SSL Certificate)
* NPM은 웹서버 역할을 하는 docker cotainer를 위해 SSL 인증서를 만들어 보안을 구현한다
* NPM를 설치하려면 docker와 docker-compose를 설치하고, 그 다음에는 디렉터리(npm)를 만들어 거기에 config.json과 docker-compose.yml 파일을 생성해야 한다


### Nginx proxy manager 세팅

1. http://ip:81 접속

1. container들에 대한 proxy 설정

1. hosts 파일 수정

1. 포트 번호를 사용하지 않고 hosts에 저장한 주소로 연결


# VPN 
* 네트워크간의 통신을 할 때 터널에서 트래픽을 암호화 하여 타인이 해당 트래픽을 보지 못하게 하는 기술
* 인터넷으로 연결된 본사 네트워크와 지사 네트워크간의 통신
* 인증을 통하여 집에서 본사 네트워크(외부에서 들어오는 트래픽 차단됨)에 안전하게 접속하여 본사 서버(파일, 인트라넷 웹서버..)에 접근
* 본사 네트워크에 VPN으로 접속하면 컴퓨터에 회사 네트워크 IP를 하나 더 받음


## VPN을 도커 컨테이너로 구현

### 1. potainer와 expressvpn 컨테이너 실행


`docker volume create portainer_data`

`docker run -d --name=portainer -e PUID=1000 -e PGID=1000 -p 8000:8000 -p 9000:9000 --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce`

`docker run --env=CODE=ETU9XK2PKJRN9ZRMWMGXLEJ -- env=SERVER=SMART --cap-add=NET_ADMIN --device=/dev/net/tun -- privileged --detach=true --tty=true --name=expressvpn --publish 80:80 -- restart=always misioslav/expressvpn /bin/bash`


### 2. qbittorrent 컨테이너 실행

`mkdir -p /data/torrent/config`

`mkdir -p /data/torrent/downloads`

`docker run -d --name qbittorrent -e PUID=1000 -e PGID=1000 -e TZ=america/new_york -e UMASK_SET=022 -e WEBUI_PORT=8080 -p 6881:6881 - p 6881:6881/udp -p 8080:8080 -v /data/torrent/config:/config -v /data/torrent/downloads:/downloads --restart unless-stopped linuxserver/qbittorrent`


### 3. Portainer에서 qbittorrent의 네트워크 정보를 컨테이너 - expressvpn으로 바꿔준다. 동시에 모든 포트도 삭제한다

### 4. expressvpn에서 삭제된 qbittorrent의 port를 추가한다.

### 5. expressvpn이 재시작 되면 qbittorrent의 네트워크 정보를 다시 컨테이너 - expressvpn으로 바꿔준다.

### 6. qbittorrent에서 echo "nameserver ip" > /etc/resolv.conf 를 활용해 네임 서버를 연결해준다.

# Docker Swarm
Docker Swarm은 도커 컨테이너를 위한 클러스터링, 스케줄링 툴이다. Swarm을 이용하면 여러 개의 서버와 컨테이너 관리를 쉽게 할 수 있다. 즉 Docker Swarm은 여러 대의 Docker 호스트들을 마치 하나인 것처럼 만들어주는 Orchestration 도구이다.

## Docker Swarm 용어 정리

### (1) Node

텍스트클러스터에 속한 도커 서버 단위. 보통 한 서버에 하나의 도커 데몬을 실행하기 때문에 노드는 곧 서버라고 이해할 수 있다. (1 Node = 1 server)

### (2) Manager

매니저는 클러스터의 상태를 관리한다. 명령어는 매니저 노드에서만 실행할 수 있다. 아키텍쳐상에서 매니저는 High Availability(고가용성)를 위하여 여러대 실행되어야 한다. 일반적으로 노드마다 매니저가 배포된다.

매니저 노드는 아래의 업무를 통해 도커 클러스터를 관리한다.

1. (1) 클러스터의 상태를 유지 : 뗏목 알고리즘 사용
1. (2) 스케줄링 서비스 : 작업자 노드(worker)에게 컨테이너를 배포한다. 특정 노드에게만 배포하거나, 모든 노드에 하나씩 배포할 수도 있다.
1. (3) 스웜 모드 제공 : docker swarm init

매니저는 뗏목 합의 알고리즘을 이용해 스웜 전체와 거기서 돌아가는 서비스들이 일관된 상태를 유지할 수 있도록 한다. 뗏목 합의 알고리즘은 쉽게 말해 여러 서버 중 일부에 장애가 생겨도 나머지 서버가 정상적인 서비스를 할 수 있도록 하는 것이다(장애가 생긴 서버는 전체 서비스를 중단하지 않고도 복구할 수 있다.).

이 때문에 하나의 매니저로만 스웜을 운영하면 서비스는 제 기능을 하겠지만, 복구를 위해 새로운 클러스터를 하나 더 만들어야 한다. 따라서 장애가 생겨도 계속 서비스를 유지하려면 여러 개(그것도 홀수로!)의 노드를 운영하는 것이 좋다. 도커에서는 최대 수를 7개로 잡고 있으며 그 이상의 노드는 성능 저하를 일으킬 수 있다고 경고한다.

### (3) Worker

도커에서 일반적으로 컨테이너를 실행하는 노드를 작업자 노드라고 한다.
매니저의 명령을 받아 컨테이너를 생성하고 상태를 체크한다.
일반 사원에게 관리직을 맡기지 않는 것처럼 작업자 노드에게 매니저 노드가 하는 일(스케줄링, 합의)을 맡기지 않는다. 서비스 규모에 맞게 많이 실행하고, 요청이 많아 지면 Worker를 스케일아웃 한다.

작업자 노드들의 클러스터는 반드시 하나 이상의 관리자 노드를 가져야 한다. 매니저 노드 역시 작업자에 속하긴 한다. 단일 매니저를 둔 노드 클러스터에서도 docker service create라는 명령어로 도커 스웜을 실행할 수 있다.

도커 스웜을 실행할 때, 스케줄러가 매니저 노드에게 작업자 노드가 하는 Task(컨테이너를 배포하고 관리)를 실행시키지 않기 위해서는 아래의 명령어로 매니저 노드의 가용성을 drain(배수, 빼내다 등의 의미)으로 설정한다. 스케줄러는 drain 상태의 노드에는 task를 맡기지 않고 active 상태의 노드에게만 task를 할당한다.


### (4) Service Discovery

서비스 디스커버리는 컨테이너의 실행 위치와 상태를 제공해준다. 이를 위하여 자체 DNS 서버를 가지고 있다. 컨테이너를 생성하면 서비스명과 동일한 도메인을 등록하고, 반대로 멈추면 도메인을 제거한다.
Consul, etcd, zookeeper와 같은 외부 서비스를 사용하지 않아도 되고, Swarm이 내부에서 자체적으로 처리해준다. OpenStack의 Keystone과 AWS의 IAM과 비교할 수 있다.


### (5) Service

기본적인 배포 단위다. 하나의 서비스는 하나의 이미지를 기반으로 생성하고 동일한 컨테이너를 한개 이상 실행할 수 있다. 최종적으로 배포되는 서비스는 여러 개의 task로 구성된다.


### (6) Task

컨테이너 배포 단위다. 각각의 테스크가 컨테이너를 관리한다. 보통 개별 도커 컨테이너를 의미하지만, 컨테이너를 실행할 때 명령어도 포함한다.


## Docker swarm 구성해보기

1. manager node에서 다음과 같은 명령어를 실행한다
`docker swarm init --advertise-addr ip`

2. worker node들은 docker swam `join --token random ~` 으로 docker swarm manager의 메시지를 입력한다.

3. docker node ls로 확인한다.


### Docker swarm 명령어 정리

* `docker swarm init` : Swarm 모드를 시작합니다.
* `docker swarm join`: 노드를 Swarm 클러스터에 추가합니다.
* `docker swarm leave`: 현재 노드를 Swarm 클러스터에서 제거합니다.
* `docker node ls`: Swarm 클러스터의 노드 목록을 표시합니다.
* `docker node rm`: Swarm 클러스터에서 노드를 제거합니다.
* `docker service create`: 새로운 서비스를 생성합니다.
* `docker service ls`: 현재 Swarm 클러스터 내의 서비스 목록을 표시합니다.
* `docker service ps`: 서비스 내 컨테이너의 목록을 표시합니다.
* `docker service scale`: 서비스의 레플리카 수를 변경합니다.
* `docker service update`: 서비스의 설정을 업데이트합니다.
* `docker service inspect`: 서비스의 상세 정보를 표시합니다.
* `docker stack deploy`: 새로운 스택을 생성합니다.
* `docker stack ls`: Swarm 클러스터 내의 스택 목록을 표시합니다.
* `docker stack ps`: 스택 내 컨테이너의 목록을 표시합니다.
* `docker stack services`: 스택 내 서비스 목록을 표시합니다.
* `docker stack rm`: 스택을 제거합니다.
* `docker config create`: 새로운 구성을 생성합니다.
* `docker config ls`: Swarm 클러스터 내의 구성 목록을 표시합니다.
* `docker config rm`: 구성을 제거합니다.
* `docker secret create`: 새로운 시크릿을 생성합니다.



***
docker gui로 상태 확인해보기

`docker run -d --name=netdata \`
`-p 19999:19999 \`
`-v netdataconfig:/etc/netdata \`
`-v netdatalib:/var/lib/netdata \`
`-v netdatacache:/var/cache/netdata \`
`-v /etc/passwd:/host/etc/passwd:ro \`
`-v /etc/group:/host/etc/group:ro \`
`-v /proc:/host/proc:ro \`
`-v /sys:/host/sys:ro \`
`-v /etc/os-release:/host/etc/os-release:ro \`
`--restart unless-stopped \`
`--cap-add SYS_PTRACE \`
`--security-opt apparmor=unconfined \`
`netdata/netdata`
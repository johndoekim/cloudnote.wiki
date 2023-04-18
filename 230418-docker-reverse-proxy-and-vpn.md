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


## VPN 
* 네트워크간의 통신을 할 때 터널에서 트래픽을 암호화 하여 타인이 해당 트래픽을 보지 못하게 하는 기술
* 인터넷으로 연결된 본사 네트워크와 지사 네트워크간의 통신
* 인증을 통하여 집에서 본사 네트워크(외부에서 들어오는 트래픽 차단됨)에 안전하게 접속하여 본사 서버(파일, 인트라넷 웹서버..)에 접근
* 본사 네트워크에 VPN으로 접속하면 컴퓨터에 회사 네트워크 IP를 하나 더 받음


### VPN을 도커 컨테이너로 구현




***

• docker run -d --name=netdata \
• -p 19999:19999 \
• -v netdataconfig:/etc/netdata \
• -v netdatalib:/var/lib/netdata \
• -v netdatacache:/var/cache/netdata \
• -v /etc/passwd:/host/etc/passwd:ro \
• -v /etc/group:/host/etc/group:ro \
• -v /proc:/host/proc:ro \
• -v /sys:/host/sys:ro \
• -v /etc/os-release:/host/etc/os-release:ro \
• --restart unless-stopped \
• --cap-add SYS_PTRACE \
• --security-opt apparmor=unconfined \
• netdata/netdata
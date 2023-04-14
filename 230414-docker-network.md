# 도커 네트워크 종류

## Bridge
* docker0는 DHCP 기능과 내부에서 외부로 나갈 때는 NAT 기능을 하고, 외부에서 내부로(Container로) 들어 올 때는 Port Forwarding으로 처리
* 동일한 Port로 서비스하는 여러 대의 컨테이너들이 있는 경우에는 약점이 있지만 Reverse Proxy를 운영하면 어느정도 극복할 수 있다

## Host
* Container가 호스트의 IP를 직접 사용하는 것으로서, 외부에서 접속할 때 호스트 IP를 사용하므로 Port Forwarding을 하지 않아서 좋다
* Host에 웹서비스를 올리지 않고 Container에 web Service를 올려서 80포트로 접속할 수 있게 한다

## MacVlan
> 호스트의 NIC에 여러개의 IP 주소를 지정하여 각 IP 주소 마다 다른 Mac Address를 할당하여 Container가 사용하도록 하는 것이다
> 이를 위해서 호스트의 NIC에 promiscuous mode를 설정하여 하나의 물리적인 NIC에 여러 개의 논리적인 IP를 할당하도록 한다
> 이렇게 하면 각 Container는 호스트가 사용하는 동일한 네트워크 대역의 IP를 사용하게 된다

## Overlay
* docker swarm에서 사용하는 네크워크로서 container들간에 통신하는 네트워크이다
## Null
* Container들을 다른 컨테이너 또는 외부로 통신을 못하게 하는 것이다
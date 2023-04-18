## Bridge 네트워크의 한계
내부에서 외부로 나갈 때는 NAT 기능을 하고, 외부에서 내부로(Container로) 들어 올 때는 Port Forwarding으로 처리하므로 동일한 Port가 내부에 여러 개가 있을 때는 문제가 될 수 있다


## Proxy Server
### Reverse Proxy
* 일반적으로 보안, 성능 및 안정성을 높이기 위해 구현되며, 주로 서버 관리자가 로드 밸런싱과 고가용성(high availability)를 얻기위해 사용한다
* 하나 이상의 웹 서버 앞에 위치하며,인터넷에서 요청을 가져와서 해당 웹서버로 전달하는 역할(대리자)을 한다. 즉, 클라이언트가 해당 origin 서버와 직접 통신하지 않도록한다
* 대부분의 방문자는 웹 사이트가 Reverse Proxy를 사용하고 있다는 것을 알지 못한다
* Nginx는 Web Server와 Reverse Proxy를 동시에 사용할 수 있다
* 잘 알려진 오픈소스 Reverse Proxy는 HAProxy가 있다
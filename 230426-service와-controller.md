# Service

## External Name
* Cluster 내부에서 외부도메인을 설정하여 Name Resolution하는 서비스
* g ➔ google.com으로 변환
* Pod 내부에서 fqdn을 사용할 때 외부 도메인 이름을 사용하지 않으면서도 외부에 접속하게 할 때 사용
* 외부 DNS 이름에 대한 내부 별칭을 제공한다. 내부 클라이언트는 내부 DNS 이름을 사용하여 요청을 수행하고, 요청이 외부 이름으로 리디렉된다
* 이것은 각 Container에 있는 /etc/hosts와 같은 서비스이다
* Cluster에 있는 모든 Pod들이 이용하는 내부 DNS 역할을 함

> 특히 AWS 나 GCP와 같은 클라우드 환경을 사용할 경우 database나 또는클라우드에서 제공되는 Managed Service(RDS, CloudSQL)등을
사용하고자할 경우에는 쿠버네티스 클러스터 밖이기 때문에, 호출이 어려운 경우가 있는데, 이를 쉽게 해결할 수 있는 방법이 ExternalName 타입이다


## Headless
* type은 CluterIP인데 clusterIP를 None으로 설정한 것으로서 클러스터의 IP가 없는 것을 말한다
* Load Balancing이 필요 없거나 단일 서비스 IP가 필요 없는 경우에 사용한다
* **반드시 selector 값을 입력하여 k8s API가 확인할 수 있는 endpoints 를 만들어야 한다**
* 이렇게 하면 coredns에 각 Pod에 대한 DNS A 레코드가 생성된다
* **특정한 pod에 들어가고 싶을때 사용한다.**
* 각 pod의 직접적인 IP 주소를 직접적으로 제어 할 수 있다.


## Kube-Proxy
* k8s cluster의 모든 node에서는 kube-proxy가 실행되고 있다
* `kubectl get pod --all-namespaces | grep kube-proxy`
* ClusterIP나 NodePort로 Pod에 접속할 때 최종적으로 각 node에 있는 kube-proxy가 Pod에 연결시켜준다


## Ingress
### URL 기반 라우팅

Ingress는 클라이언트 요청에 따라 URL 패턴을 기반으로 서비스에 대한 요청을 라우팅할 수 있습니다. 예를 들어, /api로 시작하는 URL은 백엔드 API 서비스로 라우팅하고, /web으로 시작하는 URL은 프런트엔드 웹 서비스로 라우팅할 수 있습니다.

### 로드 밸런싱
Ingress는 여러 포드에 분산된 백엔드 서비스 간에 로드 밸런싱을 수행할 수 있습니다. Ingress 컨트롤러는 기본적으로 라운드 로빈 방식을 사용하여 요청을 분산합니다.

### SSL 인증서 관리
Ingress는 SSL 인증서를 관리하여 클라이언트와 서비스 간의 통신을 안전하게 유지할 수 있습니다.

### 이름 기반 가상 호스팅
Ingress는 여러 도메인 이름을 지원하여 서로 다른 도메인 이름에 대한 서비스에 대한 요청을 구분할 수 있습니다.

### 패스 기반 라우팅
Ingress는 URL 패턴 뿐만 아니라 패스에 대한 기반 라우팅을 지원합니다. 이를 통해 클라이언트 요청 경로에 따라 서비스에 대한 요청을 라우팅할 수 있습니다.




***

# Controller

* Pod을 관리하는 것이 다양한 종류의 Controller이다
* 오랜 시간동안 계속 서비스하기 위한 Controller에는 ReplicaSet, ReplicationController, Deployment
* Cluster의 모든 Nod에 각각 한 개씩의 Pod만 실행하게 하는 것은 DaemonSet
* Stateless 앱을 실행하는 Container를 Stateful로 실행하는 것이 StatefulSet
* 1회성으로 작업하게 하는 것은 Job, 주기적으로 그 Job을 실행하는 것이 CronJob
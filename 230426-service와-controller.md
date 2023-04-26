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



## Replication Controller

> 지정한 숫자만큼의 Pod이 항상 Cluster 안에서 실행되도록 한다
Controller를 사용하지 않고 Pod을 실행하면 Pod이 죽었을 때 다시 자동으로 살아나지 못한다
특정한 Node가 고장나서 shutdown되었을 때 Replication Controller 없이 실행되던 Pod은 같이 삭제되지만, Replication Controller의 제어를 받는 Pod는 살아있는 다른 Node에 다시 생성된다. 규정한 Pod 개수보다 적으면 Pod Template를 기준으로 늘리고, 혹시 더 많은 Pod이 실행되고 있으면 최근에 생성된 것을 삭제한 Replication Controller가 어떤 Pod을 관리하는지를 결정하는 것이 Selector이다. Replication Controller의 향상된 Controller가 ReplicaSet이다.
**Pod을 배포할 때는 가능하면 Deployment로 하는 것을 권장한다.** 그러면 Deployment-ReplicaSet-Pod가 동시에 생성되어 Pod이 배포되고, Node에 문제가 생겼을 때도 ReplicatSet에 할당된 정보를 기준으로 자동으로 다시 Pod이 생성된다

## Deployment

* Deployment는 ReplicaSet을 사용하여 Pod 개수를 조정한다
* Deployment를 생성하면 자동으로 ReplicaSet과 Pod이 생성된다
* 반대로 Deployment를 삭제하면 ReplicaSet이 삭제되어 결국 Pod까지 삭제된다
* **Pod의 Rolling update 및 Rolling back을 위해 주로 사용한다**

### Deployment의 Rolling update 및 back 활용

`kubectl apply -f deployment-v1.yaml --record` 실행

`kubectl set image deploy app-deploy myweb-con1=nginx:1.15 --record`

`kubectl set image deploy app-deploy myweb-con1=nginx:1.16 --record`

`kubectl rollout status deployment app-deploy` 상태를 본다.

`kubectl rollout history deployment app-deploy` 기록을 본다

`kubectl rollout pause deploy app-deploy` 업데이트를 일시중지한다

`kubectl rollout resume deploy app-deploy` 업데이트를 재개한다

`kubectl rollout history deploy app-deploy` 

`kubectl rollout undo deploy app-deploy` 버전을 되돌린다

`kubectl rollout undo deploy app-deploy --to-revision=2` 특정 버전으로 되돌린다



## Daemon Set
* Cluster의 모든 Node에 Pod를 한 개씩만 배정한다
* Node별로 하나의 Pod가 동작해야 할 때 사용한다
* 로그 수집기나 Monitoring Agent와 같은 Pod은 모든 Node에 하나씩 필요하다
* Kube-Proxy, CNI(Flannel, kube-router)는 DaemonSet으로 배포되어 있음

`kubectl edit ds nginx-daemonset` 등으로 이미지 교체등 업데이트가 가능하다.

`kubectl rollout undo ds nginx-daemonset` 이전 변경으로 롤백이 가능하다


### Daemon set과 ReplicaSet의 차이점

![123](https://user-images.githubusercontent.com/127470168/234476488-7374671d-a3b0-4a87-a056-ea9e72ae0397.png)

* DaemonSet은 각 노드에 1개씩 할당됨
* ReplicaSet은 부하가 적은 node에 알아서 할당됨

![234](https://user-images.githubusercontent.com/127470168/234477103-71fa3bc3-1328-400d-a8c7-68cc87a94134.png)



## StatefulSet

* Kubernetes는 Stateless 작업에 적합하지만 Stateful에도 사용할 수 있다
* k8s에서 Stateful이란 관계를 계속 유지하는 것을 말하며, 주로 StatefulSet으로 pod을 생성할 때 적용된다
* StatefulSet은 관계의 상태를 유지해야 하는 application을 관리할 때 사용한다
* 주로 Pod의 이름 순서와 고유성을 보장하는데 사용한다

* 상태를 유지하는 항목

1. Pod 이름을 순서대로 명명(0~N)

1. Network (Headless Service)

1. StatefulSet으로 생성된 Pod의 전용 Volume(PVC 이름)에 연결

**StatefulSet은 분산 아키텍쳐를 가지고 있는 Solution에 적합하다. 즉, 각 Pod 마다 고유한 역할과 안정적인 운영을 할 수 있다**
* ex)
Database Clustering, Failover


**StatefulSet으로 Pod이 생성된 경우에는 Pod이 삭제되면 자동으로 Pod이 생성되는데, 이전의 삭제된 Pod 이름과 동일한 이름으로 생성된다**

![3](https://user-images.githubusercontent.com/127470168/234479229-000c9091-97d5-4c5b-af95-f6a299a97a74.png)




Headless Service로 원하는 팟 접속

![345](https://user-images.githubusercontent.com/127470168/234482287-c5d7900b-94bb-4b48-85f5-1bbd30b43963.png)




주소로 안정적으로 접속

![6778](https://user-images.githubusercontent.com/127470168/234484931-55550631-84a9-4efd-a574-15732cbe0096.png)





***


### Scale과 Roll back 할 수 있는 Controller

Pod을 Scale out 및 Scale in 할 수 있는 Controller (--replicas 사용)

* Replication Controller, ReplicaSet, Deployment, StatefulSet

### Pod을 Rolling Update 및 Roll Back 할 수 있는 Controller
* Deployment, DaemonSet, StatefulSet
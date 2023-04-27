## API Access Control

API 요청 시 K8S API Server의 처리 과정

<img width="811" alt="Screenshot 2023-04-27 at 12 52 18 PM" src="https://user-images.githubusercontent.com/127470168/234755196-41d92aac-91b1-4617-a579-9853923f977e.png">


> 인증서를 갖고 있는 kubernetes-admin 사용자 또는 토큰을 가지고 있는 Pod가 node 상태를 알아보기 위해 접근할 때(API Request), k8s API Server는 해당 사용자를 인증(Authentication)하고 해당 작업을 수행할 권한이 있는지 점검(Authorization)한 후, 권한이 있으면 요청하는 형식이 올바른지 판단한 후(Admission Control) 해당 자원(node 상태)에 접근하도록 한다(요청 승인)

* 인증: User(인증서)/Group,Service Account(토큰)
* 권한: Role/RoleBinding,ClusterRole/ClusterRoleBinding


# User or Service Account

**서비스 계정(Service Account)**

* Ingress Controller는 Pod로 동작하는데, ING는 요청을 내부의 Pod를 넘길 때 사용하는 계정이 Service Account

* kubernetes 내부적으로 관리되며, Pod이 k8s API를 다룰 때 사용하는 계정


## k8s cluster에서 작업 하기 위한 user account 생성

### 사전 설정

1. `useradd devuser`
1. `passwd devuser`
1. `su - devuser`
1. `su root`
1. `mkdir -p ~/devuser/.kube`
1. `cp -i /etc/kubernetes/admin.conf ~devuser/.kube/config`
1. `chown devuser:root ~devuser/.kube/config`
1. `su - devuser`

### Normal User 생성

**Private Key 생성하기**
1. `openssl genrsa -out devuser.key 2048`
1. `openssl req -new -key devuser.key -out devuser.csr -subj "/CN=devuser"`


### Csr 생성용 yaml 파일

`apiVersion: certificates.k8s.io/v1`

`kind: CertificateSigningRequest`

`metadata:`

  `name: myuser`

`spec:`

  `request: `

  `signerName: kubernetes.io/kube-apiserver-client`

  `expirationSeconds: 86400  # one day`

  `usages:`

  `- client auth`



`cat devuser.csr | base64 | tr -d "\n"`

명령어로 처음부터 =까지 복사 후 위의 request: 붙여넣기 한다.


### Certificate signing request 승인하기

`kubectl apply -f csr-devuser.yaml`

`kubectl get csr`

`kubectl certificate approve devuser`


### CSR 인증서 목록 불러오기

`kubectl get csr devuser -o jsonpath='{.status.certificate}' | base64 -d > devuser.crt`


.crt 파일은 인증서 파일로서, 이것은 devuser에 대한 인증서 파일(devuser.crt)


## 권한 관리-Role 및 RoleBinding

### Role Verb 설명
* create: 새로운 resource 생성하기
* get: 개별 resource 조회하기
* list: 여러 건의 resource 조회하기
* update: 기존 resource 내용 전체 update하기
* patch: 기존 resource 중 일부 내용 변경하기
* delete: 개별 resource 삭제하기
* deletecollection: 여러 resource 삭제하기


### Role 생성하기

`kubectl create role developer_role --verb=create --verb=get --verb=list -- verb=update --verb=delete --resource=pods`

developer_role은 팟에 대해 생성, 조회, 업데이트, 삭제 권한을 가지고 있다.

### Rolebind 생성하기

`kubectl create rolebinding developer-binding-devuser --role=developer_role -- user=devuser`

### kubeconfig에 devuser 추가하기
`kubectl config set-credentials devuser --client-key=devuser.key --client- certificate=devuser.crt --embed-certs=true`

### devuser를 context에 추가하기
`kubectl config set-context devuser --cluster=kubernetes --user=devuser`


### user context 관련 명령어

foo 유저로 변경

`k config use-context foo` 

현재 유저 조회

`kubectl config current-context` 

유저 목록 조회(현재 유저는 * 표시)

`k config get-contexts` 



***
# Label

k8s의 object의 특성을 수동으로 입력하여 검색, 삭제, 수정, Pod의 특정 노드에 배정에 활용한다
Label은 "key: value"로 생성하고 언제든지 kubectl label로 수정할 수 있다
**Service 및 각종 Controller들이 Pod을 관리할 때 Controller의 selector 값과 Pod의 label 값이 같아야 진행된다**


yaml 파일의 Label과 Selector 구분

<img width="243" alt="Screenshot 2023-04-27 at 3 57 28 PM" src="https://user-images.githubusercontent.com/127470168/234783925-4b77fbac-ada6-46cc-b818-f7b728fb86b4.png">



## label 관리 명령어

### pod에 대한 label 관리 명령어

특정한 label을 가진 팟을 검색하기

`k get pod -l --selector`

`k get pod -l  `


Pod에 라벨 추가하기

`kubectl label pod pod-no-label app=nginx`

Pod의 기존 label값 수정하기

`kubectl label pod pod-no-label app=login --overwrite`

Pod의 Label을 완전히 새로운 것으로 추가하기(key가 다른 것)

`kubectl label pod cmd-pod app=nginx release=stable`

Pod의 기존 label 삭제하기(key다음에 – 추가)

`kubectl label pod cmd-pod run-`


### node 라벨 관리 명령어

Node의 특징인 gpu, ssd 등을 기록한다. pod을 배치할 때 특정한 node의 label 값을 참고하여 할당할 수 있다

`kubectl label nodes 노드이름 key1=value key2=value`

`kubectl label nodes node1 gpu=true disk=ssd`

`kubectl label nodes node2 gpu=true`


yaml의 노드 셀렉터를 활용하여 특정 노드에 팟을 배치시킨다.

<img width="295" alt="Screenshot 2023-04-27 at 4 14 07 PM" src="https://user-images.githubusercontent.com/127470168/234787383-770e38a7-481d-4e39-9ece-b4c358c82260.png">



## ConfigMaps

> 애플리케이션 설정 데이터를 저장하는 데 사용됩니다.
YAML 또는 .properties 파일 형식으로 저장할 수 있으며, 파일 또는 환경 변수로 애플리케이션에서 사용 가능합니다.
볼륨 또는 환경 변수를 통해 컨테이너에 쉽게 마운트할 수 있습니다.
설정 데이터를 중앙 집중화하여 유지 관리 및 변경을 쉽게 할 수 있습니다.


### 전체 환경 변수 가져오기
envFrom은 config의 모든 내용을 가져와서 적용한다.

<img width="881" alt="Screenshot 2023-04-27 at 6 29 57 PM" src="https://user-images.githubusercontent.com/127470168/234821375-1022d263-4f7a-42e8-8d96-e6c77c74a9fe.png">


## Secrets

> 애플리케이션에서 사용하는 중요한 데이터(비밀번호, 인증서, API 토큰 등)를 안전하게 저장하는 데 사용됩니다.
데이터를 암호화하여 저장하고, 필요할 때만 디코딩하여 사용합니다.
ConfigMaps와 마찬가지로 볼륨 또는 환경 변수를 통해 쉽게 마운트할 수 있습니다.
Kubernetes에서 제공하는 RBAC(Role-Based Access Control)과 함께 사용하여 보안을 강화할 수 있습니다.



### Label을 통한 카나리 업데이트

> 카나리 릴리스는 소규모 사용자 그룹에 변경 사항을 처음으로 릴리스하는 배포 전략입니다. 이후 비즈니스 KPI 및 운영 지표를 사용하여 시스템을 주의 깊게 모니터링하며 문제의 징후를 찾습니다. 변경 사항이 기능, 성능 또는 [보안](https://www.jetbrains.com/ko-kr/teamcity/ci-cd-guide/what-is-devsecops/)에 부정적 영향을 미치지 않는다는 확신이 서면 나머지 사용자에게 점진적으로 혹은 한 번에 배포할 수 있습니다.

> 업데이트를 받는 초기 사용자 그룹을 탄광의 카나리에 비유할 수 있습니다. 릴리스 후 문제가 확인될 경우 그로 인한 피해가 해당 그룹에만 국한되기 때문입니다. 따라서 대부분 사용자는 이를 모르고 넘어가며, 영향을 받지도 않습니다. 카나리 릴리스는 스테이징 환경에서 적절히 테스트하기 어렵고 위험이 높은 변경 사항을 배포할 때 유용합니다.


> 웹 기반 시스템에서 카나리 릴리스 구현 시 두 가지 버전의 제품을 호스팅하고, 각 버전으로 라우팅되는 트래픽을 통제하고, 사전에 [두 버전의 상태를 모니터링](https://www.jetbrains.com/ko-kr/teamcity/ci-cd-guide/devops-ci-cd-metrics/)해야 합니다. 설치된 제품의 경우 일부 사용자 그룹에 새 버전을 제공할 수 있습니다. 단, 업데이트 적용 시 통제력이 낮으므로 변경 사항을 더 광범위하게 릴리스할 준비가 되었는지 확인하는 데 더 오랜 시간이 소요될 수 있습니다.







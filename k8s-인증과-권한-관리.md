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
1. `mkdir -p /devuser/.kube`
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
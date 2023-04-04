# 데이터 센터와 클라우드

어플리케이션 서버를 호스팅하는 실제 서버를 말한다
컴퓨팅 시스템을 위한 하드웨어
네트워킹 디바이스
전원 공급장치
전기 시스템
backup용 발전기
환경제어장치(냉각기, 팬)
운영인력

## 문제점
* 엄청난 운영비용 (건물 운영비, 인건비, 유지보수비용)
* 느린구축시간
* 사용자의 수요에 빠르게 대처하기 힘들다(scale out)
* 장애 발생 시 대처가 힘들다


# 클라우드

it 리소스를 인터넷을 통해 on demand로 사용한 만큼 비용을 내는 서비스
소유가 아닌 구독의 개념

## 장점

* 초기 막대한 투자 비용을 가변 비용으로 사용 가능
* 규모의 경제 : 대량구매로 인한 비용 절감, 클라우드의 다른 고객과 공동 구매하는 개념
* 자원 확보 속도가 빠르다
* 서비스 확장성(지역 측면) 속도가 빠르다
* 유지보수가 쉽다

## 클라우드 주요 용어

* 데이터 센터 : 수많은 서버를 한 데 모아 네트워크로 연결해 놓은 시설로서 Cloud의 토대, 발열 관리가 중요함
* Region : 데이터 센터가 위치한 지역. 보통 도시를 지칭. 대상 고객과 해당 리젼이 가까운것이 좋다.
* Availability Zone(AZ) : 하나의 리젼은 두개 이상의 az로 구성. 하나의 az는 하나의 데이터 센터를 의미한다
* 장애에 대비해 가용성을 높인다. 하나의 az에 문제가 생겨도 문제없이 서비스가 가능하다.

* Virtualization : 가상화는 s/w로 가상의 h/w를 생성한다
* 가상의 h/w를 Virtual Machine이라 한다.
* 클라우드 내에서 bare metal(물리적 서버)가 아닌 Virtual Machine을 사용한다.
* 가상화의 시초는 남아도는 자원을 활용하기 위해 탄생.


## Cloud Computing 모델

### • IaaS(Infrastucture as a Service)
* Infrastucture만 제공한다. (vm, storage, vitual network 등등)
### • PaaS(Platform as a Service)
* 인프라가 있는 상태에서 Platform만 제공한다. (Database, App service 등)
* 개발자는 그냥 Code만 만들어서 돌리기만 하면 된다
### • SaaS(Software as a Service)
* SaaS는 이미 설치된 소프트웨어를 사용하도록 준비해둔 것이다
* 서비스 자체를 제공하고 다른 설정 없이 그냥 서비스를 사용하기만 하며 된다
* ex) Microsoft 365, Dropbox, Google Drive
### • CaaS(Container as a Service)
* CaaS는 Container 운영 및 서비스를 Cloud에서 제공하는 것이다
### • DaaS(Desktop as a Service)
* DaaS는 cloud desktop service이다
* 사용자는 최신의 OS를 사용할 수 있으며 보안 및 업그레이드에 대한 부담이 없다
### • FaaS(Function as a Service)
* FaaS는 Serverless Computing을 제공한다
* FaaS 사용자는 서버/인프라를 직접 운영하지 않고 특정한 application function 또는 component를 실행할 수 있다


## Cloud Computing 종류
Private Cloud
- 높은 수준의 커스터마이징
- 고비용
- 높은 보안

Public Cloud
- Cloud의 대표
- 일반인들도 이용 가능
- 낮은 비용과 높은 확장성

Hybrid Cloud
* private cloud와 public cloud를 함께 사용 가능

* 외부 사업자가 제공하는 퍼블릭 클라우드와 자체 인프라를 구축해 함께 활용한다.

* 보통 서비스 구동은 클라우드 상에서, 데이터 보관은 자체 인프라를 활용하는 경우가 많다.




## Virtualization vs Container

Virtualization:
서버 가상화, 데스크톱 가상화(VDI), 네트워크 가상화, 스토리지 가상화,
응용프로그램 가상화, Presentation 가상화 

장점 : 남는 자원을 활용 가능, 클러스터링을 지원하지 않는 서비스도 vm에 해당 서비스를 운영하여 vm을 클러스터링 하여 해당 서비스를 클러스터링으로 운용 가능

가상화 서비스를 위해선 클러스터링이 필수, 현재 클라우드 서비스는 모두 vm으로 하고 있다.

Container: 
docker, Kubernetes

장점 : vm에 비하여 어플리케이션 용량이 작고 배포 시간이 빠르다
host의 커널을 컨테이너가 직접 공유하기 때문에 성능이 우수하다
부하 발생시 어플리케이션의 신속한 scale out이 가능하다.
갑작스런 서비스 중단 시 자동으로 서비스 재시작 하여 정상화 구현(관리자의 개입이 불필요하다)
단계적인 서비스 업그레이드 및 서비스 불안정 시 롤백이 용이하다.


## Public Cloud vs Private Cloud

Private Cloud란 기업이 직접 구축하고 기업 내부 및 계열사에서 사용하는 클라우드 환경
인프라를 직접 구축한다는 점에서 자체 인프라 구축과 동일하다.
프라이빗 클라우드와 온프레미스 서비스의 가장 큰 차이점은 신속함이다.
기업에 서비스 수요가 물리면 프라이빗 클라우드는 해당 서비스를 위한 인프라를 빠르게 확충 가능하다.

Public Cloud란 외부 사업자가 제공하는 서비스를 통해 클라우드를 이용하는 것
서비스를 위한 모든 인프라를 클라우드 서비스 업체로부터 제공받는다.
자체 인프라가 없거나, 중소기업, 스타트업 등에서 주로 사용

주요 서비스는

aws, azure, gcp, oracle 등이 있다.





## 싱글 클라우드와 멀티 클라우드

* 싱글 클라우드는 해당 클라우드에 종속 될 가능성이 있고 이슈 발생에 대한 자체 대응이 불가능하다.

* 멀티 클라우드는 클라우드 차원의 고가용성 및 이슈 발생 시 다양한 대응 방법이 있다.
* 멀티클라우드 환경은 운영 중단이 발생했을 때 기업을 보호 한다.
* 본사에서 수천 킬로미터 떨어져 있는 클라우드 사용자에게 빠르게 응답하기 위해 사용자의 지역 근처에 있는 클라우드 제공업체가 일부 워크로드를 호스팅
* 데이터 주권법, 즉 데이터가 속해 있는 국가의 규정에 따라 데이터를 관리하도록 하는 규약을 준수 가능


## 멀티 클라우드와 컨테이너

* 리눅스 컨테이너는 사용자가 퍼블릭 클라우드 업체를 유연하게 선택 가능케 한다
* 사용자가 직접 image를 가지고 있기 때문에 특정한 클라우드 업체에 대한 종속성을 해결 할 수 있다.
* 기업이 독점 솔루션의 제약으로 인한 워크로드 지원 여부가 아니라 업타임, 스토리지 공간, 비용 등의 범용 표준을 기준으로 하여 퍼블릭 클라우드 제공업체를 선택할 수 있다.


<img src ="https://github.com/johndoekim/cloudnote/blob/main/images/Screenshot%202023-04-03%20at%206.37.49%20PM.png?raw=true">

<br>

<img src ="https://github.com/johndoekim/cloudnote/blob/main/images/Screenshot%202023-04-03%20at%206.38.33%20PM.png?raw=true">








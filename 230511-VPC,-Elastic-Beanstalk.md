## 피어링 연결

VPC는 사용자의 계정에 귀속되는 가상 네트워크. 다른 가상 네트워크와는 논리적으로 분리되어있다.
기본적으로 다른 VPC에 존재하는 instance들끼리는 통신이 불가능하다.
그러나 피어링 기능을 통해 통신이 가능하다.

> AWS는 VPC의 기존 인프라를 사용하여 VPC 피어링 연결을 생성합니다. 이는 게이트웨이도, VPN 연결도 아니며 물리적 하드웨어 각각에 의존하지 않습니다. 그러므로 통신 또는 대역폭 병목에 대한 단일 지점 장애가 없습니다. VPC 피어링 연결은 원활한 데이터 전송에 도움이 됩니다. 예를 들어, AWS 계정이 두 개 이상인 경우 이들 계정을 대상으로 VPC를 피어링하여 파일 공유 네트워크를 만들 수 있습니다. VPC 피어링 연결을 사용하여 다른 VPC가 사용자의 VPC 중 하나에 있는 리소스에 액세스하도록 허용할 수도 있습니다.

### 절차
1. 피어링을 생성하고 연결할 VPC들을 선택한다. 
1. 선택 후 수락을 눌러야 한다(작업 메뉴)
1. 그 후 라우팅 테이블을 수정해준다.

https://docs.aws.amazon.com/ko_kr/vpc/latest/peering/vpc-peering-routing.html


## Elastic Beanstalk

> Amazon Web Services(AWS)는 100개 이상의 서비스로 구성되어 있으며 각 서비스는 기능 영역을 나타냅니다. 다양한 서비스는 AWS 인프라 관리 방법의 유연성을 제공하는 반면에 어떤 서비스를 사용해야 하고 해당 서비스를 프로비저닝하는 방법을 파악하는 것이 까다로울 수 있습니다.

> Elastic Beanstalk를 사용하면 애플리케이션을 실행하는 인프라에 대해 자세히 알지 못해도 AWS 클라우드에서 애플리케이션을 신속하게 배포하고 관리할 수 있습니다. Elastic Beanstalk를 사용하면 선택 또는 제어에 대한 제한 없이 관리 복잡성을 줄일 수 있습니다. 애플리케이션을 업로드하기만 하면 Elastic Beanstalk에서 용량 프로비저닝, 로드 밸런싱, 조정, 애플리케이션 상태 모니터링에 대한 세부 정보를 자동으로 처리합니다.

> Elastic Beanstalk는 Go, Java, .NET, Node.js, PHP, Python 및 Ruby에서 개발된 애플리케이션을 지원합니다. 애플리케이션을 배포할 때, Elastic Beanstalk가 선택된 지원 가능 플랫폼 버전을 구축하고 Amazon EC2 등의 AWS 리소스를 하나 이상 프로비저닝하여 애플리케이션을 실행합니다.

> Elastic Beanstalk 콘솔, AWS Command Line Interface(AWS CLI) 또는 eb(Elastic Beanstalk를 위해 특별히 설계된 고급 CLI)을(를) 사용하여 Elastic Beanstalk와 상호 작용할 수 있습니다.


AWS Elastic Beanstalk는 개발자가 애플리케이션 Code를 업로드하면

* Server Provisioning, Load Balancing, Auto Scaling, Monitoring 등 서버 관리 작업을 대부분 AWS가 처리하여 준다
* 또한 Log 및 지표(Metric)를 수집하고 분석하여 애플리케이션 성능을 최적화 해준다
* **그러므로 개발자는 오직 애플리케이션 개발에 집중할 수 있게 해준다**


### 처리 구조

* 클라이언트는 Elastic Beanstalk 애플리케이션에 HTTP 요청을 전송한다
* 그러면 배포된 애플리케이션 버전이 요청을 처리하고 응답을 반환하도록 Elastic Beanstalk가 허용한다
* S3는 다양한 애플리케이션 버전을 저장하는 데 사용된다

![화면 캡처 2023-05-11 152433](https://github.com/johndoekim/cloudnote/assets/127470168/fa00c2a3-9722-412c-9d64-44ecdb83c84c)

### 생성해보기
생성에 관한 옵션이 많지만, 가장 중요한 점 중 하나는 S3 접근 권한을 줘야 한다.
다음과 같이 성공.

![123](https://github.com/johndoekim/cloudnote/assets/127470168/f6a9edca-11b8-4fee-b581-a6590e6b9018)

![234](https://github.com/johndoekim/cloudnote/assets/127470168/202fce27-98d2-48af-a770-9a30a70e76f0)

![화면 캡처 2023-05-11 154446](https://github.com/johndoekim/cloudnote/assets/127470168/a90ff724-9995-4925-8262-51913ec45c32)

### 업데이트 및 배포

다음과 같이 명령어를 실행하여 임의의 테스트 앱을 만든다

![화면 캡처 2023-05-11 154613](https://github.com/johndoekim/cloudnote/assets/127470168/8f39fe39-2a91-40af-84de-26df91ce72cc)

파일을 업로드 한다.

![화면 캡처 2023-05-11 154812](https://github.com/johndoekim/cloudnote/assets/127470168/9ab3b9bd-59f2-41fe-9ff0-952af0b8d1f3)

결과 확인 !


![화면 캡처 2023-05-11 155355](https://github.com/johndoekim/cloudnote/assets/127470168/b04304bd-c793-45af-ba70-c97e092626db)


다음 버전으로 업데이트 후 확인 

![화면 캡처 2023-05-11 155614](https://github.com/johndoekim/cloudnote/assets/127470168/0e3fdc3b-65f5-4325-832a-18db07b867d5)




롤백도 가능하다.

![화면 캡처 2023-05-11 155754](https://github.com/johndoekim/cloudnote/assets/127470168/6706057d-fda7-4de3-a16e-03afef3c94f4)
![화면 캡처 2023-05-11 155809](https://github.com/johndoekim/cloudnote/assets/127470168/eda31cb9-3181-47f0-a29c-cb6b3db31f5c)


결과 확인 !

![화면 캡처 2023-05-11 155836](https://github.com/johndoekim/cloudnote/assets/127470168/d7e699a3-f0a1-49aa-9062-89199ff6a335)

이전 버전으로 되돌아갔음을 확인한다


마지막은 DNS 레코드를 만들어서 쉽게 접속 !(https로 연결)

![화면 캡처 2023-05-11 160325](https://github.com/johndoekim/cloudnote/assets/127470168/eaa73c0e-ebf5-404e-87ac-efa0cdd13c5a)



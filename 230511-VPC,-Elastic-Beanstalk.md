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

AWS Elastic Beanstalk는 개발자가 애플리케이션 Code를 업로드하면

* Server Provisioning, Load Balancing, Auto Scaling, Monitoring 등 서버 관리 작업을 대부분 AWS가 처리하여 준다
* 또한 Log 및 지표(Metric)를 수집하고 분석하여 애플리케이션 성능을 최적화 해준다
* **그러므로 개발자는 오직 애플리케이션 개발에 집중할 수 있게 해준다**
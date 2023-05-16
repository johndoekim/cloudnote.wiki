#  Azure 관리

## 파워쉘을 통한 관리

설치 명령어

`Install-Module -Name az -AllowClobber -Force`

접속 명령어

`Connect-AzAccount`


## CLI를 통한 관리

[설치](https://learn.microsoft.com/ko-kr/cli/azure/install-azure-cli)


디스크 조회

`az disk list -o table`

디스크 삭제

`az disk delete -n name -g msaRg`


### 템플릿을 통한 관리

json 파일을 받아서 설치

![화면 캡처 2023-05-16 112109](https://github.com/johndoekim/cloudnote/assets/127470168/7aaa496b-524e-440f-aeff-e6854386fb2f)


![화면 캡처 2023-05-16 112127](https://github.com/johndoekim/cloudnote/assets/127470168/af8db55d-27af-4593-ac37-55f3ec2ab6bb)


public IP를 받지 못하였을때 vm의 네트워크에 가서 퍼블릭 ip를 받아온다.



![화면 캡처 2023-05-16 112832](https://github.com/johndoekim/cloudnote/assets/127470168/9b20fb78-7f34-411f-8192-b442fa640243)







# Virtual Networks

AWS의 VPC 개념.

> Azure Virtual Network는 Azure의 개인 네트워크의 기본 구성 요소입니다. 가상 네트워크를 사용하면 Azure Virtual Machines(VM)과 같은 다양한 유형의 Azure 리소스가 서로, 인터넷 및 온-프레미스 네트워크와 안전하게 통신할 수 있습니다. 가상 네트워크는 사용자 고유의 데이터 센터에서 작동하는 기존 네트워크와 비슷합니다. Azure Virtual Network 확장, 가용성 및 격리와 같은 Azure 인프라의 추가 이점을 제공합니다.


## VN 설정해보기

1. 리소스 그룹을 생성한다
1. Virtual Network를 만든다. 서브넷을 두개 생성해준다.
1. Virtual Machine을 생성한다.
1. 생성한 VN에서 connected device를 선택해 각 VM에서 생성된 랜카드를 클릭하고 IP configurations - add에서 퍼블릭 IP를 부여해준다.
1. NSG를 생성해준다.(테스트를 위하여 80, 443 포트를 추가로 열어둠)
1. Private DNS도 설정해준다.
1. DNS 컨피그 네임을 설정해준다.
1. 외부(클라우드 플레어의 record 서비스 활용)하여 주소를 기억하기 편하게 만든다.

각각 CNAME으로 설정한 주소를 활용해 테스트.


![123](https://github.com/johndoekim/cloudnote/assets/127470168/2f944c28-2bca-4ff8-87bb-73db4cfb8046)
![화면 캡처 2023-05-16 140816](https://github.com/johndoekim/cloudnote/assets/127470168/0a2d7ba4-d44b-4f43-bc28-9fc96c447a4b)


![789](https://github.com/johndoekim/cloudnote/assets/127470168/3298505e-ec00-4826-ad44-4146ada279f6)
![890](https://github.com/johndoekim/cloudnote/assets/127470168/ae683d1a-050e-4b88-98d9-3a19bb485a08)



Private DNS 구성 확인을 위한 핑 테스트

![123](https://github.com/johndoekim/cloudnote/assets/127470168/23c6faa9-7ccb-487c-beeb-42049b588247)
![234](https://github.com/johndoekim/cloudnote/assets/127470168/84eaba1f-4ecf-4782-b171-4e59b0d36e27)


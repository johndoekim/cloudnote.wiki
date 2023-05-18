# Load Balancer
* 부하 분산
* 보안
* Inbound NAT(22(LB)) - 22(SSH))

1. VM2개 생성

1. 로드밸런서 설정

1. Inbound NAT를 통하여 특정 vm으로 접속 가능

<img width="843" alt="Screenshot 2023-05-18 at 10 42 31 AM" src="https://github.com/johndoekim/cloudnote/assets/127470168/664e082b-8ab6-4a56-88cc-6628dbc34659">


다음과 같이 확인 할 수 있다.

<img width="948" alt="Screenshot 2023-05-18 at 10 40 57 AM" src="https://github.com/johndoekim/cloudnote/assets/127470168/693ac374-cccb-4987-bd7d-f3d0065a19d3">
<img width="920" alt="Screenshot 2023-05-18 at 10 41 39 AM" src="https://github.com/johndoekim/cloudnote/assets/127470168/f423afd8-1bb6-43b3-9941-997fe9964a87">
<img width="865" alt="Screenshot 2023-05-18 at 10 42 24 AM" src="https://github.com/johndoekim/cloudnote/assets/127470168/cdba242e-39de-4490-a9e3-cb30a57efb4c">



# Application Gateway(RPS)
* 보안
* 편의성

<img width="689" alt="Screenshot 2023-05-18 at 5 04 27 PM" src="https://github.com/johndoekim/cloudnote/assets/127470168/1c60da94-3ec1-42f0-9634-9e2cc9d40a2d">


> Azure Application Gateway는 웹 애플리케이션에 대한 트래픽을 관리할 수 있도록 하는 웹 트래픽 부하 분산 장치입니다. 기존 부하 분산 장치는 전송 계층(OSI 계층 4 - TCP 및 UDP)에서 작동하고 원본 IP 주소와 포트를 기반으로 대상 IP 주소와 포트에 트래픽을 라우팅합니다.

> Application Gateway는 URI 경로 또는 호스트 헤더와 같은 HTTP 요청의 추가 특성을 기반으로 라우팅 결정을 내릴 수 있습니다. 예를 들어 들어오는 URL을 기반으로 하는 트래픽을 라우팅할 수 있습니다. 따라서 /images가 들어오는 URL에 있는 경우 이미지에 대해 구성된 서버(풀 라고도 함)의 특정 집합에 트래픽을 라우팅할 수 있습니다. /video가 URL에 있는 경우 해당 트래픽은 비디오에 최적화된 다른 풀로 라우팅됩니다.



<img width="560" alt="Screenshot 2023-05-18 at 2 44 39 PM" src="https://github.com/johndoekim/cloudnote/assets/127470168/c6b1c5ef-ca8d-4796-85fd-93221d7101ea">

<img width="1010" alt="Screenshot 2023-05-18 at 2 44 53 PM" src="https://github.com/johndoekim/cloudnote/assets/127470168/29f2b502-2724-4f58-88c6-5ca1cee8165a">

<img width="658" alt="Screenshot 2023-05-18 at 2 45 07 PM" src="https://github.com/johndoekim/cloudnote/assets/127470168/29800436-b44f-4a8f-b313-c869866a09e0">


# Front Door & CDN 
* CDN

CDN 기능을 하며 동일한 컨텐츠를 보여주지만 각 각 위치는 다르다. nslookup으로 확인 할 수 있다
<img width="829" alt="Screenshot 2023-05-18 at 1 53 10 PM" src="https://github.com/johndoekim/cloudnote/assets/127470168/8f8a9053-e050-4dd7-ace9-5db615d2d131">


# Traffic Manager
Azure Traffic Manager는 DNS 레이어에서 작업하여 선택한 라우팅 방법에 따라 들어오는 DNS 요청을 빠르고 효율적으로 보냅니다. 예를 들면, 가장 가까운 엔드포인트로 요청을 보내 애플리케이션의 응답성을 향상합니다.

## 장점 
### 유연한 트래픽 라우팅 옵션에서 선택
Azure Traffic Manager는 [여섯 가지 유형의 DNS 기반 트래픽 라우팅](https://go.microsoft.com/fwlink/?linkid=2213157), 즉 우선 순위, 성능, 지역, 가중치 라운드 로빈, 서브넷 및 다중 값을 제공합니다. 적합한 방법을 선택하거나 [중첩 프로필](https://go.microsoft.com/fwlink/?linkid=2213256)을 사용하여 결합하세요

### 앱 성능 및 콘텐츠 배달 개선
Traffic Manager는 네트워크 대기 시간이 가장 짧은 Azure 엔드포인트 또는 외부 위치로 사용자를 연결하여 애플리케이션의 응답성을 향상하고 콘텐츠 전송 시간을 단축합니다.


### 여러 위치로 사용자 트래픽 분산
Traffic Manager는 고객 트래픽을 전송하고 여러 클라우드 서비스 또는 여러 Azure Web Apps 등의 여러 위치로 분산할 수 있습니다. Traffic Manager는 지리적 라우팅 방법을 사용하여 지오펜싱 요구 사항을 충족하는 데에도 도움이 됩니다.


## 실행

VM을 한국과 미국으로 각각 만들어서 웹서버를 구동시킨다.

윈도우 웹 서버는 미국 리젼 VM에 위치하여 있고 리눅스 웹 서버는 한국 리젼 VM에 위치하여 있다.

<img width="1147" alt="Screenshot 2023-05-18 at 11 42 43 AM" src="https://github.com/johndoekim/cloudnote/assets/127470168/e7ad2f95-406a-4ea7-9e81-d42069fed8ee">

미국 ip로 접속하면 윈도우 웹서버로 연결

<img width="923" alt="Screenshot 2023-05-18 at 11 42 07 AM" src="https://github.com/johndoekim/cloudnote/assets/127470168/93555035-e035-4081-8887-128eb806c68d">

한국 ip로 접속하면 리눅스 웹서버로 연결

<img width="850" alt="Screenshot 2023-05-18 at 11 42 25 AM" src="https://github.com/johndoekim/cloudnote/assets/127470168/88526371-83d5-4e75-bef5-b0ad159689f5">

이렇게 한국 웹서버를 죽인 후 

<img width="507" alt="Screenshot 2023-05-18 at 11 52 01 AM" src="https://github.com/johndoekim/cloudnote/assets/127470168/cdfea16a-969e-4ab7-b9b1-5ef7048dc7e5">

degraded를 확인하고

<img width="1043" alt="Screenshot 2023-05-18 at 11 52 08 AM" src="https://github.com/johndoekim/cloudnote/assets/127470168/ab98d9f3-7a0d-465d-8544-03f3b7846042">



한국 ip로 접속 하더라도 미국에 위치한 VM의 웹서버에서 돌아가는 웹사이트로 연결해준다.

<img width="910" alt="Screenshot 2023-05-18 at 11 52 52 AM" src="https://github.com/johndoekim/cloudnote/assets/127470168/15fafd33-ede7-4da3-98d0-a859effb0d09">


***

# Storage 

<img width="957" alt="Screenshot 2023-05-18 at 5 42 02 PM" src="https://github.com/johndoekim/cloudnote/assets/127470168/837dbbef-f054-4aa1-8d73-9dd7309387e9">


### Storage Explore를 통한 관리

azure 포탈을 사용 할 수도 있지만 Azure Storage Explore를 사용 할 수도 있다. 이 때 주의할 점은 메인 테넌트에서 filter 옵션을 설정해야 subscription이 보이고
관리가 가능하다.

<img width="461" alt="Screenshot 2023-05-18 at 4 42 30 PM" src="https://github.com/johndoekim/cloudnote/assets/127470168/f91e809d-4856-4cb1-92c9-4fe5aaa7d926">




### Azure Static Website on SA

Storage Account를 생성 한 후 static website를 활성화 시키면 sa 컨테이너에 $Web이 생긴다. 그곳에 index.html을 올려두면 된다.

<img width="586" alt="Screenshot 2023-05-18 at 3 00 37 PM" src="https://github.com/johndoekim/cloudnote/assets/127470168/678eb2aa-014b-4ca1-8dcf-180d7ca202a8">


## Azure File Share

Azure Files는 산업 표준 [SMB(서버 메시지 블록) 프로토콜](https://learn.microsoft.com/ko-kr/windows/win32/fileio/microsoft-smb-protocol-and-cifs-protocol-overview), [NFS(네트워크 파일 시스템) 프로토콜](https://en.wikipedia.org/wiki/Network_File_System) 및 [Azure Files REST API](https://learn.microsoft.com/ko-kr/rest/api/storageservices/file-service-rest-api)를 통해 액세스할 수 있는 클라우드에서 완전 관리형 파일 공유를 제공합니다. Azure File 공유는 클라우드 또는 온-프레미스 배포를 통해 동시에 탑재될 수 있습니다. SMB Azure 파일 공유는 Windows, Linux, macOS 클라이언트에서 액세스할 수 있습니다. NFS Azure 파일 공유는 Linux 클라이언트에서 액세스할 수 있습니다. 또한 데이터가 사용되는 위치 근처에서 빠르게 액세스하기 위해 [Azure 파일 동기화](https://learn.microsoft.com/ko-kr/azure/storage/file-sync/file-sync-introduction)를 사용하여 SMB Azure 파일 공유를 Windows 서버에서 캐시할 수 있습니다.


### 장점

용이성. 

Azure 파일 공유가 컴퓨터에 탑재된 경우 데이터에 액세스하기 위해 특별한 작업을 수행할 필요가 없습니다. 파일 공유가 탑재된 경로로 이동하여 파일을 열거나 수정하기만 하면 됩니다.
공유 액세스 Azure 파일 공유는 산업 표준 SMB 및 NFS 프로토콜을 지원합니다. 즉, 애플리케이션 호환성에 대한 걱정 없이 온-프레미스 파일 공유를 Azure 파일 공유로 원활하게 바꿀 수 있습니다. 여러 머신, 애플리케이션 및 애플리케이션 인스턴스 간에 파일 시스템을 공유할 수 있다는 것은 공유성이 필요한 애플리케이션에 중요한 이점입니다.


완벽한 관리 

Azure 파일 공유는 하드웨어 또는 OS를 관리할 필요 없이 만들 수 있습니다. 즉 서버 OS를 중요한 보안 업그레이드로 패치하거나 결함이 있는 하드 디스크를 교체하지 않아도 된다는 것입니다.


스크립팅 및 도구 지원 

PowerShell cmdlet 및 Azure CLI를 사용하여 Azure 애플리케이션 관리의 일부로 Azure 파일 공유를 만들고, 탑재하고, 관리할 수 있습니다. Azure Portal 및 Azure Storage Explorer를 사용하여 Azure 파일 공유를 만들고 관리할 수 있습니다.
복원력. Azure Files는 처음부터 항상 사용할 수 있도록 빌드되었습니다. 온-프레미스 파일 공유를 Azure Files로 바꾸는 경우 로컬 정전 또는 네트워크 문제를 처리하기 위해 더 이상 주의할 필요가 없습니다.


친숙한 프로그래밍 

Azure에서 실행 중인 애플리케이션은 [파일 시스템 I/O API](https://learn.microsoft.com/ko-kr/dotnet/api/system.io.file)를 통해 공유 데이터에 액세스할 수 있습니다. 따라서 개발자는 기존의 코드와 기술을 이용하여 기존 애플리케이션을 마이그레이션할 수 있습니다. 시스템 IO API 외에도 [Azure Storage 클라이언트 라이브러리](https://learn.microsoft.com/ko-kr/previous-versions/azure/dn261237(v=azure.100)) 또는 [Azure Files REST API](https://learn.microsoft.com/ko-kr/rest/api/storageservices/file-service-rest-api)를 사용할 수 있습니다.




### 사용해보기

파일 쉐어에 파일을 업로드 한다.

<img width="825" alt="Screenshot 2023-05-18 at 5 24 25 PM" src="https://github.com/johndoekim/cloudnote/assets/127470168/b21f89be-8ddc-4306-87c1-8e71c7ef0425">


Azure에서 제공하는 스크립트를 vm 속 머신에 입력한다.

다음과 같이 네트워크 드라이브가 생성되며 파일이 쉽게 공유됨을 알 수 있다.

<img width="565" alt="Screenshot 2023-05-18 at 5 39 52 PM" src="https://github.com/johndoekim/cloudnote/assets/127470168/163f1b4a-bcf7-4be4-9507-17a2142e7a15">



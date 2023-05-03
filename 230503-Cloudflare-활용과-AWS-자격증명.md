# Cloudflare 터널 

## Cloudflare 터널 구성하기

1. Cloudflare 좌측 패널의 zero trust를 클릭한다.
1. 자신이 원하는 팀 이름을 입력한다.
1. 아래와 같이 터널을 클릭.

<img width="263" alt="Screenshot 2023-05-03 at 12 14 58 PM" src="https://user-images.githubusercontent.com/127470168/235826508-fff5d91c-12b3-41bb-9ebb-4e673f19f5b8.png">

4. 아래와 같이 원하는 환경을 클릭하여 설치한다(도커의 경우 `-d --name foo` 추가) 
<img width="1084" alt="Screenshot 2023-05-03 at 12 15 25 PM" src="https://user-images.githubusercontent.com/127470168/235826550-311a1b4e-9d1e-40eb-8515-aa300cf713d7.png">

## Cloudflare 터널을 이용하여 어플리케이션 접속하기
1. 터널 클릭 후 add a public host 클릭
1. subdomain 입력 후 type `http`, URL은 호스트 주소로 입력한다




## Cloudflare 접속 제한하기

1. Access - Application - Self-hosted 선택

1. 아래와 같이 설정하면 특정 이메일 주소로 코드를 받아야 접속 할 수 있게 만들 수 있다.

<img width="941" alt="Screenshot 2023-05-03 at 12 19 55 PM" src="https://user-images.githubusercontent.com/127470168/235826806-f83f383c-d2a7-4625-96dc-fd6e4acff6c9.png">



## SSH로 접속하기

### 엑세스 그룹 생성하기

다음과 같이 Group Configration에서 인증을 이메일 인증으로 한다.

<img width="761" alt="Screenshot 2023-05-03 at 12 34 43 PM" src="https://user-images.githubusercontent.com/127470168/235828112-b5ea63c8-db9d-4e72-bac3-165fcbc940fc.png">

### Self-Hosted Application 생성하기

1. Assign a group은 앞에서 만든 그룹을 선택한다.

1. Broser rendering을 꼭 `SSH`로 선택한다.


1. 기존 생성 터널을 클릭하여 Public hostname을 추가한다. 아래와 같이 추가한다.

<img width="1081" alt="Screenshot 2023-05-03 at 12 37 27 PM" src="https://user-images.githubusercontent.com/127470168/235828339-31272bfc-6198-42dc-b171-22c7b01c0e79.png">



### 결과 :

이메일을 입력해야 한다.

<img width="602" alt="Screenshot 2023-05-03 at 12 11 05 PM" src="https://user-images.githubusercontent.com/127470168/235828404-7d6aebf4-73d1-4145-9a17-c81809043bb6.png">

이메일로 코드가 온다.

<img width="689" alt="Screenshot 2023-05-03 at 12 12 07 PM" src="https://user-images.githubusercontent.com/127470168/235828415-a0d4ea66-0512-4993-b705-34b99d8de888.png">

휴대폰에서도 접속이 가능하며 조작이 가능하다.

![IMG_7145](https://user-images.githubusercontent.com/127470168/235828522-a1354b1f-6620-40cd-ad6c-00b9de1d5296.PNG)

각 각 파일을 생성하고 확인 할 수 있다.
<img width="1061" alt="Screenshot 2023-05-03 at 12 12 43 PM" src="https://user-images.githubusercontent.com/127470168/235828560-12e6ef0c-8ec2-4fbb-8cda-cecba8b1d990.png">



***


# AWS 자격 증명

## AWS Configure

AWS CLI를 사용하기.


awscli 패키지가 설치 되어 있어야 한다.

터미널 혹은 파워쉘에서 `aws --version`으로 설치를 확인한다



IAM으로 이동한다.


보안 자격 증명에서 access key pair를 생성한다.

<img width="1386" alt="Screenshot 2023-05-03 at 3 36 24 PM" src="https://user-images.githubusercontent.com/127470168/235848895-51579aed-0cd0-48a5-a379-b3a3178aaacf.png">

<img width="799" alt="Screenshot 2023-05-03 at 3 36 44 PM" src="https://user-images.githubusercontent.com/127470168/235848918-7ec6d35f-cdb8-4106-a5ea-d5786e05dbdf.png">


터미널에서 aws configure를 실행 후 받은 키 값의 페어를 넣는다.

<img width="547" alt="Screenshot 2023-05-03 at 3 59 43 PM" src="https://user-images.githubusercontent.com/127470168/235854162-3217f4b2-995d-48bd-8f25-7c8fc84cdeca.png">

다음과 같이 실행된다.

<img width="482" alt="Screenshot 2023-05-03 at 3 41 07 PM" src="https://user-images.githubusercontent.com/127470168/235854218-0e1c7a7f-9ba4-4723-957f-751d4cf89e97.png">



centos에서도 

`yum install -y python3 python3-pip `
`pip3 install awscli`

다음과 같은 명령어로 awscli를 설치 한다.


마찬가지로 aws configure를 실행 후 키 페어를 넣는다.

<img width="733" alt="Screenshot 2023-05-03 at 3 59 10 PM" src="https://user-images.githubusercontent.com/127470168/235854291-bacacb5d-fc0c-46ce-b8e3-0ee565b6fd62.png">


다음과 같이 aws 명령어를 사용 할 수 있다.


# IAM 계정 생성하고 권한 주기


<img width="1058" alt="Screenshot 2023-05-03 at 5 23 14 PM" src="https://user-images.githubusercontent.com/127470168/235868355-c07f4a27-8c22-4538-9338-75d87fc55f9d.png">

m4user2 계정에겐 s3 full access 권한만 부여

다다음과 같이 ec2는 접근 불가능 하다.


<img width="1137" alt="Screenshot 2023-05-03 at 5 19 17 PM" src="https://user-images.githubusercontent.com/127470168/235868909-3499ce07-c085-42da-a821-55c44b3559f0.png">

s3는 접근 가능하다

<img width="1362" alt="Screenshot 2023-05-03 at 5 26 05 PM" src="https://user-images.githubusercontent.com/127470168/235870052-b7295e3e-88ee-48f7-8fe5-e410d6780e72.png">



외부에서 접속하여 aws cli중 s3 관련 명령어를 사용할때도

s3 관련 권한이 있는 사용자 계정의 Access keys를 사용해야 접근 가능하다.

<img width="600" alt="Screenshot 2023-05-03 at 5 33 48 PM" src="https://user-images.githubusercontent.com/127470168/235870172-bb253422-4a1a-4a3b-821b-8f9c97aa756d.png">







***

## 각 OS별 사용자 계정

* Windows Server : administrator (암호 생성)
* Windows 10, 11 : 설치할 때 사용자를 생성(administrator는 비활성화 상태)
 - 관리자 권한으로 PowerShell(Terminal) 실행하여 `net users administrator /active:yes` 계정을 생성하고 `net users administrator *`로 암호를 만든다

* CentOS : root 계정(암호는 생성한 것)
* RHEL: root 계정(암호는 생성한 것)

### ec2에서

* Amazon Linux : ec2-user (Private Key required)
* Ubuntu: ubuntu (Private Key required)
* centos: centos (Private Key required)



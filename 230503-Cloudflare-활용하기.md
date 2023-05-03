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





# Cloudflare 터널 

## Cloudflare 터널 구성하기

Cloudflare 좌측 패널의 zero trust를 클릭한다.
자신이 원하는 팀 이름을 입력한다.
아래와 같이 터널을 클릭.

<img width="263" alt="Screenshot 2023-05-03 at 12 14 58 PM" src="https://user-images.githubusercontent.com/127470168/235826508-fff5d91c-12b3-41bb-9ebb-4e673f19f5b8.png">

아래와 같이 원하는 환경을 클릭하여 설치한다(도커의 경우 `-d --name foo` 추가) 
<img width="1084" alt="Screenshot 2023-05-03 at 12 15 25 PM" src="https://user-images.githubusercontent.com/127470168/235826550-311a1b4e-9d1e-40eb-8515-aa300cf713d7.png">

## Cloudflare 터널을 이용하여 어플리케이션 접속하기
터널 클릭 후 add a public host 클릭
subdomain 입력 후 type `http`, URL은 호스트 주소로 입력한다




## Cloudflare 접속 제한하기

Access - Application - Self-hosted 선택

아래와 같이 설정하면 특정 이메일 주소로 코드를 받아야 접속 할 수 있게 만들 수 있다.

<img width="941" alt="Screenshot 2023-05-03 at 12 19 55 PM" src="https://user-images.githubusercontent.com/127470168/235826806-f83f383c-d2a7-4625-96dc-fd6e4acff6c9.png">




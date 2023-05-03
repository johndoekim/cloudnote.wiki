# AWS 기초

## AWS VPC 생성하기

### 보안그룹
inbound에서 기본 규칙 삭제


<img width="1145" alt="Screenshot 2023-05-02 at 11 29 13 AM" src="https://user-images.githubusercontent.com/127470168/235566719-62868526-f9c0-4c20-ae53-4d01443c6e80.png">

`SSH 22`
`HTTP 80`
`TCP 8888`
`RDP 3389`
'DB 3306'

규칙 추가


## AWS EC2 생성하기

* ubuntu 22.04 
* 키 페어 생성
* 네트워크에서 기존 보안 그룹 선택
* 스토리지 20gb


## 도메인 구매(Route 53)

<img width="1439" alt="Screenshot 2023-05-02 at 11 12 54 AM" src="https://user-images.githubusercontent.com/127470168/235566605-3e697804-fd6d-4937-843d-c4f336ddaefb.png">




### 도메인에 record 등록

EC2 인스턴스의 Public IPv4 DNS를 복사

<img width="470" alt="Screenshot 2023-05-02 at 11 40 49 AM" src="https://user-images.githubusercontent.com/127470168/235575491-b8122cab-270a-4427-aa69-6c9970ac0290.png">


레코드 유형 : CNAME

레코드 이름 : ubuntu


<img width="1079" alt="Screenshot 2023-05-02 at 11 42 23 AM" src="https://user-images.githubusercontent.com/127470168/235568904-995b7505-422c-459d-948a-c6bf1298e77f.png">



## S3 Bucket 만들기


### 파일 업로드 공유 설정

<img width="824" alt="Screenshot 2023-05-02 at 1 32 05 PM" src="https://user-images.githubusercontent.com/127470168/235580594-4f444741-9866-4474-acc0-f90615077d3c.png">


### 스태틱 페이지 만들기

버킷을 도메인과 같은 주소로 만든다.

ex)`class.msamumbai.click`

<img width="800" alt="Screenshot 2023-05-02 at 1 57 42 PM" src="https://user-images.githubusercontent.com/127470168/235587582-5306324a-a216-4a30-a707-37f17b240a42.png">

index.html 파일을 업로드 하고 설정한다.



<img width="660" alt="Screenshot 2023-05-03 at 9 51 51 AM" src="https://user-images.githubusercontent.com/127470168/235816384-23e0727b-b5bf-405a-9c35-1a1f1d021fb5.png">


<img width="1038" alt="Screenshot 2023-05-03 at 9 52 20 AM" src="https://user-images.githubusercontent.com/127470168/235816387-6d2a0db2-e88e-425d-a3da-9e46a6761b5a.png">

<img width="798" alt="Screenshot 2023-05-03 at 9 52 34 AM" src="https://user-images.githubusercontent.com/127470168/235816391-b2e8b14e-c3d8-4df3-a8fc-8345fa80c2a9.png">

위의 세장과 같이 버켓 정책을 만든다.

버켓 정책을 만들때 마지막에 /*을 추가한다.



<img width="1401" alt="Screenshot 2023-05-03 at 9 54 01 AM" src="https://user-images.githubusercontent.com/127470168/235816393-d3f57984-54c3-4d54-bc29-a4f02febcdb7.png">


cloudflare의 자신의 도메인을 클릭하여 dns 설정에 가서 cname 클릭 후 target엔 버킷 스태틱 웹페이지의 엔드포인트를 설정한다.




## AWS RDS mysql 구축

* RDS는 관리형 서비스이므로 AWS가 MySQL 데이터베이스의 유지 관리, 업그레이드 및 백업을 처리한다. 따라서 애플리케이션 개발 및 유지 관리에 집중할 수 있는 시간과 리소스를 확보할 수 있다
* RDS는 기본 제공되는 고가용성 및 내결함성을 제공하므로 MySQL 데이터베이스가 여러 가용성 영역에 자동으로 복제된다. 따라서 장애나 중단이 발생하더라도 애플리케이션이 계속 작동할 수 있다
* 전반적으로, EC2 인스턴스에 MySQL을 설치 및 운영할 수 있지만, MySQL용 RDS를 사용하면 확장성, 안정성, 관리 용이성 측면에서 많은 이점을 제공한다


<img width="574" alt="Screenshot 2023-05-02 at 3 23 03 PM" src="https://user-images.githubusercontent.com/127470168/235593807-dfac48d9-0ef4-4866-831a-d9318ed14585.png">

그 후 보안규칙 inbound에서 3306 포트를 추가해준다.


cmd 환경에서 접속하기

`mysql -u admin -p --host msadb.ccub14loqzod.ap-south-1.rds.amazonaws.com`


## jupyter notebook 설치

`apt install python3-pip -y`

`pip3 install notebook`

`python3`

`from notebook.auth import passwd`

`passwd()`

결과로 나온 Hash값을 임시적으로 복사


`jupyter notebook --generate-config`

`vi /root/.jupyter/jupyter_notebook_config.py`

`c = get_config()`

`c.NotebookApp.passwd = u'복사한 password hash 값 붙여넣기'`

`c.NotebookApp.ip = '내부IP (10.0.16.77) 입력 '`


`jupyter-notebook --allow-root`

`http://10.0.16.77:8888로 열려 있음을 확인`

`ctrl + z`

`bg`

`disown -h`


`http://ubuntu.msamumbai.click:8888`



### 아파치 서버 설치

`apt install apache2 -y`

`echo "Welcome to my site" > index.html`

<img width="1014" alt="Screenshot 2023-05-02 at 4 11 00 PM" src="https://user-images.githubusercontent.com/127470168/235602873-33519a1d-de6a-4e45-b483-bfcc0dfe7d4f.png">

### php 서버 설치

`apt install php -y`

`echo "<?php phpinfo(); ?>" > /var/www/html/index.php`

<img width="971" alt="Screenshot 2023-05-02 at 4 13 20 PM" src="https://user-images.githubusercontent.com/127470168/235603059-1d1dfe85-7aaa-4b50-b0f9-fc9c9f8aa92a.png">



## CloudFlare DNS 이전

자신의 DNS 주소를 입력.

<img width="893" alt="Screenshot 2023-05-02 at 4 31 44 PM" src="https://user-images.githubusercontent.com/127470168/235612358-cb9d1df6-8a7b-4120-b8f8-3665fed044db.png">


<img width="495" alt="Screenshot 2023-05-02 at 4 31 59 PM" src="https://user-images.githubusercontent.com/127470168/235612135-df8b2669-a4fb-4d8c-ac37-734ea2e642c7.png">

이렇게 설정한다.



aws의 등록된 도메인에서 네임서버를 cloudflare 측에서 알려 주는것으로 바꾼다.

<img width="1384" alt="Screenshot 2023-05-02 at 5 40 15 PM" src="https://user-images.githubusercontent.com/127470168/235620069-3db106d1-5c50-4e20-b40e-d50abfe6994f.png">






이렇게 설정 하면 https로 접속된다


<img width="1068" alt="Screenshot 2023-05-02 at 5 06 51 PM" src="https://user-images.githubusercontent.com/127470168/235613144-0e6912d4-d91d-4fcd-95dd-e886bd7a510b.png">





***

user management(IAM, AZURE AD)
dns(ROUTE 53, DNS zones)

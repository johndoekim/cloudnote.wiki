# Security Group

You can use an Azure network security group to filter network traffic between Azure resources in an Azure virtual network. A network security group contains [security rules](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview#security-rules) that allow or deny inbound network traffic to, or outbound network traffic from, several types of Azure resources. For each rule, you can specify source and destination, port, and protocol.

![화면 캡처 2023-05-17 112102](https://github.com/johndoekim/cloudnote/assets/127470168/b98ad3a6-806d-4529-8d5c-2aebec5c5630)


## 실험해보기

다음과 같이 network sg를 설정한다.

![8](https://github.com/johndoekim/cloudnote/assets/127470168/8475d2d6-86b4-412a-b97d-78276f704916)

vm1은 nginx 접속에 성공, vm2,3는 실패한다.

![1](https://github.com/johndoekim/cloudnote/assets/127470168/965cd54a-b206-4a8c-a6c6-88f48d7075d1)
![2](https://github.com/johndoekim/cloudnote/assets/127470168/bd22d866-540f-4ff8-9a1e-6c69c838d6e9)
![3](https://github.com/johndoekim/cloudnote/assets/127470168/84eb8e6e-1d03-4d9d-aa29-9b5ec2974452)


VM1에서 VM2로 핑 성공

![4](https://github.com/johndoekim/cloudnote/assets/127470168/9697786e-ab1f-439b-9db1-d538ccf743ce)

VM1에서 VM3로 핑 실패

![5](https://github.com/johndoekim/cloudnote/assets/127470168/def2fa34-843d-405b-ae40-5243baa80d37)



VM2로 직접 SSH 연결은 실패.

VM1에서 VM2로 SSH 연결은 성공한다.

![6](https://github.com/johndoekim/cloudnote/assets/127470168/7e5125aa-fdfd-4c94-8eea-0e335c87c283)


VM2에서 VM3로 핑은 성공한다

![7](https://github.com/johndoekim/cloudnote/assets/127470168/46fceaf8-e8cd-405e-a81c-5ba84a674019)



즉 이와 같이 ASG와 NSG를 함께 설정하면 특정 VM들도 공인 아이피를 가지고 있지만 외부에선 접속이 불가능하며 특정 VM을 통하여 접속이 가능하다.
이는 보안 향상에 도움이 된다.


![화면 캡처 2023-05-17 112954](https://github.com/johndoekim/cloudnote/assets/127470168/e472c293-c0b7-40c0-a5cc-2a838ed6dfcb)

내부에선 외부로 통신이 가능하다.




***

# Peering

피어링된 가상 네트워크의 경우, 가상 네트워크의 리소스는 피어링된 가상 네트워크의 리소스와 직접 연결할 수 있습니다.

동일한 지역에서 피어링된 가상 네트워크에 있는 가상 머신 간의 네트워크 대기 시간은 단일 가상 네트워크 내의 대기 시간과 같습니다. 네트워크 처리량은 해당 크기에 비례하는 가상 머신에 허용되는 대역폭을 기반으로 합니다. 피어링 내에서 대역폭에 대한 추가 제한이 없습니다.

피어링된 가상 네트워크에 있는 가상 머신 간의 트래픽은 게이트웨이나 공용 인터넷을 통해서가 아니라 Microsoft 백본 인프라를 통해 직접 라우팅됩니다.




## Local Peering

피어링을 하지 않았을 경우 내부로의 vpc 통신은 기본적으로 불가능하다.

![화면 캡처 2023-05-17 150343](https://github.com/johndoekim/cloudnote/assets/127470168/001f8437-d9c8-4c4d-b177-5c03445318ad)




### vnet0에서 vnet1과 vnet2와의 피어링 설정


![화면 캡처 2023-05-17 151024](https://github.com/johndoekim/cloudnote/assets/127470168/c868b655-fe32-4ae4-93a4-48b5bb9ce001)


vnet 1,2에 자동으로 추가 되어 있다.

![화면 캡처 2023-05-17 151035](https://github.com/johndoekim/cloudnote/assets/127470168/440d5d01-3f04-4e3f-a7d1-fd651fd7aa84)

![화면 캡처 2023-05-17 151046](https://github.com/johndoekim/cloudnote/assets/127470168/60326bb2-adc7-49ee-9244-dfb9edf21134)



### 결과

이전에 되지 않았던 ping 통신이 정상적으로 가능하다.

![화면 캡처 2023-05-17 150701](https://github.com/johndoekim/cloudnote/assets/127470168/1f703a4a-6c88-4dbf-9fcd-0cc1f7678e0c)

![화면 캡처 2023-05-17 150934](https://github.com/johndoekim/cloudnote/assets/127470168/0a1907dd-1e90-43c3-adfb-ebd5b9ca06c7)



## Global Peering

서로 다른 리젼에서도 통신이 가능하다. 설정 방법은 위와 같고 다른 리젼에 있는 vn을 선택해주면 된다.

![화면 캡처 2023-05-17 155139](https://github.com/johndoekim/cloudnote/assets/127470168/e1973d48-9097-42d1-b66f-31d994a32b19)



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

# Volume Storage 

* • Container는 stateless라는 특징이 있어서 Container에 문제가 발생하거나 Node에 장애가 발생하더라도 자동으로 다시 생성되어 정상적으로 서비스를 할 수 있다
* • 하지만 여기에 한 가지 문제가 있다. 그동안 Container에 저장해 둔 데이터가 모두 사라진다는 것이다
* • Container 안(內)에 저장된 데이터는 해당 Container가 삭제되면 데이터도 모두 삭제된다
* • Container가 삭제되더라도 그동안 저장해 둔 데이터를 보존하기 위해서 데이터를 Container 외부(外)에 저장할 필요가 있다
* • Jenkins, MySQL 같은 Container는 반드시 데이터를 파일로 저장해야 하므로 데이터를 Container 외부에 저장할 필요가 있다
* • Volume을 사용하면 Pod이 재시작하더라도 데이터에 액세스할 수 있다
* • Persistent Volume을 사용하면 Pod이 원래 노드가 아닌 다른 노드에서 재시작해도 그동안 저장해 둔 데이터를 이용할 수 있다

* K8S는 Pod 단위로 관리하기 때문에 그 Pod에 속해 있는 여러개의 Container들이 Volume을 공유해서 사용한다

<img width="495" alt="Screenshot 2023-04-28 at 12 51 13 PM" src="https://user-images.githubusercontent.com/127470168/235050106-c767abbb-4ad7-4fba-ba75-f74806a90772.png">


## empty DIR 

* emptyDir은 Pod이 생성될때 만들어지고, Pod가 삭제될 때 같이 삭제되는 임시 볼륨(Temporary Volume)이다
* Pod 내의 Container에 문제(삭제 및 재시작)가 발생되어도 emptyDir은 삭제되지 않고 계속해서 사용이 가능하다


## hostPath
* hostPath는 Node의 Local Disk의 경로를 Pod에서 mount해서 사용한다
* 같은 hostPath에 있는 볼륨은 여러 Pod 사이에서 공유되어 사용된다
* Pod이 삭제되더라도 hostPath에 있는 파일들은 삭제되지 않고, 다른 Pod이 같은 hostPath를 마운트하게 되면 남아 있는 파일을 액세스한다.

<img width="871" alt="Screenshot 2023-04-28 at 12 53 05 PM" src="https://user-images.githubusercontent.com/127470168/235050278-e33fab21-2171-4200-8668-84ed5b7ca0fc.png">


* emptyDir은 Container를 재시작했을 때 Data를 보존하는 반면, hostPath는 Pod을 재시작했을 때도 Host에 Data가 남는다


## NFS Server
* K8S의 Volume으로 사용할 것을 Network에 있는 NFS Server로 지정
* Pod이 Cluster 내의 아무 Node에 생성되더라도 항상 Network로 Volume을 이용 가능


### 구축 시 주의점

* NFS 서버 호스트의 주소 입력
* path 지정
* 서비스 실행시 서비스의 selector 값을 Pod의 Label과 같게 지정한다.

<img width="881" alt="Screenshot 2023-04-28 at 12 55 01 PM" src="https://user-images.githubusercontent.com/127470168/235050503-9dc23139-d2f8-41b3-acbc-49d810fe55b6.png">


## PV(PersistentVolume)와 PVC(PersistentVolumeClaim)

Abstraction: PV and PVC provide an abstraction layer that decouples the storage provisioner from the pod using the storage. This means that applications can request storage without needing to know the details of how the storage is provisioned or managed.

Flexibility: PV and PVC allow administrators to configure different storage classes based on the requirements of the workload, such as storage capacity, performance, and availability. This enables developers to choose the right storage class for their applications and workloads.

Dynamic provisioning: Kubernetes can automatically provision storage resources when a PVC is created, based on the storage class and the available storage resources in the cluster. This simplifies the process of requesting and managing storage resources for developers.

Data persistence: PV and PVC enable data to persist beyond the lifetime of a pod, which means that data can survive pod failures or rescheduling. This is especially useful for stateful applications that require data to be available across multiple pods or replicas.


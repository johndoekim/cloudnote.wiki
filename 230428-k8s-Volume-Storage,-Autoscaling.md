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




# Kubernetes Autoscaling

## Cluster Autoscaler

* Pod이 node의 resource를 할당받지 못해 Pending될 때 node를 추가하여 이 문제를 해결하는 것
* 주로 CSP(Cloud Solution Provider)에서 이용

## Horizontal Pod Autoscaler(HPA)
* 반드시 k8s cluster의 kube-system에 Metrics Server가 존재해야 한다
* Deployment, RS, Service를 만들어서 Pod(=Application)을 운영한다
* Client의 다량 동시 접속으로 인해 Pod을 늘려야 하는 상황인데, 이 때 HPA가 Deployment에게 명령하여 Pod 수량을 늘리게 하여 안정적인 Client 접속을 보장한다

### HPA 동작 조건
* • HPA는 기본 30초 간격으로 Pod resource 사용량을 check하여 HPA에 설정한 임계값을 초과할 경우 Pod을 확장한다
* • HPA는 metrics가 안정되도록 하기 위해 HPA event 후에 3분을 기다린 후에 Scale out
* • HPA는 replicas의 수량이 요동치는 변동을 겪지 않도록 하기 위해 HPA event 후에 5분을 기다린 후에 Scale in
* • HPA는 Deployment에서 최적으로 동작한다. HPA에서 target으로 설정된 Deployment의 replicas를 직접적으로 수정하는 것은 바람직하지 않다


## Vertical Pod Autoscaler(VPA)

* • VPA의 metrics check 간격은 10초
* • VPA의 변경으로 인해 모든 Pod들이 Restart되는 것을 방지하기 위해 Pods Distribution Budget(PDB)가 반영
* • Pod을 Restart하지 않고 Resource를 변경할 수 없다
* • Pod은 Stop 된 후에 새로 할당된 resource들을 기반으로 rescheduling
* • VPA와 HPA는 서로 호환되지 않으며, 동일한 Pod에서 동작되지 않는다
* • Cluster 내에서 이둘을 사용하기 위해서는 구성할때 사용 범위를 확실하게 분리해야 한다
* • VPA는 resource request만 조정하고 limit은 설정하지 않으므로 오동작하는 application이 resource를 잠식할 수 있음에 주의한다
* • 할당된 CPU/Memory의 임계치를 넘으면 Pod Template을 변경하여 Pod의 resource 할당 값을 변경한 후 Pod을 다시 시작한다


### Vertical Pod autoscaling provides the following benefits


> Setting the right resource requests and limits for your workloads improves stability and cost efficiency. If your Pod resource sizes are smaller than your workloads require, your application can either be throttled or it can fail due to out-of-memory errors. If your resource sizes are too large, you have waste and, therefore, larger bills.
Cluster nodes are used efficiently because Pods use exactly what they need.
Pods are scheduled onto nodes that have the appropriate resources available.
You don't have to run time-consuming benchmarking tasks to determine the correct values for CPU and memory requests.
Reduced maintenance time because the autoscaler can adjust CPU and memory requests over time without any action on your part.



## Metrics Server

메트릭 설치
`kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml`


### troubleshooting
`kubectl edit deplotments.app -n kube-system metrics-server`

args에 추가

`- --kubelet-insecure-tls`

***

### HPA, VPA, CPU LIMIT

https://www.reddit.com/r/kubernetes/comments/12he7aa/cpu_limits/

https://www.reddit.com/r/kubernetes/comments/p7t5hl/hpa_vs_vpa/

https://www.reddit.com/r/kubernetes/comments/rpmeax/strategies_to_scale_on_kubernetes/


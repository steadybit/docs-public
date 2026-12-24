# Compatibility

Steadybit offers a wide variety of fault injections, checks and integrations (called [actions](../../concepts/actions/)) for chaos experiments. They are provided by Steadybit's open-source [extensions](../../integrate-with-steadybit/extensions/).\
These actions can be combined in a timeline-based editor to build your chaos engineering experiment.

This page gives you an overview of the supported technologies.\
A detailed list is available on the [Steadybit Reliability Hub](https://hub.steadybit.com).

## Supported CPU architectures

All host and container attacks run on both **x86-64** (`amd64`, `x86_64`) and **64-bit ARM** (`arm64`, `aarch64`) Linux. This covers AWS Graviton instances and Graviton-based EKS node groups, the ARM machine types of Azure and Google Cloud, ARM hardware on-prem, and Docker Desktop on Apple Silicon.

There is nothing to configure for this. The agent and extension container images are multi-architecture, and the `.deb` and `.rpm` packages are published for both architectures, so the same installation command works either way. Clusters that mix x86-64 and ARM nodes are supported too, as every node pulls the image matching its own architecture.

The Windows agent and extension-host-windows are x86-64 only, which is why the Windows rows below are marked `(x64)`.

## Containers

The following capabilities are available when targeting containers, running standalone or in a container orchestration platform like Kubernetes, on x86-64 as well as on 64-bit ARM nodes:

### Network attacks

|                                                                      | Block DNS | Block traffic | Corrupt outgoing packets | Delay outgoing traffic | Drop outgoing traffic | Limit outgoing bandwidth | DNS error injection | TCP reset |
|----------------------------------------------------------------------|-----------|---------------|--------------------------|------------------------|-----------------------|--------------------------|---------------------|-----------|
| Docker                                                               | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| CRI-O                                                                | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| containerd                                                           | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Kubernetes                                                           | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| [Red Hat OpenShift](#user-content-fn-7)[^7]                          | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| AWS Elastic Kubernetes Service (EKS)                                 | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| [AWS Elastic Container Service (ECS) on EC2](#user-content-fn-1)[^1] | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| AWS Elastic Container Service (ECS) on Fargate                       | ✅         | ✅             | ❌                        | ✅                      | ✅                     | ❌                        | ❌                   | ❌         |
| Google Kubernetes Engine (GKE)                                       | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Google Kubernetes Engine (GKE, [Autopilot](#user-content-fn-2)[^2])  | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ❌                   | ❌         |
| Azure Kubernetes Service (AKS)                                       | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| minikube                                                             | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |

### Resource attacks

|                                                                      | Fill disk | Fill memory | Stress CPU | Stress IO | Stress memory |
|----------------------------------------------------------------------|-----------|-------------|------------|-----------|---------------|
| Docker                                                               | ✅         | ✅           | ✅          | ✅         | ✅             |
| CRI-O                                                                | ✅         | ✅           | ✅          | ✅         | ✅             |
| containerd                                                           | ✅         | ✅           | ✅          | ✅         | ✅             |
| Kubernetes                                                           | ✅         | ✅           | ✅          | ✅         | ✅             |
| [Red Hat OpenShift](#user-content-fn-7)[^7]                          | ✅         | ✅           | ✅          | ✅         | ✅             |
| AWS Elastic Kubernetes Service (EKS)                                 | ✅         | ✅           | ✅          | ✅         | ✅             |
| [AWS Elastic Container Service (ECS) on EC2](#user-content-fn-1)[^1] | ✅         | ✅           | ✅          | ✅         | ✅             |
| AWS Elastic Container Service (ECS) on Fargate                       | ✅         | ❌           | ✅          | ✅         | ✅             |
| Google Kubernetes Engine (GKE)                                       | ✅         | ✅           | ✅          | ✅         | ✅             |
| Google Kubernetes Engine (GKE, [Autopilot](#user-content-fn-2)[^2])  | ✅         | ✅           | ✅          | ✅         | ✅             |
| Azure Kubernetes Service (AKS)                                       | ✅         | ✅           | ✅          | ✅         | ✅             |
| minikube                                                             | ✅         | ✅           | ✅          | ✅         | ✅             |

### State attacks

|                                                                      | Pause container | Stop container |
|----------------------------------------------------------------------|-----------------|----------------|
| Docker                                                               | ✅               | ✅              |
| CRI-O                                                                | ✅               | ✅              |
| containerd                                                           | ✅               | ✅              |
| Kubernetes                                                           | ✅               | ✅              |
| [Red Hat OpenShift](#user-content-fn-7)[^7]                          | ✅               | ✅              |
| AWS Elastic Kubernetes Service (EKS)                                 | ✅               | ✅              |
| [AWS Elastic Container Service (ECS) on EC2](#user-content-fn-1)[^1] | ✅               | ✅              |
| AWS Elastic Container Service (ECS) on Fargate                       | ❌               | ✅              |
| Google Kubernetes Engine (GKE)                                       | ✅               | ✅              |
| Google Kubernetes Engine (GKE, [Autopilot](#user-content-fn-2)[^2])  | ✅               | ✅              |
| Azure Kubernetes Service (AKS)                                       | ✅               | ✅              |
| minikube                                                             | ✅               | ✅              |

## Kubernetes

Steadybit's capabilities for [containers](./#containers) and [physical and virtual hosts](./#physical-and-virtual-hosts) also work within Kubernetes clusters:

{% content-ref url="./#containers" %}
[#containers](./#containers)
{% endcontent-ref %}

{% content-ref url="./#physical-and-virtual-hosts" %}
[#physical-and-virtual-hosts](./#physical-and-virtual-hosts)
{% endcontent-ref %}

On top, Steadybit supports attacks based on the Kubernetes API:

### Attacks

|                                             | Cause crash loop | Delete pod | Drain node | Rollout restart deployment | Rollout restart Argo | Scale deployment | Scale ReplicaSet | Scale StatefulSet | Set image | Taint node |
|---------------------------------------------|------------------|------------|------------|----------------------------|----------------------|------------------|------------------|-------------------|-----------|------------|
| Kubernetes                                  | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |
| [Red Hat OpenShift](#user-content-fn-7)[^7] | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |
| AWS Elastic Kubernetes Service (EKS)        | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |
| Google Kubernetes Engine (GKE)              | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |
| Google Kubernetes Engine (GKE, Autopilot)   | ✅                | ✅          | ❌          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ❌          |
| Azure Kubernetes Service (AKS)              | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |
| minikube                                    | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |

### Checks

|                                             | DaemonSet pod count | Deployment pod count | Deployment rollout status | Node count | ReplicaSet pod count | StatefulSet pod count |
|---------------------------------------------|---------------------|----------------------|---------------------------|------------|----------------------|-----------------------|
| Kubernetes                                  | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| [Red Hat OpenShift](#user-content-fn-7)[^7] | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| AWS Elastic Kubernetes Service (EKS)        | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| Google Kubernetes Engine (GKE)              | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| Google Kubernetes Engine (GKE, Autopilot)   | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| Azure Kubernetes Service (AKS)              | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| minikube                                    | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |

### Other actions

|                                             | Display pod count metrics | Display Kubernetes event logs |
|---------------------------------------------|---------------------------|-------------------------------|
| Kubernetes                                  | ✅                         | ✅                             |
| [Red Hat OpenShift](#user-content-fn-7)[^7] | ✅                         | ✅                             |
| AWS Elastic Kubernetes Service (EKS)        | ✅                         | ✅                             |
| Google Kubernetes Engine (GKE)              | ✅                         | ✅                             |
| Google Kubernetes Engine (GKE, Autopilot)   | ✅                         | ✅                             |
| Azure Kubernetes Service (AKS)              | ✅                         | ✅                             |
| minikube                                    | ✅                         | ✅                             |

### Ingress controller attacks

Steadybit can interfere with traffic routed through ingress controllers in the cluster:

|                                           | HAProxy block traffic | HAProxy delay traffic | NGINX block traffic | NGINX delay traffic |
|-------------------------------------------|-----------------------|-----------------------|---------------------|---------------------|
| Kubernetes                                | ✅                     | ✅                     | ✅                   | ✅                   |
| Red Hat OpenShift                         | ✅                     | ✅                     | ✅                   | ✅                   |
| AWS Elastic Kubernetes Service (EKS)      | ✅                     | ✅                     | ✅                   | ✅                   |
| Google Kubernetes Engine (GKE)            | ✅                     | ✅                     | ✅                   | ✅                   |
| Google Kubernetes Engine (GKE, Autopilot) | ✅                     | ✅                     | ✅                   | ✅                   |
| Azure Kubernetes Service (AKS)            | ✅                     | ✅                     | ✅                   | ✅                   |
| minikube                                  | ✅                     | ✅                     | ✅                   | ✅                   |

{% hint style="warning" %}
HAProxy Block Traffic and HAProxy Delay Traffic are deprecated and will be removed in a future release. They support the community [HAProxy Kubernetes Ingress Controller](https://github.com/haproxytech/kubernetes-ingress) up to 3.2.x (Helm chart 1.54.x and older). Version 3.4.0 and later removed the config snippets these attacks rely on and are not supported. The OpenShift router is not supported.
{% endhint %}

## Physical and virtual hosts

The following attacks are available when working with physical hosts and virtual machines. Every Linux distribution listed below is supported on x86-64 and on 64-bit ARM alike; only the Windows rows are limited to x86-64. See [Supported CPU architectures](./#supported-cpu-architectures) for details.

### Network attacks

|                           | Block DNS | Block traffic | Corrupt outgoing packets | Delay outgoing traffic | Drop outgoing traffic | Limit outgoing bandwidth | DNS error injection | TCP reset |
|---------------------------|-----------|---------------|--------------------------|------------------------|-----------------------|--------------------------|---------------------|-----------|
| Ubuntu 20.04              | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Ubuntu 22.04              | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Ubuntu 24.04              | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Fedora latest             | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Debian Bookworm           | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Amazon Linux 2023         | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Windows 11 (x64)          | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ❌                   | ❌         |
| Windows Server 2022 (x64) | ✅         | ✅             | ✅                        | ✅                      | ✅                     | ✅                        | ❌                   | ❌         |

{% hint style="info" %}
Other .exe, .deb and .rpm-based distributions will most likely work, too, but aren't explicitly tested.
{% endhint %}

### Resource attacks

|                           | Fill disk | Fill memory | Stress CPU | Stress IO | Stress memory | Limit CPU |
|---------------------------|-----------|-------------|------------|-----------|---------------|-----------|
| Ubuntu 20.04              | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Ubuntu 22.04              | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Ubuntu 24.04              | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Fedora latest             | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Debian Bookworm           | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Amazon Linux 2023         | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Windows 11 (x64)          | ✅         | ✅           | ✅          | ✅         | ❌             | ❌         |
| Windows Server 2022 (x64) | ✅         | ✅           | ✅          | ✅         | ❌             | ❌         |

{% hint style="info" %}
Other .deb and .rpm-based distributions will most likely work, too, but aren't explicitly tested.
{% endhint %}

### State attacks

|                           | Shutdown host | Stop process | Time travel | Trigger kernel panic |
|---------------------------|---------------|--------------|-------------|----------------------|
| Ubuntu 20.04              | ✅             | ✅            | ✅           | ✅                    |
| Ubuntu 22.04              | ✅             | ✅            | ✅           | ✅                    |
| Ubuntu 24.04              | ✅             | ✅            | ✅           | ✅                    |
| Fedora latest             | ✅             | ✅            | ✅           | ✅                    |
| Debian Bookworm           | ✅             | ✅            | ✅           | ✅                    |
| Amazon Linux 2023         | ✅             | ✅            | ✅           | ✅                    |
| Windows 11 (x64)          | ✅             | ✅            | ✅           | ❌                    |
| Windows Server 2022 (x64) | ✅             | ✅            | ✅           | ❌                    |

{% hint style="info" %}
Other .deb and .rpm-based distributions will most likely work, too, but aren't explicitly tested.
{% endhint %}

## Cloud providers

Steadybit supports fault injection on all major cloud providers and an ever-growing list of managed services.

### AWS

#### AWS EC2

Steadybit's capabilities for [physical and virtual hosts](./#physical-and-virtual-hosts) also work for AWS EC2 environments:

{% content-ref url="./#physical-and-virtual-hosts" %}
[#physical-and-virtual-hosts](./#physical-and-virtual-hosts)
{% endcontent-ref %}

On top, Steadybit supports attacks based on the AWS EC2 API:

|              | Hibernate | Reboot | Start | Stop | Terminate |
|--------------|-----------|--------|-------|------|-----------|
| EC2 instance | ✅         | ✅      | ✅     | ✅    | ✅         |

#### AWS ECS on EC2

Steadybit's capabilities for [AWS EC2s](./#aws-ec2), and [containers](./#containers) also work for AWS ECS on EC2 environments:

{% content-ref url="./#aws-ec2" %}
[#aws-ec2](./#aws-ec2)
{% endcontent-ref %}

{% content-ref url="./#containers" %}
[#containers](./#containers)
{% endcontent-ref %}

On top, Steadybit provides capabilities based on the AWS ECS API:

{% include "fragment-aws-ecs-service.md" %}

#### AWS ECS on Fargate

Steadybit's capabilities for [containers](./#containers) also work for AWS ECS on Fargate environments:

{% content-ref url="./#containers" %}
[#containers](./#containers)
{% endcontent-ref %}

On top, Steadybit provides capabilities based on the AWS ECS API:

{% include "fragment-aws-ecs-service.md" %}

#### AWS EKS (Elastic Kubernetes Service)

Steadybit's capabilities for [containers](./#containers), [Kubernetes](./#kubernetes) and [AWS EC2s](./#aws-ec2) also work for AWS EKS environments:

{% content-ref url="./#containers" %}
[#containers](./#containers)
{% endcontent-ref %}

{% content-ref url="./#kubernetes" %}
[#kubernetes](./#kubernetes)
{% endcontent-ref %}

{% content-ref url="./#aws-ec2" %}
[#aws-ec2](./#aws-ec2)
{% endcontent-ref %}

#### AWS ELB (Elastic Load Balancing)

Steadybit supports attacks based on the AWS ALB API:

|     | Return static response |
|-----|------------------------|
| ALB | ✅                      |

#### AWS ElastiCache

Steadybit supports attacks based on the AWS ElastiCache API:

|             | Node group failover |
|-------------|---------------------|
| ElastiCache | ✅                   |

#### AWS Fault Injection Service (FIS)

Steadybit integrates with AWS FIS experiment templates, which makes it easy to inject faults into additional managed services. See the [AWS extension](https://hub.steadybit.com/target/com.steadybit.extension_aws.fis-experiment-template) for more details.

|     | Start experiment template |
|-----|---------------------------|
| FIS | ✅                         |

#### AWS Lambda

Steadybit supports attacks based on the failure injection wrapper [failure-lambda](https://github.com/steadybit/failure-lambda):

|        | Block TCP connections | Fill disk | Inject exception | Inject latency | Inject status code |
|--------|-----------------------|-----------|------------------|----------------|--------------------|
| Lambda | ✅                     | ✅         | ✅                | ✅              | ✅                  |

#### AWS Managed Streaming for Kafka (MSK)

Steadybit's capabilities for [Kafka](./#kafka) also work for AWS MSK environments:

{% content-ref url="./#kafka" %}
[#kafka](./#kafka)
{% endcontent-ref %}

On top, Steadybit provides capabilities based on the AWS MSK API:

|     | Broker reboot |
|-----|---------------|
| MSK | ✅             |

#### AWS Relational Database Service (RDS)

Steadybit provides capabilities based on the AWS RDS API for RDS clusters and instances.

**RDS Clusters**

|             | Cluster failover |
|-------------|------------------|
| RDS cluster | ✅                |

**RDS Instance**

|              | Reboot | Stop |
|--------------|--------|------|
| RDS instance | ✅      | ✅    |

#### Other AWS services

Steadybit has cross-service capabilities like simulating a full [availability zone outage](https://hub.steadybit.com/target/com.steadybit.extension_aws.zone) or [partial zone outage via subnets](https://hub.steadybit.com/target/com.steadybit.extension_aws.ec2-subnet).

Additional managed services are covered via [AWS FIS](./#aws-fault-injection-service-fis), or will be added to Steadybit natively in the future.

### Azure

#### Azure Kubernetes Service (AKS)

Steadybit's capabilities for [containers](./#containers), [Kubernetes](./#kubernetes) and [Azure VMs](./#azure-virtual-machines-vms) also work for Azure AKS environments:

{% content-ref url="./#containers" %}
[#containers](./#containers)
{% endcontent-ref %}

{% content-ref url="./#kubernetes" %}
[#kubernetes](./#kubernetes)
{% endcontent-ref %}

{% content-ref url="./#azure-virtual-machines-vms" %}
[#azure-virtual-machines-vms](./#azure-virtual-machines-vms)
{% endcontent-ref %}

#### Azure Event Hub

Steadybit's capabilities for [Kafka](./#kafka) also work for Azure Event Hub leveraging Kafka-compatibility:

{% content-ref url="./#kafka" %}
[#kafka](./#kafka)
{% endcontent-ref %}

#### Azure Virtual Machines (VMs)

Steadybit's capabilities for [physical and virtual hosts](./#physical-and-virtual-hosts) also work for Azure Virtual Machines (VMs):

{% content-ref url="./#physical-and-virtual-hosts" %}
[#physical-and-virtual-hosts](./#physical-and-virtual-hosts)
{% endcontent-ref %}

On top, Steadybit supports attacks based on the Azure VMs API:

**Virtual Machine**

|                 | Reboot | Delete | Stop | Deallocate |
|-----------------|--------|--------|------|------------|
| Virtual machine | ✅      | ✅      | ✅    | ✅          |

**Virtual Machine Scale Set Instances**

|                    | Reboot | Delete | Stop | Deallocate |
|--------------------|--------|--------|------|------------|
| Scale set instance | ✅      | ✅      | ✅    | ✅          |

#### Azure Functions

Steadybit supports application-level fault injections for Azure Functions:

|                | Inject exception | Fill disk | Inject latency | Inject status code |
|----------------|------------------|-----------|----------------|--------------------|
| Azure Function | ✅                | ✅         | ✅              | ✅                  |

#### Azure Container Apps

Steadybit supports application-level fault injections for Azure Container Apps:

|                     | Inject exception | Fill disk | Inject latency | Inject status code |
|---------------------|------------------|-----------|----------------|--------------------|
| Azure Container App | ✅                | ✅         | ✅              | ✅                  |

#### Azure Network Security Groups

Steadybit supports network attacks via Azure NSGs:

|                        | Block hosts |
|------------------------|-------------|
| Network security group | ✅           |

#### Other Azure services

More Azure services will be added to the [Azure](https://hub.steadybit.com/extension/com.steadybit.extension_azure) extension in the future.

### GCP

#### Google Kubernetes Engine (GKE)

Steadybit's capabilities for [containers](./#containers), [Kubernetes](./#kubernetes) and [GCP VMs](./#gcp-virtual-machines-vms) also work for Google GKE:

{% content-ref url="./#containers" %}
[#containers](./#containers)
{% endcontent-ref %}

{% content-ref url="./#kubernetes" %}
[#kubernetes](./#kubernetes)
{% endcontent-ref %}

{% content-ref url="./#gcp-virtual-machines-vms" %}
[#gcp-virtual-machines-vms](./#gcp-virtual-machines-vms)
{% endcontent-ref %}

#### GCP Virtual Machines (VMs)

Steadybit's capabilities for [physical and virtual hosts](./#physical-and-virtual-hosts) also work for GCP Virtual Machines (VMs):

{% content-ref url="./#physical-and-virtual-hosts" %}
[#physical-and-virtual-hosts](./#physical-and-virtual-hosts)
{% endcontent-ref %}

On top, Steadybit supports attacks based on the GCP VMs API:

|                 | Reset | Delete | Stop | Suspend |
|-----------------|-------|--------|------|---------|
| Virtual machine | ✅     | ✅      | ✅    | ✅       |

#### Other GCP services

More GCP services will be added to the [GCP](https://hub.steadybit.com/extension/com.steadybit.extension_gcp) extension in the future.

## Cloud Foundry

Steadybit supports the following capabilities for Cloud Foundry applications:

|             | Check app state | Restart app | Stop app |
|-------------|-----------------|-------------|----------|
| Application | ✅               | ✅           | ✅        |

## Service mesh & API gateway

Steadybit provides the following fault injections for service meshes and API gateways.

|       | gRPC abort | HTTP abort | HTTP delay |
|-------|------------|------------|------------|
| Istio | ✅          | ✅          | ✅          |
| Kong  | ❌          | ✅          | ❌          |

## Kafka

Steadybit offers comprehensive support for chaos experiments on Kafka infrastructure.

### Broker

|                                       | Check broker state | Limit connection creation rate | Limit IO thread | Limit network threads | Reduce message batch size |
|---------------------------------------|--------------------|--------------------------------|-----------------|-----------------------|---------------------------|
| Unmanaged Kafka                       | ✅                  | ✅                              | ✅               | ✅                     | ✅                         |
| AWS Managed Streaming for Kafka (MSK) | ✅                  | ✅                              | ✅               | ✅                     | ✅                         |
| Azure Event Hub (Kafka)               | ✅                  | ✅                              | ✅               | ✅                     | ✅                         |

### Consumer

|                                       | Check consumer state | Check topic lag | Deny access |
|---------------------------------------|----------------------|-----------------|-------------|
| Unmanaged Kafka                       | ✅                    | ✅               | ✅           |
| AWS Managed Streaming for Kafka (MSK) | ✅                    | ✅               | ✅           |
| Azure Event Hub (Kafka)               | ✅                    | ✅               | ✅           |

### Topics

|                                       | Check partitions | Produce records | Delete records | Partition leader election |
|---------------------------------------|------------------|-----------------|----------------|---------------------------|
| Unmanaged Kafka                       | ✅                | ✅               | ✅              | ✅                         |
| AWS Managed Streaming for Kafka (MSK) | ✅                | ✅               | ✅              | ✅                         |
| Azure Event Hub (Kafka)               | ✅                | ✅               | ✅              | ✅                         |

## Redis

Steadybit offers attacks and checks for Redis databases and instances.

### Database

|          | Cache expiration |
|----------|------------------|
| Database | ✅                |

### Instance

|          | Check connections | Check latency | Check memory | Check replication | Client pause | Connection exhaustion | MaxMemory limit | Sentinel stop |
|----------|-------------------|---------------|--------------|-------------------|--------------|-----------------------|-----------------|---------------|
| Instance | ✅                 | ✅             | ✅            | ✅                 | ✅            | ✅                     | ✅               | ✅             |

## RabbitMQ

Steadybit offers attacks and checks for RabbitMQ infrastructure.

### Node

|      | Check Node |
|------|------------|
| Node | ✅          |

### Queue

|       | Alter max length | Check backlog | Publish records |
|-------|------------------|---------------|-----------------|
| Queue | ✅                | ✅             | ✅               |

## CI/CD

Steadybit integrates with the following CI/CD systems for triggering jobs from experiments:

|         | Run job |
|---------|---------|
| Jenkins | ✅       |

Triggering a Steadybit experiment from a CI/CD pipeline works with all products by using the [CLI](../../integrate-with-steadybit/cli.md) or the [API](../../integrate-with-steadybit/api/api.md).

## Java Virtual Machine (JVM) / Spring applications

Steadybit supports the following application-level faults for JVM- and Spring-based applications.
These don't require any dependencies and work at runtime via bytecode manipulation.

|                 | Spring controller delay | Spring controller exception | HTTP client delay | HTTP client status | Method delay | Method exception | JDBC template delay | JDBC template exception |
|-----------------|-------------------------|-----------------------------|-------------------|--------------------|--------------|------------------|---------------------|-------------------------|
| JVM application | ✅                       | ✅                           | ✅                 | ✅                  | ✅            | ✅                | ✅                   | ✅                       |

## Observability

Steadybit supports the following observability-related experiment actions:

|                                     | [Check for alerts](#user-content-fn-3)[^3] | [Mute alerts](#user-content-fn-3)[^3] | [Send events](#user-content-fn-4)[^4] |
|-------------------------------------|--------------------------------------------|---------------------------------------|---------------------------------------|
| AppDynamics                         | ✅                                          | ✅                                     | ❌                                     |
| Datadog                             | ✅                                          | ✅                                     | ✅                                     |
| Dynatrace                           | ✅                                          | ✅                                     | ✅                                     |
| Grafana                             | ✅                                          | ❌                                     | ✅                                     |
| Instana                             | ✅                                          | ✅                                     | ❌                                     |
| [New Relic](#user-content-fn-6)[^6] | ✅                                          | ✅                                     | ✅                                     |
| Prometheus                          | ✅                                          | ❌                                     | ❌                                     |
| Splunk Observability Cloud          | ✅                                          | ❌                                     | ✅                                     |
| Splunk Platform                     | ✅                                          | ❌                                     | ❌                                     |
| StackState                          | ✅                                          | ❌                                     | ❌                                     |

## Load and API testing

Steadybit integrates with the following load- and API-testing solutions:

|                                                       | Run test from experiment | Run experiment from test    |
|-------------------------------------------------------|--------------------------|-----------------------------|
| Micro Focus LoadRunner Professional                   | ❌                        | ✅                           |
| Micro Focus LoadRunner Enterprise                     | ❌                        | ✅                           |
| Gatling                                               | ✅                        | [✅](#user-content-fn-5)[^5] |
| JMeter                                                | ✅                        | [✅](#user-content-fn-5)[^5] |
| k6                                                    | ✅                        | ✅                           |
| k6 Cloud                                              | ✅                        | ✅                           |
| Postman                                               | ✅                        | [✅](#user-content-fn-5)[^5] |
| Custom HTTP check (fixed amount, periodic, bandwidth) | ✅                        | [✅](#user-content-fn-5)[^5] |

[^1]: extension-host and extension-container need to run in privileged mode, and the extensions require network mode host.

[^2]: Allow-listing Steadybit is required for container-level attacks in Autopilot-managed GKE clusters. Container attacks in the following namespaces are\
    disabled: `kube-system`, `gke-gmp-system`, `composer-system`, `gke-managed-*`

[^3]: Different observability integrations use different names for these actions. Check the [Steadybit Reliability Hub](https://hub.steadybit.com) for more\
    details.

[^4]: Synthetic events will be sent to the observability solution to mark the beginning and end of every experiment action to facilitate root cause analysis.

[^5]: Experiments can be triggered from tests using Steadybit's HTTP API.

[^6]: Steadybit integrates with New Relic's Workload and Incident alerting.

[^7]: Tested with OpenShift 4.18, 4.20, and 4.22. Other versions may work as well, but aren't explicitly tested yet.
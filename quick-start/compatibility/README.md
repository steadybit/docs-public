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

|                                                                      | Block DNS | Block Traffic | Corrupt Outgoing Packages | Delay Outgoing Traffic | Drop Outgoing Traffic | Limit Outgoing Bandwidth | DNS Error Injection | TCP Reset |
|----------------------------------------------------------------------|-----------|---------------|---------------------------|------------------------|-----------------------|--------------------------|---------------------|-----------|
| Docker                                                               | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| CRI-O                                                                | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| containerd                                                           | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Kubernetes                                                           | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| [Red Hat OpenShift](#user-content-fn-7)[^7]                          | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| AWS Elastic Kubernetes Service (EKS)                                 | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| [AWS Elastic Container Service (ECS) on EC2](#user-content-fn-1)[^1] | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| AWS Elastic Container Service (ECS) on Fargate                       | ✅         | ✅             | ❌                         | ✅                      | ✅                     | ❌                        | ❌                   | ❌         |
| Google Kubernetes Engine (GKE)                                       | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Google Kubernetes Engine (GKE, [Autopilot](#user-content-fn-2)[^2])  | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ❌                   | ❌         |
| Azure Kubernetes Service (AKS)                                       | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| minikube                                                             | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |

### Resource attacks

|                                                                      | Fill Disk | Fill Memory | Stress CPU | Stress IO | Stress Memory |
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

|                                                                      | Pause Container | Stop Container |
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

|                                             | Cause Crash Loop | Delete Pod | Drain Node | Rollout Restart Deployment | Rollout Restart Argo | Scale Deployment | Scale ReplicaSet | Scale StatefulSet | Set Image | Taint Node |
|---------------------------------------------|------------------|------------|------------|----------------------------|----------------------|------------------|------------------|-------------------|-----------|------------|
| Kubernetes                                  | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |
| [Red Hat OpenShift](#user-content-fn-7)[^7] | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |
| AWS Elastic Kubernetes Service (EKS)        | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |
| Google Kubernetes Engine (GKE)              | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |
| Google Kubernetes Engine (GKE, Autopilot)   | ✅                | ✅          | ❌          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ❌          |
| Azure Kubernetes Service (AKS)              | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |
| minikube                                    | ✅                | ✅          | ✅          | ✅                          | ✅                    | ✅                | ✅                | ✅                 | ✅         | ✅          |

### Checks

|                                             | DaemonSet Pod Count | Deployment Pod Count | Deployment Rollout Status | Node Count | ReplicaSet Pod Count | StatefulSet Pod Count |
|---------------------------------------------|---------------------|----------------------|---------------------------|------------|----------------------|-----------------------|
| Kubernetes                                  | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| [Red Hat OpenShift](#user-content-fn-7)[^7] | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| AWS Elastic Kubernetes Service (EKS)        | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| Google Kubernetes Engine (GKE)              | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| Google Kubernetes Engine (GKE, Autopilot)   | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| Azure Kubernetes Service (AKS)              | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |
| minikube                                    | ✅                   | ✅                    | ✅                         | ✅          | ✅                    | ✅                     |

### Other actions

|                                             | Display Pod Count Metrics | Display Kubernetes Event Logs |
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

|                                           | HAProxy Block Traffic | HAProxy Delay Traffic | Nginx Block Traffic | Nginx Delay Traffic |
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

|                           | Block DNS | Block Traffic | Corrupt Outgoing Packages | Delay Outgoing Traffic | Drop Outgoing Traffic | Limit Outgoing Bandwidth | DNS Error Injection | TCP Reset |
|---------------------------|-----------|---------------|---------------------------|------------------------|-----------------------|--------------------------|---------------------|-----------|
| Ubuntu 20.04              | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Ubuntu 22.04              | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Ubuntu 24.04              | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Fedora Latest             | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Debian Bookworm           | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Amazon Linux 2023         | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ✅                   | ✅         |
| Windows 11 (x64)          | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ❌                   | ❌         |
| Windows Server 2022 (x64) | ✅         | ✅             | ✅                         | ✅                      | ✅                     | ✅                        | ❌                   | ❌         |

{% hint style="info" %}
Other .exe, .deb and .rpm-based distributions will most likely work, too, but aren't explicitly tested.
{% endhint %}

### Resource attacks

|                           | Fill Disk | Fill Memory | Stress CPU | Stress IO | Stress Memory | Limit CPU |
|---------------------------|-----------|-------------|------------|-----------|---------------|-----------|
| Ubuntu 20.04              | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Ubuntu 22.04              | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Ubuntu 24.04              | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Fedora Latest             | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Debian Bookworm           | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Amazon Linux 2023         | ✅         | ✅           | ✅          | ✅         | ✅             | ✅         |
| Windows 11 (x64)          | ✅         | ✅           | ✅          | ✅         | ❌             | ❌         |
| Windows Server 2022 (x64) | ✅         | ✅           | ✅          | ✅         | ❌             | ❌         |

{% hint style="info" %}
Other .deb and .rpm-based distributions will most likely work, too, but aren't explicitly tested.
{% endhint %}

### State attacks

|                           | Shutdown Host | Stop Process | Time Travel |
|---------------------------|---------------|--------------|-------------|
| Ubuntu 20.04              | ✅             | ✅            | ✅           |
| Ubuntu 22.04              | ✅             | ✅            | ✅           |
| Ubuntu 24.04              | ✅             | ✅            | ✅           |
| Fedora Latest             | ✅             | ✅            | ✅           |
| Debian Bookworm           | ✅             | ✅            | ✅           |
| Amazon Linux 2023         | ✅             | ✅            | ✅           |
| Windows 11 (x64)          | ✅             | ✅            | ✅           |
| Windows Server 2022 (x64) | ✅             | ✅            | ✅           |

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
| EC2 Instance | ✅         | ✅      | ✅     | ✅    | ✅         |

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

|     | Return Static Response |
|-----|------------------------|
| ALB | ✅                      |

#### AWS ElastiCache

Steadybit supports attacks based on the AWS ElastiCache API:

|             | Node Group Failover |
|-------------|---------------------|
| ElastiCache | ✅                   |

#### AWS Fault Injection Service (FIS)

Steadybit integrates with AWS FIS experiment templates, which makes it easy to inject faults into additional managed services. See the [AWS extension](https://hub.steadybit.com/target/com.steadybit.extension_aws.fis-experiment-template) for more details.

|     | Start Experiment Template |
|-----|---------------------------|
| FIS | ✅                         |

#### AWS Lambda

Steadybit supports attacks based on the failure injection wrapper [failure-lambda](https://github.com/steadybit/failure-lambda):

|        | Block TCP Connections | Fill Diskspace | Inject Exception | Inject Latency | Inject Status Code |
|--------|-----------------------|----------------|------------------|----------------|--------------------|
| Lambda | ✅                     | ✅              | ✅                | ✅              | ✅                  |

#### AWS Managed Streaming for Kafka (MSK)

Steadybit's capabilities for [Kafka](./#kafka) also work for AWS MSK environments:

{% content-ref url="./#kafka" %}
[#kafka](./#kafka)
{% endcontent-ref %}

On top, Steadybit provides capabilities based on the AWS MSK API:

|     | Broker Reboot |
|-----|---------------|
| MSK | ✅             |

#### AWS Relational Database Service (RDS)

Steadybit provides capabilities based on the AWS RDS API for RDS clusters and instances.

**RDS Clusters**

|             | Cluster Failover |
|-------------|------------------|
| RDS Cluster | ✅                |

**RDS Instance**

|              | Reboot | Stop |
|--------------|--------|------|
| RDS Instance | ✅      | ✅    |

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
| Virtual Machine | ✅      | ✅      | ✅    | ✅          |

**Virtual Machine Scale Set Instances**

|                    | Reboot | Delete | Stop | Deallocate |
|--------------------|--------|--------|------|------------|
| Scale Set Instance | ✅      | ✅      | ✅    | ✅          |

#### Azure Functions

Steadybit supports application-level fault injections for Azure Functions:

|                | Inject Exception | Fill Disk | Inject Latency | Inject Status Code |
|----------------|------------------|-----------|----------------|--------------------|
| Azure Function | ✅                | ✅         | ✅              | ✅                  |

#### Azure Container Apps

Steadybit supports application-level fault injections for Azure Container Apps:

|                     | Inject Exception | Fill Disk | Inject Latency | Inject Status Code |
|---------------------|------------------|-----------|----------------|--------------------|
| Azure Container App | ✅                | ✅         | ✅              | ✅                  |

#### Azure Network Security Groups

Steadybit supports network attacks via Azure NSGs:

|                        | Block Hosts |
|------------------------|-------------|
| Network Security Group | ✅           |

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
| Virtual Machine | ✅     | ✅      | ✅    | ✅       |

#### Other GCP services

More GCP services will be added to the [GCP](https://hub.steadybit.com/extension/com.steadybit.extension_gcp) extension in the future.

## Cloud Foundry

Steadybit supports the following capabilities for Cloud Foundry applications:

|             | Check App State | Restart App | Stop App |
|-------------|-----------------|-------------|----------|
| Application | ✅               | ✅           | ✅        |

## Service mesh & API gateway

Steadybit provides the following fault injections for service meshes and API gateways.

|       | GRPC Abort | HTTP Abort | HTTP Delay |
|-------|------------|------------|------------|
| Istio | ✅          | ✅          | ✅          |
| Kong  | ❌          | ✅          | ❌          |

## Kafka

Steadybit offers comprehensive support for chaos experiments on Kafka infrastructure.

### Broker

|                                       | Check Broker State | Limit Connection Creation Rate | Limit IO Thread | Limit Network Threads | Reduce Message Batch Size |
|---------------------------------------|--------------------|--------------------------------|-----------------|-----------------------|---------------------------|
| Unmanaged Kafka                       | ✅                  | ✅                              | ✅               | ✅                     | ✅                         |
| AWS Managed Streaming for Kafka (MSK) | ✅                  | ✅                              | ✅               | ✅                     | ✅                         |
| Azure Event Hub (Kafka)               | ✅                  | ✅                              | ✅               | ✅                     | ✅                         |

### Consumer

|                                       | Check Consumer State | Check Topic Lag | Deny Access |
|---------------------------------------|----------------------|-----------------|-------------|
| Unmanaged Kafka                       | ✅                    | ✅               | ✅           |
| AWS Managed Streaming for Kafka (MSK) | ✅                    | ✅               | ✅           |
| Azure Event Hub (Kafka)               | ✅                    | ✅               | ✅           |

### Topics

|                                       | Check Partitions | Produce Records | Delete Records | Partition Leader Election |
|---------------------------------------|------------------|-----------------|----------------|---------------------------|
| Unmanaged Kafka                       | ✅                | ✅               | ✅              | ✅                         |
| AWS Managed Streaming for Kafka (MSK) | ✅                | ✅               | ✅              | ✅                         |
| Azure Event Hub (Kafka)               | ✅                | ✅               | ✅              | ✅                         |

## Redis

Steadybit offers attacks and checks for Redis databases and instances.

### Database

|          | Cache Expiration |
|----------|------------------|
| Database | ✅                |

### Instance

|          | Check Connections | Check Latency | Check Memory | Check Replication | Client Pause | Connection Exhaustion | Maxmemory Limit | Sentinel Stop |
|----------|-------------------|---------------|--------------|-------------------|--------------|-----------------------|-----------------|---------------|
| Instance | ✅                 | ✅             | ✅            | ✅                 | ✅            | ✅                     | ✅               | ✅             |

## RabbitMQ

Steadybit offers attacks and checks for RabbitMQ infrastructure.

### Node

|      | Check Node |
|------|------------|
| Node | ✅          |

### Queue

|       | Alter Max Length | Check Backlog | Publish Records |
|-------|------------------|---------------|-----------------|
| Queue | ✅                | ✅             | ✅               |

## CI/CD

Steadybit integrates with the following CI/CD systems for triggering jobs from experiments:

|         | Run Job |
|---------|---------|
| Jenkins | ✅       |

Triggering a Steadybit experiment from a CI/CD pipeline works with all products by using the [CLI](../../integrate-with-steadybit/cli.md) or the [API](../../integrate-with-steadybit/api/api.md).

## Java Virtual Machine (JVM) / Spring applications

Steadybit supports the following application-level faults for JVM- and Spring-based applications.
These don't require any dependencies and work at runtime via bytecode manipulation.

|                 | Spring Controller Delay | Spring Controller Exception | HTTP Client Delay | HTTP Client Status | Method Delay | Method Exception | JDBC Template Delay | JDBC Template Exception |
|-----------------|-------------------------|-----------------------------|-------------------|--------------------|--------------|------------------|---------------------|-------------------------|
| JVM application | ✅                       | ✅                           | ✅                 | ✅                  | ✅            | ✅                | ✅                   | ✅                       |

## Observability

Steadybit supports the following observability-related experiment actions:

|                                     | [Check for Alerts](#user-content-fn-3)[^3] | [Mute Alerts](#user-content-fn-3)[^3] | [Send Events](#user-content-fn-4)[^4] |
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

|                                                       | Run Test from Experiment | Run Experiment from Test    |
|-------------------------------------------------------|--------------------------|-----------------------------|
| Micro Focus LoadRunner Professional                   | ❌                        | ✅                           |
| Micro Focus LoadRunner Enterprise                     | ❌                        | ✅                           |
| Gatling                                               | ✅                        | [✅](#user-content-fn-5)[^5] |
| JMeter                                                | ✅                        | [✅](#user-content-fn-5)[^5] |
| K6                                                    | ✅                        | ✅                           |
| K6 Cloud                                              | ✅                        | ✅                           |
| Postman                                               | ✅                        | [✅](#user-content-fn-5)[^5] |
| Custom HTTP Check (fixed amount, periodic, bandwidth) | ✅                        | [✅](#user-content-fn-5)[^5] |

[^1]: extension-host and extension-container need to run in privileged mode, and the extensions require network mode host.

[^2]: Allow-listing Steadybit is required for container-level attacks in Autopilot-managed GKE clusters. Container attacks in the following namespaces are\
    disabled: `kube-system`, `gke-gmp-system`, `composer-system`, `gke-managed-*`

[^3]: Different observability integrations use different names for these actions. Please check the [Steadybit Reliability Hub](https://hub.steadybit.com) for more\
    details.

[^4]: Synthetic events will be sent to the observability solution to mark the beginning and end of every experiment action to facilitate root cause analysis.

[^5]: Experiments can be triggered from tests using Steadybit's HTTP API.

[^6]: Steadybit integrates with New Relic's Workload and Incident alerting.

[^7]: Tested with OpenShift 4.18, 4.20, and 4.22. Other versions may work as well, but aren't explicitly tested yet.
# OVH

The Bare Metal Platform complements the Multicloud Platform and is primarily used to address the high costs associated with running certain applications on cloud platforms. Currently, the Bare Metal Platform is built on [OVHCloud](https://ca.ovh.com/) Dedicated Servers, utilizing a self-managed Kubernetes cluster for implementation. This solution can be extended to machines provided by other Bare Metal Providers and has already been fully validated on [Scaleway](https://console.scaleway.com/) Elastic Metal.

## Four environments on the Bare Metal Platform

* **Tools Prod Cluster**: ArgoCD and some public tools.
* **APPs Prod Cluster**: Production environment.
* **APPs Staging Cluster**: Staging environment.
* **APPs Dev cluster**: Development environment.

## High Level Design

<figure><img src="../img/ovh/Network-Network-OVH-Clusters.drawio.png" alt=""><figcaption><p>The 4 environments</p></figcaption></figure>

## Deployment Architecture

<figure><img src="../img/ovh/Network-Deployment-OVH-V3.drawio (1).png" alt=""><figcaption><p>Deployment Architecture</p></figcaption></figure>

## Components Inside the Cluster

<figure><img src="../img/ovh/Network-Operation Archi.drawio.png" alt=""><figcaption><p>Components in the clusters as an Operational Architecture</p></figcaption></figure>

## Details Refer to Documentation

[Platform Kubernetes on Bare metal](https://www.notion.so/justadvancetechnology/Platform-Kubernetes-on-Bare-metal-e160c324f1ab4f0986aa62299666ed86)

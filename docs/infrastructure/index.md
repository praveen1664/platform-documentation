# Multicloud Platform

## Introduction

**Multicloud** refers to using cloud services from more than one cloud vendor simultaneously. In a multicloud environment, organization can combine services from two or more public clouds, private clouds, or a mix of both. The primary goal of a multicloud strategy is to provide flexibility, allowing each workload to operate in the best computing environment for its specific needs.

## High Level Design

![](./img/multicloud-platform-hld.drawio.png)


## Architecture:
- Hub and Spoke architecture will be used
- All traffic from a spoke needs to go through the hub (either egress or to another spoke)
- There is no overlapping CIDR addresses between any of the hubs nor spokes
- Multiple accounts/projects and regions will be integrated
- [Future] cross-cloud access will happen
- IPV4 will be used (no ipv6)

### Hub
- Hub is present on all active regions to avoid cross/region costs
S2S VPN will be present in the hub to facilitate access to spokes from other clouds
- P2S VPN will be present for direct access to services in the spokes
- Responsible for egress (communication to internet) for all spokes
- Responsible for spokes to communicate with each other
- Will decide which spoke can interact with which spoke
- Only deals with networking

### Spoke
- Apps will be deployed on ja’s k8s cluster which is inside of a ja spoke
- Any data will be deployed on team’s spoke (Ja won’t be responsible for those)
- NO egress from spoke directly.  ALL data coming out of the spoke needs to go through the hub (regardless if it’s going to another spoke, to public internet or to VPN)
- Ingres on Ja platform apps spokes (at the beginning)
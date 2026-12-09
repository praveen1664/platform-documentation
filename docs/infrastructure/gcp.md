# GCP

This document will explain how the traffic will be routed in the GCP platform.

Note that the Hub and spoke will be created in the same region.  It means that if there are 3 regions in use, there will be 3 hubs.


## Inbound

In this section, I will explain how the traffic will be coming from the public internet to the hub/spoke

### Ingress
For application access, the connection will need to go through a Cloud Load Balancing and a Google Cloud Armor, then reach the Ja platform spoke

![](./img/gcp/ingress.drawio.png)

1. The traffic from the public internet will reach the Cloud Load Balancer
2. The Cloud Load Balancer will use the Cloud Armor to filter the traffic
3. The traffic is redirected to the GKE cluster in the Ja platform spoke


### S2S VPN

The Site-to-Site VPN (S2S) will be used to connect other cloud providers directly to GCP resources via the hub

![](./img/gcp/ingress_s2s.drawio.png)

1. The traffic will come from another cloud provider into the Cloud VPN (S2S)
2. The traffic is redirected from the hub to the spokes via the VPC peering


### P2S VPN

The Point-to-Site VPN (P2S) will be used to connect to Google Cloud directly, for example in case a QA engineer want to access the staging database.

![](./img/gcp/ingress_p2s.drawio.png)

1. The traffic will come from the public internet into the Cloud VPN (P2S)
2. The traffic is redirected from the hub to the spokes via the VPC peering


## Spoke-to-spoke traffic

The traffic between spokes will be handled by the NAT Gateway in the hub and routed to the correct spoke via the VPC peering

![](./img/gcp/between_spokes.drawio.png)

1. Traffic from one spoke (example from GKE) will be sent to the hub via VPC peering
2. The NAT Gateway in the hub will route the traffic to the correct spoke (example Cloud SQL on Spoke A) via the VPC peering

## Outbound

### Egress

For outbound access to the public internet, the connection will need to go through the hub.

![](./img/gcp/egress.drawio.png)

1. The traffic will come from any of the spokes (For example from the GKE cluster in the Ja platform) into the NAT Gateway in the hub
2. The NAT gateway will use the Cloud NAT to route the traffic to the public internet
3. Cloud firewall rules are used to filter the traffic to the public internet
4. The traffic is redirected from the Cloud NAT to reach the public internet

## Technology used

[VPC Network Peering](https://cloud.google.com/vpc/docs/vpc-peering) is used to
create the hub/spoke star topology.

It allows private RFC 1918 connectivity across two VPC networks regardless of whether
they belong to the same project or the same organization. VPC Network Peering enables 
you to connect VPC networks so that workloads in different VPC networks can communicate
internally using private RFC 1918 IP addresses.

The price for VPC Network Peering is based on the amount of traffic exchanged between
the peered networks. There's no charge for setting up or maintaining the peering connection.

Note: Both IPv4 and IPv6 are supported.


## External links

- [VPC Peering](https://cloud.google.com/vpc/docs/vpc-peering?hl=en)
- [Hub](https://cloud.google.com/architecture/deploy-hub-spoke-vpc-network-topology#peering)
- [Spoke](https://cloud.google.com/architecture/deploy-hub-spoke-vpc-network-topology#peering)
- [Cloud Load Balancing](https://cloud.google.com/load-balancing?hl=en)
- [Google Cloud Armory](https://cloud.google.com/security/products/armor?hl=enn)
- [Cloud NAT](https://cloud.google.com/nat/docs/public-nat)
- [Cloud VPN](https://cloud.google.com/network-connectivity/docs/vpn/concepts/overview)
- [NAT Gateway](https://cloud.google.com/load-balancing/docs/internal/deploying-ilb-next-hop-vm)
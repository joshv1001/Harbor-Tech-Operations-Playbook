# Week 9: VPC Networking and Troubleshooting

## HarborTech Ticket Summary

**Ticket:** TKT-2026-0009  
**Subject:** Application Running but Unreachable  
**Status:** Investigation in Progress

The client is experiencing a connectivity problem with an EC2-hosted application. The instance is running, and the web service is listening on TCP port 80. However, an external internet user cannot reach the application.

The required connection is an HTTP request from an external user to the EC2 server at `198.51.100.24` over TCP port 80. The investigation focuses on whether the VPC provides a complete network path between the internet and the EC2 instance.

## Client Impact

Incorrect routing, subnet configuration, or traffic filtering can prevent customers from accessing an application even when the EC2 instance is running properly.

This can interrupt business operations, delay customer requests, and make an application appear unavailable. Incorrect network configuration can also create security risks if resources that should remain private become accessible from the internet.

For this reason, network troubleshooting should identify the exact problem before making configuration changes.

## AWS Services Involved

The following AWS services and networking concepts are involved in this investigation:

- **Amazon VPC:** Provides an isolated virtual network for AWS resources.
- **Subnets:** Divide a VPC into smaller network segments.
- **Route Tables:** Determine where network traffic is directed.
- **Internet Gateway:** Provides a connection between a VPC and the internet when the correct routing and addressing are configured.
- **NAT Gateway:** Allows resources in private subnets to initiate outbound internet connections without allowing unsolicited inbound internet connections.
- **Security Groups:** Stateful virtual firewalls that control inbound and outbound traffic.
- **Network ACLs:** Stateless subnet-level traffic controls that evaluate inbound and outbound traffic separately.
- **CIDR Blocks:** Define the IP address ranges used by VPCs and subnets.
- **Public Subnets:** Subnets with a route to an internet gateway.
- **Private Subnets:** Subnets without a direct route to an internet gateway.
- **VPC Flow Logs:** Capture information about IP traffic to help investigate network connectivity issues.

## Virtualization Connection

AWS VPC networking demonstrates how virtualization can provide software-defined network boundaries and controls without relying only on physical networking equipment.

AWS uses virtual components such as VPCs, subnets, route tables, gateways, security groups, and network ACLs to control communication between cloud resources.

This incident demonstrates that an EC2 instance can be running while the application remains unreachable because the virtual network does not provide a complete path for the traffic.

## Evidence Reviewed

The supplied evidence packet identifies the following network configuration:

| Network Component | Evidence Reviewed |
|---|---|
| VPC | `vpc-0a91` |
| VPC CIDR | `10.42.0.0/16` |
| Subnet | `subnet-0a91` |
| Route Table | `rtb-0a91` |
| Internet Gateway | `igw-0a91` |
| Internet Gateway Attachment | Attached to `vpc-0a91` |
| Security Group | `sg-0a91` |
| EC2 Address Shown | `198.51.100.24` |
| Application Protocol | HTTP |
| Required Port | TCP 80 |
| Route Table Entry | `10.42.0.0/16 → local` (active) |
| Security Group Inbound Rule | TCP 80 from `0.0.0.0/0` allowed |
| Network ACL Inbound Rule | TCP 80 allowed |
| Network ACL Outbound Rule | TCP `1024-65535` allowed |

The evidence shows that the route table currently has a local VPC route but does not show a default route to the internet gateway.

The internet gateway is attached to the VPC. However, the complete route table and its association with the subnet still need to be verified.

The evidence packet does not include the subnet CIDR, complete security group rules, complete network ACL rules, NAT Gateway configuration, VPC Flow Logs, or a fresh external connectivity test.

The address `198.51.100.24` is reserved for documentation and examples. It should not be treated as proof of a real, publicly reachable AWS address.

## Operational Analysis

The required traffic flow starts with an external internet user attempting to access the EC2 application using HTTP over TCP port 80.

For the connection to work, the instance needs appropriate public addressing, the subnet's associated route table must provide a valid route to the internet gateway, and the security controls must allow the required traffic.

The route table evidence shows only the local route:

`10.42.0.0/16 → local`

This route supports communication within the VPC but does not provide a default route for internet-bound traffic.

Although `igw-0a91` is attached to `vpc-0a91`, an internet gateway attachment alone does not establish internet connectivity for the subnet.

The first unsupported assumption is that the EC2 instance is in a public subnet simply because it has a public IP address listed and the VPC has an attached internet gateway.

To confirm that the subnet is public, I would need to verify that the route table associated with `subnet-0a91` contains an active default route:

`0.0.0.0/0 → igw-0a91`

The supplied evidence does not show this route.

The displayed security group rule allows inbound TCP port 80 from `0.0.0.0/0`, which supports the required HTTP request.

The displayed network ACL rules allow inbound TCP 80 and outbound TCP ports `1024-65535`. These rules appear to support the incoming request and typical return traffic.

Based on the displayed rules, neither security control appears to be the first problem. However, the complete rule sets were not provided, so I cannot completely rule out additional restrictions. Security groups are stateful, while network ACLs are stateless and must allow the required traffic in both directions.

The most likely blocking layer is the subnet route-table configuration because the supplied evidence does not show a default route to the internet gateway.

## Recommendation

The next step is to review the complete route table `rtb-0a91` and verify whether it is actually associated with `subnet-0a91`.

I would also verify the subnet CIDR and confirm that the EC2 instance has a valid public IPv4 address in the live AWS environment.

If the live configuration matches the supplied evidence, the route table is associated with the intended subnet, and the application is intended to be publicly accessible, I recommend requesting approval to add the following default route:

`0.0.0.0/0 → igw-0a91`

This would direct internet-bound traffic from the subnet to the VPC internet gateway.

I would not change the security group, network ACL, or other routes because the supplied evidence does not currently justify those changes.

If the application is intended to remain private but requires outbound internet access for software updates, a NAT Gateway design may be more appropriate. The private subnet would route outbound traffic through a NAT Gateway in a public subnet, while the public subnet would have a route to the internet gateway.

## Escalation Notes

Because changing a production route table can affect network connectivity for resources using that table, I would document the missing default route and present the evidence to the network or cloud administrator before making any changes.

Approval should be obtained before adding the default route, and the administrator should confirm that the application is intended to be publicly accessible.

If the route is added and the application remains unreachable, I would escalate the issue with the complete route table, subnet association, public IP information, security group rules, network ACL rules, VPC Flow Logs if available, and results from a fresh external HTTP request.

No production configuration changes or successful connectivity tests are claimed in this investigation. The analysis is based on the simulated evidence packet.

## Lessons Learned

This investigation taught me that an EC2 instance being in a running state does not automatically mean that its application is available to external users.

I learned that troubleshooting should follow the network traffic path and examine IP addressing, subnet configuration, route tables, internet gateways, security groups, and network ACLs.

An internet gateway must be attached to the VPC, but the subnet's associated route table must also contain the correct route for internet communication.

I also learned that security groups and network ACLs have different behaviors. Security groups are stateful, while network ACLs are stateless. Both need to be considered when troubleshooting network connectivity.

The biggest lesson is to verify the actual network path before making changes. A focused investigation can identify the likely problem while avoiding unnecessary changes to unrelated network settings.

## Professional Vocabulary

- **VPC:** A logically isolated virtual network in AWS where cloud resources can communicate with each other.
- **Subnet:** A smaller IP network range within a VPC used to organize resources and control network communication.
- **Route Table:** A collection of routing rules that determines where network traffic is directed.
- **Internet Gateway:** An AWS component that allows communication between a VPC and the internet when routing and public addressing are configured correctly.
- **NAT Gateway:** A managed AWS service that allows resources in private subnets to initiate outbound internet connections without accepting unsolicited inbound internet connections.
- **Security Group:** A stateful virtual firewall that controls allowed inbound and outbound traffic for associated resources.
- **Network ACL:** A stateless traffic filter that controls inbound and outbound traffic at the subnet level.
- **CIDR:** Classless Inter-Domain Routing notation used to identify an IP address range, such as `10.42.0.0/16`.
- **Public Subnet:** A subnet whose associated route table contains a route to an internet gateway. Resources also need appropriate public IP addressing and permitted traffic to communicate directly with the internet.
- **Private Subnet:** A subnet that does not have a direct route to an internet gateway. It can use a NAT Gateway for initiated outbound internet access.


# Week 13 – CloudFormation Infrastructure as Code

**Student:** Joshua Vazquez  
**Course:** IT 4560  
**School:** Governors State University  
**Ticket:** TKT-2026-0013  
**Organization:** HarborTech Solutions  
**Client Scenario:** Bright Path Services

---

## 1. Assignment Overview

This assignment focuses on using AWS CloudFormation to deploy cloud infrastructure in a repeatable and organized way. The purpose was to investigate a failed CloudFormation deployment for Bright Path Services, identify the cause of the failure, and demonstrate how Infrastructure as Code can help prevent deployment mistakes.

I also completed AWS Academy Module 11, Lab 8, which involved creating a VPC environment with a public subnet, Internet Gateway, route table, and security group. I used the lab to understand how CloudFormation creates resources and how incorrect configuration values can cause a deployment to fail.

## 2. Phase 1 – Investigating the Bright Path Services Deployment

The Bright Path Services CloudFormation stack was named `bps-web-dev`. The deployment was attempted in the AWS US West (Oregon) Region (`us-west-2`).

The stack did not deploy successfully because the Amazon Machine Image (AMI) ID provided in the template was not valid in the selected Region.

### Deployment evidence

The CloudFormation events showed the following:

- The WebSecurityGroup resource reached CREATE_COMPLETE.
- The WebServer resource reached CREATE_FAILED.
- The error reported was `InvalidAMIID.NotFound`.
- CloudFormation started rolling back the stack.
- The WebSecurityGroup was removed during rollback.
- The stack eventually reached ROLLBACK_COMPLETE.

### Root cause

The main problem was the AMI ID provided for the EC2 instance. The template referenced an AMI that did not exist as a valid image in the selected AWS Region.

Changing the Region alone would not solve the problem because the AMI value supplied in the provided failure-evidence template was fictional. A valid, approved AMI ID must be selected for the target Region.

The security group also allowed HTTP traffic from `0.0.0.0/0`. This was a separate security concern because it allows connections from any IPv4 address. However, it was not the cause of the deployment failure.

### Recommended correction

Before deploying the stack again, the administrator should:

1. Select a valid and approved AMI for the target Region.
2. Confirm that the AMI is available in that Region.
3. Review the security group rules.
4. Validate the CloudFormation template.
5. Test the deployment in a development environment before using it for production.

The provided `bps-web-dev.yaml` file was used as failure evidence only. It was not used as the corrected Lab 8 template.

## 3. Phase 2 – Infrastructure as Code and Governance

Infrastructure as Code allows administrators to define cloud resources in a template instead of creating each resource manually.

CloudFormation helps organizations maintain consistency because the same template can be reused across different environments and accounts.

The following governance decisions can be represented in a CloudFormation template:

| Governance requirement | CloudFormation implementation |
|---|---|
| Use approved AMIs | Define an AMI parameter and reference it in the EC2 ImageId property |
| Restrict network access | Configure security group ingress rules with approved source ranges |
| Apply consistent ownership | Use tags such as Owner and Environment |
| Improve deployment visibility | Use CloudFormation Outputs to display important resource information |

Using a template also makes it easier to review configuration changes and identify differences between deployments.

## 4. Phase 3 – AWS Academy Module 11, Lab 8

I completed Lab 8, Automation with CloudFormation, using AWS Academy.

The purpose of the lab was to create a VPC environment using a CloudFormation template.

### Successful deployment information

| Setting | Value |
|---|---|
| Stack name | Joshua-Lab8-CloudFormation |
| AWS Region | us-east-1 |
| VPC CIDR | 10.0.0.0/20 |
| Public subnet CIDR | 10.0.0.0/24 |
| Final stack status | CREATE_COMPLETE |

### Resources created

| Logical resource | Physical resource ID |
|---|---|
| LabVPC | vpc-04d3afdf5652c9bbb |
| IGW | igw-0d2324bb5bb3639d0 |
| PublicRouteTable | rtb-0b999aaa72d12b129 |
| PublicRoute | rtb-0b999aaa72d12b129 / 0.0.0.0/0 |
| PublicSubnet | subnet-077d4180df8e5b6d1 |
| PublicRouteTableAssociation | rtbassoc-06511b92150fb40eb |
| AppSecurityGroup | sg-04a9bcae0c6c96b48 |

The resources reached CREATE_COMPLETE, and the overall stack also reached CREATE_COMPLETE.

This confirmed that the template successfully created the VPC networking environment.

## 5. Phase 4 – Testing and Correcting a Deployment Error

I performed a separate test to understand how an incorrect subnet CIDR affects a CloudFormation deployment.

### Failed test

The test stack was named `Joshua-Lab8-Failure-Test`.

The VPC CIDR was configured as:

`10.0.0.0/20`

The public subnet CIDR was intentionally changed to:

`10.1.0.0/24`

CloudFormation reported the following error:

`The CIDR '10.1.0.0/24' is invalid.`

The PublicSubnet resource reached CREATE_FAILED, and CloudFormation began rolling back the stack.

### Root cause

The subnet CIDR was outside the address range of the VPC. A subnet must use an address range contained within the VPC's CIDR block.

### Corrected test

I corrected the public subnet CIDR to:

`10.0.0.0/24`

I then created another test stack named `Joshua-Lab8-Fixed-Test`.

The corrected deployment successfully created the resources, and the stack reached:

`CREATE_COMPLETE`

This showed that correcting the subnet address range resolved the configuration problem.

I subsequently deleted the fixed test stack. The final deletion status was not independently captured in my evidence.

## 6. CloudFormation Template and Configuration Standards

The Lab 8 template included the following major resources:

- **VPC:** Provides the private network environment.
- **Internet Gateway:** Allows communication between the VPC and the internet when routing and security rules permit it.
- **Route Table:** Defines network traffic routes.
- **Public Subnet:** Provides a subnet configured to assign public IPv4 addresses to launched instances.
- **Route Table Association:** Connects the public subnet to its route table.
- **Security Group:** Controls inbound traffic to associated resources.

The template uses parameters for the VPC and subnet CIDR ranges. This makes it possible to reuse the template with different network address ranges without manually changing every resource.

The Lab 8 security group allows inbound TCP traffic on port 80 from `0.0.0.0/0`. This was retained to match the lab template. In a production environment, access should be reviewed and restricted according to the organization's requirements.

## 7. Managing CloudFormation Across 20 Client Accounts

Using CloudFormation across 20 client accounts can make infrastructure management more consistent. Instead of manually creating each network, administrators can use approved templates to deploy similar configurations.

Some advantages include:

- Consistent resource configurations.
- Reduced manual configuration errors.
- Faster deployment of infrastructure.
- Easier tracking of stack events.
- Better documentation of infrastructure changes.
- Repeatable deployments across multiple accounts.

However, using the same template does not automatically guarantee that every deployment will work. Each account may have different permissions, service quotas, existing network configurations, regional settings, and security requirements.

### Risks and operational controls

One major risk is deploying an incorrect or outdated template across multiple client accounts. This could repeat the same configuration problem in several environments.

To reduce this risk, HarborTech Solutions should:

1. Keep approved templates in version control.
2. Review changes before deployment.
3. Test templates in a nonproduction environment.
4. Use CloudFormation change sets when appropriate.
5. Deploy to a small group of accounts before expanding.
6. Monitor stack events and deployment results.
7. Document template versions and parameter values.
8. Maintain an approved rollback and recovery plan.

These controls help reduce the chance of repeating configuration errors across multiple customers.

## 8. Connection to Virtualization

CloudFormation and virtualization both help IT administrators manage infrastructure more efficiently.

Virtualization allows multiple virtual machines to run on physical hardware. CloudFormation provides a way to define and deploy cloud resources using templates.

Both technologies help improve consistency, resource management, and repeatability. They also reduce the amount of manual work required from administrators.

## 9. Conclusion

This assignment helped me understand why Infrastructure as Code is important when managing AWS environments.

The Bright Path Services deployment showed how an invalid AMI ID can prevent an EC2 instance from launching and cause CloudFormation to roll back a stack. The Lab 8 exercise gave me hands-on experience creating a VPC and related networking resources.

The failed subnet test also showed why network address ranges must be configured correctly. After correcting the CIDR value, the replacement test stack deployed successfully.

Overall, CloudFormation makes it easier to deploy infrastructure consistently, but templates still need to be reviewed, tested, and monitored. When managing multiple client accounts, proper governance and change control are important to prevent the same mistake from affecting several environments.

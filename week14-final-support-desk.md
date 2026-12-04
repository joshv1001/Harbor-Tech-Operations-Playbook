# Week 14 Final Support Desk Report

## Ticket Information

- **Ticket:** TKT-2026-1410
- **Client:** Oakline Insurance
- **Project:** HarborTech Solutions
- **AWS Region:** us-east-1
- **CloudFormation Stack:** vazquez-j
- **Student Tag:** vazquez-j

## 1. Deployment Summary

I deployed the Oakline Insurance environment using AWS CloudFormation in my AWS Academy Learner Lab. The CloudFormation stack completed successfully with the status `CREATE_COMPLETE`.

The deployment created the VPC, public and private subnets, internet gateway, public route table, security group, S3 bucket, and EC2 web server.

## 2. Resource Inventory

The following resources were identified in my AWS environment:

| Resource | AWS Resource ID |
|---|---|
| VPC | vpc-07b106c638956d073 |
| Public Subnet | subnet-07acf293f2e329650 |
| Private Subnet | subnet-0f793691e2f64ac44 |
| Internet Gateway | igw-0c40f2f5212fb76d6 |
| Public Route Table | rtb-0cee7234838030449 |
| Security Group | sg-09070f26e8103f49a |
| EC2 Instance | i-0b9d89d8d1e46a431 |
| S3 Bucket | ht-vazquez-j-assets-118218279057 |

## 3. Application Verification

I verified that the EC2 web server was running and that the website responded successfully.

- **Instance State:** running
- **Private IP:** 10.60.10.50
- **Public IP:** 54.211.204.95
- **Web Server:** Apache
- **HTTP Response:** 200 OK

I used `curl -I` to verify that the web server returned an HTTP 200 response.

## 4. Security Review

I inspected the EC2 security group and confirmed that inbound TCP port 80 was allowed from `0.0.0.0/0` for web traffic.

I also reviewed the S3 bucket configuration. The bucket had all four S3 Block Public Access settings enabled. The bucket used AES256 server-side encryption, and the catalog object was also encrypted with AES256.

During the EBS volume review, I found that the EC2 root volume was not encrypted.

- **Volume ID:** vol-0d52e91d500d41ffe
- **Volume Type:** gp3
- **Size:** 8 GiB
- **Encryption Before Correction:** false

This finding was documented as potential security evidence. The required security baseline must be confirmed before treating it as the assigned defect.

## 5. Defect Correction

**Status: Pending confirmation and correction.**

The root EBS volume was identified as unencrypted. Before making a change, I need to confirm that the Oakline/HarborTech security standard requires EBS encryption.

Any correction will be documented using the actual CloudFormation configuration and AWS verification results. I will not report a successful correction until the updated resource configuration has been verified.

## 6. Verification Evidence

The following evidence files are being prepared for the Week 14 technical assignment:

1. `01-stack-outputs.json`
2. `02-resource-inventory.txt`
3. `03-defect-evidence.txt`
4. `04-verification.txt`

The before-correction evidence confirms that the root EBS volume was unencrypted. The after-correction evidence will be added only after the correction is completed and verified.

## 7. Cleanup and Authority

**Status: Pending final cleanup verification.**

The S3 bucket contains a catalog object, so it must be emptied before deleting the CloudFormation stack.

In a real client production environment, I would not be authorized to independently modify or replace production resources. That work would require approval through the organization's change-management process and authorization from the production system owner or designated cloud operations team.

## 8. Final Outcome

The Oakline Insurance environment was successfully deployed, and I verified that the EC2 web server was running and responding to HTTP requests.

I also reviewed the network configuration, security group, S3 bucket settings, and EBS volume encryption status. The remaining work is to confirm and correct the assigned security deviation, capture after-correction evidence, complete cleanup, and submit the final evidence bundle.

---

**Prepared by:** Joshua Vazquez  
**Course:** IT 4560 – Introduction to Virtualization  
**School:** Governors State University  
**Assignment:** Week 14 – Build It. Break Nothing.

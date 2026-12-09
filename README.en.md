# AWS Three-Tier Architecture

> Hands-on AWS project built as part of the **#learnByDoingOnAWS** learning journey.

[Version française](README.md)

## Overview

This project designs and deploys a segmented AWS network with EC2 instances across public and private subnets and an Amazon RDS for MariaDB database accessed from the application layer.

The goal is to practice core AWS networking concepts: network isolation, routing, access control, bastion-based administration, and secure connectivity to a managed database.

## Architecture

![AWS Three-Tier Architecture](architecture/aws-three-tier-architecture.png)

**AWS Region:** `eu-north-1` (Europe/Stockholm)  
**VPC:** `192.168.0.0/16`

This is a logical diagram. Verify exact associations and security rules against the AWS console and the project screenshots.

### IP addressing

| Component | CIDR | Purpose |
|---|---:|---|
| VPC | `192.168.0.0/16` | Isolated private network |
| Public subnet | `192.168.1.0/24` | Bastion and Web Server |
| Private application subnet | `192.168.2.0/24` | Application Server |
| Private DB subnet A | `192.168.3.0/24` | RDS subnet group |
| Private DB subnet B | `192.168.4.0/24` | RDS subnet group |

### AWS services

- Amazon VPC
- Public and private subnets
- Internet Gateway
- NAT Gateway
- Route tables
- Security Groups
- Amazon EC2 (Bastion Host, Web Server, App Server)
- Amazon RDS for MariaDB
- DB subnet group

## Network flows and access

- The Internet Gateway provides Internet connectivity to the public subnet through the public route table.
- The Bastion Host is used as an SSH administration entry point to the private application server.
- The NAT Gateway allows resources in private subnets to initiate outbound Internet connections without assigning them public IPv4 addresses.
- The application server connects to the RDS instance through the database port allowed by the Security Groups.
- RDS connectivity was tested from the application server using TLS.

> NAT Gateways are billed hourly and per data processed. Having a Free Tier account or credits does not make this resource automatically free. Review and remove billable resources after the lab if they are no longer needed.

## Implementation steps

1. Create the VPC.
2. Create public and private subnets.
3. Attach the Internet Gateway.
4. Create the NAT Gateway.
5. Configure route tables.
6. Configure Security Groups.
7. Launch EC2 instances.
8. Create the DB subnet group.
9. Deploy the Amazon RDS for MariaDB instance.
10. Connect to the Bastion Host and access the private application server.
11. Run connectivity tests, including a ping to the Web Server.
12. Install the MariaDB client on the application server.
13. Connect to RDS using TLS and inspect databases with `SHOW DATABASES;`.

## Screenshots

Place the original lab screenshots in the matching folders:

| # | Evidence | Folder |
|---:|---|---|
| 1 | Created VPC | `screenshots/01-vpc/` |
| 2 | Created subnets | `screenshots/02-subnets/` |
| 3 | Internet Gateway | `screenshots/03-internet-gateway/` |
| 4 | NAT Gateway | `screenshots/04-nat-gateway/` |
| 5 | Route tables overview | `screenshots/05-route-tables/` |
| 6 | Public Route Table | `screenshots/05-route-tables/` |
| 7 | Private Route Table | `screenshots/05-route-tables/` |
| 8 | Security Groups | `screenshots/06-security-groups/` |
| 9 | EC2 instances | `screenshots/07-ec2-instances/` |
| 10 | DB subnet group | `screenshots/08-rds-subnet-group/` |
| 11 | RDS instance | `screenshots/09-rds-instance/` |
| 12 | Bastion connection and ping test | `screenshots/10-connectivity-tests/` |
| 13 | Database connection | `screenshots/10-connectivity-tests/` |

Before publishing, redact AWS account identifiers, personal public IP addresses, sensitive usernames, and any information you prefer to keep private. Never commit private keys, passwords, tokens, or `.pem` / `.ppk` files.

## Skills practiced

- VPC design and subnet segmentation.
- Public and private routing.
- Internet Gateway and NAT Gateway configuration.
- Security Group rule configuration.
- Linux server administration over SSH through a Bastion Host.
- Managed database deployment with Amazon RDS.
- TLS connection to MariaDB.
- Troubleshooting network access, Linux package repositories, and database authentication.

## Potential improvements

- Automate infrastructure deployment with AWS CloudFormation or Terraform.
- Add high availability for the application tier.
- Introduce an Application Load Balancer if required by the application.
- Add monitoring and logs with Amazon CloudWatch.
- Implement appropriate secrets management.
- Document costs and automate resource cleanup.

## Cost management and cleanup

After testing, review active resources in `eu-north-1`. A NAT Gateway, allocated public IP address, running EC2 instances, and an RDS instance may incur charges. Stop or delete resources as appropriate while retaining project evidence.

## Author

Personal AWS / Cloud learning project — **#learnByDoingOnAWS**.

---

*This documentation reflects the lab configuration and tests performed. Update it if the final deployed infrastructure differs from the values described above.*

# AWS Three-Tier Architecture

> Hands-on AWS infrastructure project completed as part of the **#learnByDoingOnAWS** learning journey.

[Version française](README.md)

## Overview

This project demonstrates the design and deployment of a segmented AWS network using public and private subnets, Amazon EC2 instances, and Amazon RDS for MariaDB.

The objective was to practice essential AWS networking and cloud architecture concepts, including network isolation, routing, access control, bastion-based administration, and secure connectivity to a managed relational database.

## Architecture

![AWS Three-Tier Architecture](architecture/aws-three-tier-architecture.png)

**AWS Region:** `eu-north-1` (Europe/Stockholm)  
**VPC:** `192.168.0.0/16`

This diagram represents the logical architecture implemented during the lab. Refer to the AWS console configuration and screenshots for the actual resource associations and security rules.

### IP addressing plan

| Component | CIDR | Purpose |
|---|---|---|
| VPC | `192.168.0.0/16` | Isolated virtual network |
| Public subnet | `192.168.1.0/24` | Bastion Host and Web Server |
| Private application subnet | `192.168.2.0/24` | Application Server |
| Private DB subnet A | `192.168.3.0/24` | RDS subnet group |
| Private DB subnet B | `192.168.4.0/24` | RDS subnet group |

### AWS services used

- Amazon VPC
- Public and private subnets
- Internet Gateway (IGW)
- NAT Gateway
- Route Tables
- Security Groups
- Amazon EC2:
  - Bastion Host
  - Web Server
  - Application Server
- Amazon RDS for MariaDB
- RDS DB Subnet Group

## Network architecture and traffic flows

- **Internet Gateway:** Provides Internet connectivity to resources in the public subnet through the public route table.
- **Bastion Host:** Serves as the SSH administration entry point to access the private Application Server.
- **NAT Gateway:** Allows instances in private subnets to initiate outbound Internet connections without requiring public IPv4 addresses.
- **Application-to-database communication:** The Application Server connects to the RDS MariaDB instance through the database port permitted by the Security Groups.
- **Secure database connection:** The RDS connection was tested from the Application Server using TLS certificate verification.

## Implementation steps

1. Create the VPC.
2. Create public and private subnets.
3. Attach the Internet Gateway.
4. Deploy the NAT Gateway.
5. Configure public and private route tables.
6. Configure Security Groups.
7. Launch the EC2 instances.
8. Create the RDS DB Subnet Group.
9. Deploy the Amazon RDS for MariaDB instance.
10. Connect to the Bastion Host and access the private Application Server.
11. Perform network connectivity tests, including a ping test to the Web Server.
12. Install the MariaDB client on the Application Server.
13. Establish a secure TLS connection to RDS.
14. Inspect the database environment using `SHOW DATABASES;`.

## Implementation evidence

The following screenshots document the main stages of the project.

## Implementation evidence

The following screenshots document the main stages of the AWS infrastructure deployment and validation.

### 1. VPC creation

![VPC creation](screenshots/01-vpc/01-vpc-created.png)

### 2. Subnet creation

![Subnet creation](screenshots/02-subnets/02-subnets-created.png)

### 3. Internet Gateway

![Internet Gateway](screenshots/03-internet-gateway/03-internet-gateway.png)

### 4. NAT Gateway

![NAT Gateway](screenshots/04-nat-gateway/04-nat-gateway.png)

### 5. Route tables

![Route tables overview](screenshots/05-route-tables/05-route-table.png)

**Public route table**

![Public route table](screenshots/05-route-tables/06-public-route-table.png)

**Private route table**

![Private route table](screenshots/05-route-tables/07-private-route-table.png)

### 6. Security Groups

![Security Groups](screenshots/06-security-groups/08-security-group.png)

### 7. EC2 instances

![EC2 instances](screenshots/07-ec2-instances/09-instance-overview.png)

### 8. RDS DB Subnet Group

![RDS DB Subnet Group](screenshots/08-rds-subnet-group/10-dbsunetgroup.png)

### 9. Amazon RDS instance

![RDS instance](screenshots/09-rds-instance/11-dbinstance.png)

### 10. Connectivity and database tests

**Bastion Host access and connectivity test**

![Bastion connection and ping test](screenshots/10-connectivity-tests/12-pingwebserver.png)

**Secure MariaDB connection**

![Database connection](screenshots/10-connectivity-tests/13-database-connection.png)
> Note: The image filenames above are suggested names. Make sure they match the actual filenames in your repository, or update the Markdown paths accordingly.

## Skills practiced

- AWS VPC design and network segmentation.
- Public and private subnet configuration.
- Internet Gateway and NAT Gateway deployment.
- Route table configuration and traffic routing.
- Security Group configuration and access control.
- Linux server administration over SSH.
- Bastion Host architecture and private instance access.
- Amazon RDS deployment and configuration.
- MariaDB client installation and database connectivity.
- TLS-secured database connections.
- Network and database troubleshooting.
- AWS resource and cost management.

## Potential improvements

The project could be extended with the following improvements:

- Infrastructure as Code using AWS CloudFormation or Terraform.
- High availability across multiple Availability Zones.
- Application Load Balancer for application traffic distribution.
- Monitoring and logging with Amazon CloudWatch.
- Centralized secrets management using AWS Secrets Manager.
- Automated deployment and configuration management.
- CI/CD pipeline integration.
- Cost monitoring and automated resource cleanup.

## Cost management and cleanup

This project uses AWS resources that may generate charges.

In particular:

- NAT Gateway incurs hourly and data processing charges.
- EC2 instances may generate compute and storage costs.
- Amazon RDS may generate database instance and storage costs.
- Public IPv4 addresses may incur additional charges.

Always review the AWS Billing and Cost Management dashboard.

After completing the lab, delete or stop resources that are no longer needed, while preserving screenshots and project documentation.

## Security considerations

- Never commit SSH private keys (`.pem` or `.ppk`) to GitHub.
- Never publish AWS credentials, database passwords, access tokens, or private connection details.
- Restrict SSH access to trusted IP addresses.
- Keep the database in private subnets.
- Allow database access only from authorized application resources.
- Use TLS when connecting to the database.

## Author

Personal AWS Cloud Architecture learning project.

**Learning journey:** `#learnByDoingOnAWS`

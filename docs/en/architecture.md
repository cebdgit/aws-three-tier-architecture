# AWS Architecture

See `../../architecture/aws-three-tier-architecture.png` and the Mermaid source `../../architecture/aws-three-tier-architecture.mmd`.

The VPC uses CIDR `192.168.0.0/16`. The public subnet (`192.168.1.0/24`) hosts the Bastion Host and Web Server. The private application subnet (`192.168.2.0/24`) hosts the App Server. Two private subnets (`192.168.3.0/24` and `192.168.4.0/24`) are used by the RDS DB subnet group. Confirm final route-table associations using the AWS evidence screenshots.

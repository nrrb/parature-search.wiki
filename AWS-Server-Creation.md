# Creating the AWS Servers for this application

If you are deploying this application to AWS instead of a local instance, this is a prerequisite step to both the [[Extract Transform Load Parature Data]] step and the [[Deployment]] step.

These are the rough values you need for setting up AWS RDS (database) and EC2 (application server) instances to host this application and its data. These instructions lead to creating servers in the [AWS Free Tier](https://aws.amazon.com/free/) just to get started. That can be scaled up to meet demand later.

## EC2 Application Server

1. Click `Launch Instance`.
2. Select `Ubuntu Server 16.04 LTS (HVM), SSD Volume Type - ami-0def3275`.
3. Choose `t2.micro`. Then click `Next: Configure Instance Details`.
4. Configure Instance Details:
    1. Number of instances: `1`
    2. Network: `vpc-e0d21099`
    3. Subnet: default
    4. Auto-assign Public IP: `Use subnet setting (Enable)`
    5. IAM role: `None`
    6. Shutdown behavior: `Stop`
    7. Tenancy: `Shared - Run a shared hardware instance`
5. Click `Next: Add Storage`.
6. Click `Next: Add Tags`.
7. Click `Next: Configure Security Group`.
8. Configure Security Group (TODO: Flesh out how to create this from scratch):
    1. `Select an existing security group`
        1. Security Group ID: `sg-8a2570f6`
        2. Name: `Parature Ticket Search web app`
        3. Description: `SSH access only to the KIS subnet in KGH, HTTP access to NU networks`
9. Click `Review and Launch`.
10. Click `Launch`.
11. Select an existing key pair or create a new key pair
    1. `Choose an existing key pair`: `ubuntu-key-pair`
    2. Check `I acknowledge that I have access to the selected private key file (ubuntu-key-pair.pem), and that without this file, I won't be able to log into my instance.`
    3. Click `Launch Instances`.
12. Click `View Instances`.
13. Find the new instance and select it. Get the following details:
    1. `Public DNS (IPv4)`
    2. `IPv4 Public IP`
    3. `Private IPs`
14. Set the name of the instance to `Parature Ticket Search Dev`

## RDS Database Server

1. Click `Launch DB Instance`.
2. Select `PostgreSQL`. Check box for `Only enable options eligible for RDS Free Usage Tier`. Click `Next`.
3. Instance specifications:
    1. License model: `postgresql-license`
    2. DB engine version: `PostgreSQL 9.6.3-R1`
    3. DB instance class: `db.t2.micro - 1 vCPU, 1 GiB RAM`
    4. Allocated storage: `20 GB`
    5. DB instance identifier: `paratureticketsearch`
    6. Master username: _Pick and store a username, will be used as `DB_USER` in setup_
    7. Master password (confirm): _Generate and store a strong password_ (This will be the `DB_PASS` in setup)
4. Click `Next`.
5. Network & Security settings (TODO: Flesh out how to create VPC security group):
    1. Virtual Private Cloud (VPC): `vpc-e0d21099`
    2. Public accessibility: `Yes`
    3. Availability zone: `No preference`
    4. VPC security groups: Select existing VPC security groups: only `rds-launch-wizard-1`
6. Database options:
    1. Database name: `parature` (This is the `DB_NAME` in setup)
    2. Database port: `5432`
7. Click `Launch DB Instance`.
8. In RDS instance details, copy and store the `Endpoint` address. This will be the `DB_HOST` in setup.
9. Click on the VPC security group `rds-launch-wizard-1`.
10. Click on `Inbound` tab of VPC security group settings.
11. Click `Edit`.
12. Click `Add Rule`:
    1. Type: `PostgreSQL`
    2. Protocol: `TCP`
    3. Port Range: `5432`
    4. Source: _Enter the `IPv4 Public IP` and `Private IPs` values for the EC2 instance here, separated by commas. To make these CIDRs, append `/32` to each IP._
    5. Description: `EC2 Parature Ticket Search`
13. Click `Save`.
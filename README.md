# Project 2 - AWS VPC Peering with Public & Private Subnets

## 📌 Objective

The objective of this project is to create two separate Virtual Private Clouds (VPCs), configure public and private subnets, establish a VPC Peering connection between them, and verify secure communication using EC2 instances.

---

## 🏗️ Architecture

```text
                    AWS Region (ap-south-1)

                  VPC-A (10.0.0.0/16)
        ┌──────────────────────────────────┐
        │ Public Subnet 10.0.1.0/24       │
        │    EC2-A (Public IP)            │
        │                                 │
        │ Private Subnet 10.0.2.0/24      │
        └──────────────────────────────────┘
                   │
             VPC Peering
                   │
        ┌──────────────────────────────────┐
        │ VPC-B (10.1.0.0/16)             │
        │ Public Subnet 10.1.1.0/24       │
        │                                 │
        │ Private Subnet 10.1.2.0/24      │
        │    EC2-B (Private IP)           │
        └──────────────────────────────────┘
```

---

## ☁️ AWS Services Used

- Amazon VPC
- Public & Private Subnets
- Internet Gateway (IGW)
- Route Tables
- VPC Peering Connection
- EC2 Instances
- Security Groups

---

## 📖 Concepts Covered

- Virtual Private Cloud (VPC)
- CIDR Blocks
- Public Subnets
- Private Subnets
- Internet Gateway
- Route Tables
- Route Propagation
- Security Groups
- ICMP (Ping)
- SSH
- VPC Peering
- Private IP Communication

---

## 🛠️ Implementation Steps

### 1. Created VPC-A

- CIDR Block: `10.0.0.0/16`

### 2. Created Subnets

#### VPC-A

- Public Subnet: `10.0.1.0/24`
- Private Subnet: `10.0.2.0/24`

#### VPC-B

- Public Subnet: `10.1.1.0/24`
- Private Subnet: `10.1.2.0/24`

### 3. Configured Internet Gateway

- Created and attached an Internet Gateway to both VPCs.
- Added default route (`0.0.0.0/0`) in the Public Route Table.

### 4. Created VPC Peering

- Requester: VPC-A
- Accepter: VPC-B
- Peering Status: **Active**

### 5. Updated Route Tables

#### VPC-A

Destination

```
10.1.0.0/16
```

Target

```
VPC Peering Connection
```

#### VPC-B

Destination

```
10.0.0.0/16
```

Target

```
VPC Peering Connection
```

### 6. Configured Security Groups

Allowed:

- SSH (Port 22)
- ICMP (Ping)

between both VPC CIDR ranges.

### 7. Launched EC2 Instances

- EC2-A in Public Subnet
- EC2-B in Private Subnet

### 8. Tested Connectivity

Verified communication by pinging the private EC2 instance from the public EC2 instance through the VPC Peering connection.

---

## 📂 Project Structure

```
02-VPC-Peering
│
├── screenshots
│   ├── 01-vpc-a.png
│   ├── 02-vpc-b.png
│   ├── 03-subnets.png
│   ├── 04-internet-gateways.png
│   ├── 05-route-table-vpc-a.png
│   ├── 06-route-table-vpc-b.png
│   ├── 07-vpc-peering.png
│   ├── 08-security-group-a.png
│   ├── 09-security-group-b.png
│   ├── 10-ec2-instances.png
│   └── 11-ping-success.png
│
└── README.md
```

---

## 📸 Project Screenshots

### VPC-A

![VPC-A](screenshots/01-vpc-a.png)

---

### VPC-B

![VPC-B](screenshots/02-vpc-b.png)

---

### Public & Private Subnets

![Subnets](screenshots/03-subnets.png)

---

### Internet Gateways

![IGW](screenshots/04-internet-gateways.png)

---

### Route Table - VPC-A

![Route Table A](screenshots/05-route-table-vpc-a.png)

---

### Route Table - VPC-B

![Route Table B](screenshots/06-route-table-vpc-b.png)

---

### VPC Peering Connection

![Peering](screenshots/07-vpc-peering.png)

---

### Security Group - EC2-A

![Security Group A](screenshots/08-security-group-a.png)

---

### Security Group - EC2-B

![Security Group B](screenshots/09-security-group-b.png)

---

### EC2 Instances

![EC2](screenshots/10-ec2-instances.png)

---

### Ping Verification

![Ping](screenshots/11-ping-success.png)

---

## ✅ Outcome

- Successfully created two isolated VPCs.
- Configured public and private subnets.
- Attached Internet Gateways.
- Configured Route Tables.
- Established VPC Peering.
- Enabled secure communication between VPCs.
- Verified connectivity using ICMP (Ping).

---

## 🎯 Key Learnings

- VPC networking fundamentals
- CIDR planning
- Public vs Private Subnets
- Internet Gateway configuration
- Route Table management
- Security Group rules
- VPC Peering implementation
- Private IP communication
- AWS networking best practices

---

## 👨‍💻 Author

**Durgesh Gupta**

AWS Networking Mini Project
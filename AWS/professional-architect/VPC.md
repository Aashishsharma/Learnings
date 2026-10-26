# VPC
- logically isolated virtual network
- divided into public and private subnets
- EC2 instances inside public subnets are accessible over the internet
- Under private subnets, EC2's are not reachable from internet, however EC2's can access internet using NAT
- even if we don't create any VPC, all our resources are added into default VPC by AWS
- VPCs are region specific

> [!NOTE]
> ## CIDR (Classless Inter-Domain Routing)
>
> - **CIDR** is a notation used to define an **IP address range** for a network.
> - It is written as **`IP Address/Prefix Length`**, where the prefix length determines how many IP addresses are available.
>
> ---
>
> ### Format
>
> ```text
> 10.0.0.0/16
> │        │
> │        └── Prefix Length
> └────────── Network Address
> ```
>
> - **Smaller prefix** → More IP addresses.
> - **Larger prefix** → Fewer IP addresses.
>
> ---
> ![alt text](../PNG/VPC7.PNG "Title") 
> 
> ---
> - A **VPC** is assigned a CIDR block (e.g., `10.0.0.0/16`).
> - **Subnets** must use CIDR ranges **within the VPC's CIDR**.
> - Subnet CIDRs **cannot overlap**.

> [!NOTE]
> - ![alt text](../PNG/VPC8.PNG "Title") 

## Default VPC
- All new AWS accounts have a default VPC, and this VPC has access to internet
- New EC2 instances are launched into this default VPC by default  
![alt text](../PNG/DVPC.PNG "Title")  
- Default VPC has 3 subnets (each subnet for each AZ within the region), and each subnet will get CIDR assigned  
- These subnet CIDRs will determine IP address of EC2 launched inside this VPC / subnet  
![alt text](../PNG/DVPC1.PNG "Title")  
- the default VPC attaches Internet gateway to routing rules so all EC2 instances within that VPC / subnet will have access to the internet  
 ![alt text](../PNG/DVPC2.PNG "Title")  
- The first rule - where destination = local - indicates that any traffic originating from 172.31.0.0/16 will remain local (i.e, traffic will remain inside the subnet only)
- Note - EC2 can access intennet means, from EC2 instnance we can access internet, and it is not the other way around, for EC2 to be accessed over the internet, EC2 must be (in public subnet, have public IPv4, appropriate sec grp and NACL rules configured)

## VPC
![alt text](../PNG/VPC9.PNG "Title")  

#### Creating VPC
![alt text](../PNG/VPC10.PNG "Title")  
- Note the CIDR block cannot go beyond 10.0.0.0/15 - because max limit is /16 in AWS

> [!NOTE]
> ## Subnets
>
> - A **Subnet** is a **portion of a VPC's IP address range (CIDR block)** where AWS resources (EC2, RDS, Lambda ENIs, etc.) are deployed.
> - Every resource launched in a subnet receives a **private IP address** from that subnet's CIDR range.
>
> ---
>
> ### How it Works
>
> ```text
> VPC
> CIDR: 10.0.0.0/16
>         │
>         ├──────────────┐
>         ▼              ▼
> Public Subnet     Private Subnet
> 10.0.1.0/24       10.0.2.0/24
>      │                 │
>      ▼                 ▼
> EC2: 10.0.1.10    EC2: 10.0.2.15
> ```
>
> ---
>
> ### Why are Subnets Needed?
>
> - Divide a VPC into **smaller networks**.
> - Organize resources (e.g., Public and Private).
> - Control network routing and security.
> - Each subnet exists in **one Availability Zone (AZ)**.
>
> - ![alt text](../PNG/VPC11.PNG "Title")   

### Creating subnet
![alt text](../PNG/Sub1.PNG "Title")  
- after selecting VPC, we need to select - CIDR range and to which AZ, then subnet will cater to
- generally for public subnets - the IP ranges are kept smaller (since public IPs are need for only few services like ALB), and for private subnets, the range should be more
![alt text](../PNG/Sub2.PNG "Title")    
- create multiple subnets inside the same VPC, catering to different AZs  
![alt text](../PNG/Sub3.PNG "Title")   
- above we have created 4 subnets inside 1 VPC, only the names are public and private subnets, they are not yet configured to be public / private subnets
- **We need to create Internet Gateway to**  
- 1. allow resources (like EC2, Lambda) to access internet
- **Internet gateway needs to be** - 
- 1. Created separately from VPC
- 2. Then must be attached to VPC - only one IGW can be attached to 1 VPC
- 3. Attaching IGW to VPC alone will not give intert access, we must edit route tables to allow internet access  
- **NOTE** - IGW is attched to VPC level, not at subnet level

![alt text](../PNG/VPC12.PNG "Title")  
- 1. Edit route table to connect to EC2 instance inside public subnet
- 2. Route table connects to IGW which then connectes to internet  

### Different types of Gateways in AWS
![alt text](../PNG/pgw.PNG "Title")   

#### Creating Internet Gateway (IGW)
1. goto VPC, select IGW
2. give name and click on create
3. attach the created IGW to the VPC we created above
4. this still does not give access to internet for resources (like EC2 created inside the VPC we created above)
5. We need to edit route tables

#### Creating Route tables
1.  Create Route tables, select VPC to which this Route table will be assinged  
![alt text](../PNG/RT1.PNG "Title")  
2. Once Route table is created, then associate the subnets within the VPC (we attached in step 1)  
![alt text](../PNG/RT2.PNG "Title")  
3. We created 2 Route tables (for public and provate subnets), and associated those subnets to resp. Route tables  
![alt text](../PNG/RT3.PNG "Title")  
4. So 2 public subnets attached to 1 public route table, and 2 private subntes are attched to 1 private Route table (Note - still the public / private Route tables and public / private subnets are still names, nothing differentiates public and private yet)
5. Now the IMP part - editing route tables  
![alt text](../PNG/RT4.PNG "Title")  
- the frst rule is autocreated when route table is created
- this rules states that any resource within the associated Subnet wnats to connect to (10.0.0.0/16) - then reroute that connection to the same VPC, (hence local), so the traffic stays within local, and never leaves VPC
- the second rule states that any resource from our VPC want to connect to (0.0.0.0/0, which is internet), then reroute the traffic to the internet gateway (which will then send the traffic to the internet)
- so the second rule only allows inititating connection to the intenret from our VPC resources (like EC2)
- for the intenret to inititate connection to our VPC resources like EC2, the connection is reouted through internet gateway (and for this, or EC2 needs to have piblic IP, allows security and NACL rules from anywhere)
- **Remember - the route table rules are only for the resources within that subnet, to which the route table is attached to**

### Now with the above setting we have 
> [!NOTE]
> #### Outbound Flow (EC2 → Internet)
>
> ```text
> EC2
> (10.0.1.10)
>        │
> Wants to access google.com
> (142.x.x.x)
>        │
>        ▼
> Route Table checks destination
>        │
> Destination NOT in 10.0.0.0/16
>        │
>        ▼
> Match:
> 0.0.0.0/0 → Internet Gateway
>        │
>        ▼
> Internet Gateway
>        │
>        ▼
> Internet
> ```
>
> **Meaning:** The route tells AWS **how to send outgoing traffic** to the Internet.
>
> ---
>
> #### Inbound Flow (Internet → EC2)
>
> ```text
> Internet User
>        │
> Sends request to EC2 Public IP
>        │
>        ▼
> Internet Gateway
>        │
> Delivers packet into the VPC
>        │
>        ▼
> EC2
> (Security Group + NACL checked)
> ```
>
> **Notice:** The route table is **not consulted** for the incoming packet.
>
> AWS already knows:
>
> - this Public IP belongs to this EC2
> - this EC2 is inside this subnet
>
> so it delivers the packet directly.
>
> ---
>
> #### So what does `0.0.0.0/0 → Internet Gateway` actually do?
>
> **It provides Internet connectivity (ONLY FOR resources in PUBLIC SUBNET) for the subnet.**
>
> - ✅ Allows resources in the subnet to **send traffic to the Internet**.
> - ✅ Allows **return traffic** from the Internet back to the EC2.
> - ✅ Allows SSH connection to EC2, because SSH is 2 way communication and this rule must be present
> - ❌ Does **not** by itself allow Internet users to connect to EC2.
>
> Internet users can connect only if **all** of these exist:
>
> - Public IP / Elastic IP
> - Internet Gateway
> - Security Group allows inbound
> - NACL allows inbound

### Giving Internet access to resources inside PRIVATE SUBNETs
#### Bastion Host  
![alt text](../PNG/BH.PNG "Title")  
**GOAL** - Allow users from Internet to connect to EC2s which are inside private subnets
**Working logic**  
- Bastion host (BH) is nothing but an EC2 instance launched inside public subnet of a VPC
- Since BH is in same VPC, it can connect to EC2 instances from private VPCs
- We configure Sec grp of Private EC2s to allows traffic only from BH
- We configure Sec grp of BH to allow traffic from internet (but only from restricted CIDRs, such that only Corporate IP ranges can access this BH)

**DEMO**  
1. We create BH in public subnet and 1 EC2 in private subnet
2. Then we SSH into BH, and then from that BH, we SSH into the private EC2  
![alt text](../PNG/BH1.PNG "Title")  
- 10.0.0.72 is IP of BH and we SSH and 10.0.22.82 is IP of private EC2
- So we can access private EC2 from BH, but still private EC2 cannot access internet - see in the image - the ping command failed
- Soultion - use **NAT instances**   

### What is NAT

[!NOTE]
> **VVIP** - - **NAT Gateway** translates the **private IP address of a resource to a public IP address** for outbound internet communication.  

### NAT Gateway

![alt text](../PNG/NAT.PNG "Title")  
- NAT instance (not NAT Gateway) is another EC2 living in public subnet
- It re-writes the Source and Dest IP at packet levels hence Source / Destination check of IPs at EC2 level must be disabled  
- NAT instances are getting decommissioned
- There is a pre-configured AMI available for NAT instances
- **Disadvantages**
- 1. It is not highly available / scalable
- 2. Traffic bandwidth depends on your EC2 instance type
- 3. More cost, because we need to pay cost for NAT instance, data processed and NAT instance will connect to IGW, so we will need IGW as well, and then pay price for IGW as well

#### Configuring NAT instances
1. Launch EC2 - select NAT AMI from AWS or Marketplace
2. In the launch console, configure Network settings to allow traffic only from VPC resources (configure CIDR range of the VPC we have created). NAT is used to allow resources from private subnet to access the internet. It does not allow outside resources to connect to your private EC2s
3. Once NAT instance is created, edit it's settings to disable source / destination IP check (becuase NAT will re-write the IPs)
4. Now goto Route tables, which caters to private subnets, and add a second rule  
![alt text](../PNG/NAT1.PNG "Title")  
- So for any desitination initiated by any resource from this private subnet, the request will go through NAT instances, and they we re-write packets and send to the actual intert server
- Now we can ssh to bastion host, then ssh to private EC2, now if we do ping www.google.com, now the command should work prooving that private EC2s can access the internet

### NAT Gateways
- These are AWS managed NAT instances
- so highly available / scalable, no administration needed
- hence can manage large traffic networks, can autoscale
- it is created in specific AZ and will have an elastic IP
- we should create multiple NAT gateways in multiple AZs for fault tolerance (**remember? while creating subnets, we choose AZ? so for each AZ, in this case subnet, create a NAT gateway**)  

#### Configuring NAT Gatways
1. Click create, choose subnet to which NAT gateway will cater to and allocate Elastic IP  
![alt text](../PNG/NAT2.PNG "Title")   
2. Then edit the rules inside route table associated with the subnet and add the newly created NAT gateway as target  
![alt text](../PNG/NAT3.PNG "Title")   

#### Regional NAT
![alt text](../PNG/NAT4.PNG "Title")   
- Normal NAT gateways were associated with subnets, RNAT is assoicated at VPC level

> [!NOTE]
> # Summary
>
> - **Internet Gateway (IGW):** Enables **Internet connectivity** for resources in a **public subnet** (supports both inbound and outbound Internet traffic, provided the resource has a Public IP and security rules allow it).
> - **Bastion Host:** Use Bastion Host to allow internet users to connect to resources inside private subnets
> - **NAT Gateway:** Allows resources in **private subnets** to **initiate outbound Internet connections**, while **preventing inbound connections initiated from the Internet**.

#### Now once VPC and subnets are configured, we can launch EC2 instances inside a specific VPC / subnets we created above  
![alt text](../PNG/VPC13.PNG "Title")  

## NACL - Network Access Control List
- Allow / Block traffic (firewall) at subnet level
- NACLs are stateless (so an incoming request will also need it's corresponding outbound rule), where as security groups are stateful, which means any traffic that comes, the security group will allow it to go out 
- NACLs have deny rules, which security groups do not have, SGs only have allow rule
- So to block just a single IP, we have to use NACL, SG won't work  
- NACL cannot span across multiple subnets, they cater to only one subnet, where as sec groups can be attched to multiple EC2s from different subnets, but not in different VPCs  
![alt text](../PNG/NACL.PNG "Title")  
![alt text](../PNG/NACL1.PNG "Title")  

#### Ephemeral ports
- it is a standard TCP/IP networking concept
- An **Ephemeral Port** is a **temporary, automatically assigned source port** used by the client when initiating a network connection.
- It exists only for the duration of the connection and is released afterward. 
- ports numbers typically used are from 1024-65535 
![alt text](../PNG/NACL2.PNG "Title")  
- The **client** initiates the connection and the OS automatically assigns a temporary **ephemeral source port** (`50105`).
- The request is sent from **`11.22.33.44:50105`** to the web server **`55.66.77.88:443`** (HTTPS).
- The web server processes the request and sends the response **from port `443` back to the client's ephemeral port `50105`**.
- The client uses the ephemeral port to identify **which application/process** should receive the response.

#### NACL with Ephemeral ports
- since we know NACL are stateless, and Ephemeral ports can be any, to establish a connection we need to whitelist all the ports
- same issue does not occur with security groups, because they are stateful  
![alt text](../PNG/NACL3.PNG "Title")  
- The web server sends a request to the database on **port 3306**, so the **Web NACL** must allow **outbound TCP 3306**, and the **DB NACL** must allow **inbound TCP 3306**.
- The database sends the response back to the web server's **ephemeral port (1024–65535)**, so the **DB NACL** must allow **outbound ephemeral ports**, and the **Web NACL** must allow **inbound ephemeral ports**.
- This is required because **Network ACLs are stateless**, so both the request and the response must be explicitly allowed.  
- see below default inbound rules for Default NACL created for Default VPC (it associates with all the subnets by default in a given VPC)  
![alt text](../PNG/NACL4.PNG "Title")  

## VPC peering
- Connects 1 VPC with another VPC **privately**
- VPC peering connection is not transitive (if VPC A and B are connected, and B and C are connected, that does not mean that A and C can connect, they still need a separate VPC peering)
- VPCs that needs to be connected must not have overlapping CIDRs  
- without VPC peering, we cannot 2 EC2s from different VPCs cannot talk to each other
**Creating VPC peering**
1. Create VPC peering
![alt text](../PNG/VPC14.PNG "Title")  
2.  Once VPC peering connection is created, the non local VPC (see above image), needs to accept the VPC peering connection  
![alt text](../PNG/VPC15.PNG "Title")  
3. Now we need to edit route tables to send traffic to that other VPC
![alt text](../PNG/VPC16.PNG "Title")  
- here the destination IP is the CIDR of the other VPC we want to peer with
- we need to do the same thing in the other VPC's route table and add current VPC's CIDR in the routing rules

## VPC endpoints
- since all AWS services like SNS, DynamoDB are publicly available, if our EC2s inside private subnet needs to connect to SNS / DynamoDB, then the flow us from EC2 -> NAT -> IGW -> SNS / DynamoDB, (see below image) and connection between IGW to SNS / DynamoDB is over the public internet
- instead use VPC endpoints, which directly and privately connects to AWS services (SNS / DynamoDB)
- thus providing more security (because of private connection), and improved latency (because of reducing hops and provate connection)  
![alt text](../PNG/VE.PNG "Title")  


> [!NOTE]
> ### Endpoint types
> ![alt text](../PNG/VE1.PNG "Title")  
>
> ### Interface Endpoint (PrivateLink)
> Interface endpoint !== Private link
> Interface underneath uses private link
> Gateway endpoints is only available for DynamoDB, where as Interface endpoint is for all AWS services
> **Configuration**
>
> 1. Create an **Interface VPC Endpoint** for an AWS service (e.g., SNS, SQS, Secrets Manager).
> 2. AWS creates an **ENI (private IP)** in your selected subnet.
> 3. Attach a **Security Group** to the endpoint ENI.
>    - **Inbound:** Allow traffic **from your EC2/application** (e.g., TCP 443).
>    - **Outbound:** Allow all (default), so the endpoint can communicate with the AWS service.
>
> **Working**
>
> - EC2 sends an HTTPS request to the AWS service.
> - DNS resolves the service name to the **endpoint's private IP**.
> - The request first reaches the **endpoint ENI**, whose **Security Group** verifies that the EC2 is allowed.
> - The endpoint privately forwards the request to the AWS service over the AWS network (no Internet Gateway or NAT Gateway required).
>
> ---
>
> ### Gateway Endpoint
>
> **Configuration**
>
> 1. Create a **Gateway Endpoint** for **S3** or **DynamoDB**.
> 2. Associate the required **route table(s)**.
> 3. AWS automatically adds a route to the Gateway Endpoint.
> 4. (Optional) Attach an **Endpoint Policy** to restrict access.
>
> **Working**
>
> - EC2 sends a request to S3/DynamoDB.
> - The route table directs the traffic to the **Gateway Endpoint**.
> - The request reaches S3/DynamoDB privately without using an Internet Gateway or NAT Gateway.
>
> **Key Difference**
>
> - **Interface Endpoint:** Uses an **ENI + Security Group**.
> - **Gateway Endpoint:** Uses a **Route Table** (no Security Group).

### VPC Endpoint DEMO
- our EC2 inside private subnet is able to access the internet because of the 2nd rule in the below image  
![alt text](../PNG/VE2.PNG "Title")  
- the rule 0.0.0.0/0 -> NAT instance basically lets EC2s to access internet
- so if we SSH into our private EC2 (obviously via Baistion Host), and if we do ```aws s3 ls``` (the connection is eastablished via NAT -> publick internet -> S3), we will get the list of buckets
- if we remove that rule, then internet connection is lost and ```aws s3 ls``` fails
- Now we will establish the connection via VPC endpoint
1. Click on create endpoint
2. select the service to which this endpoint (Interface / Gateway endpoint) will cater to s3, SNS?  
![alt text](../PNG/VE3.PNG "Title")  
3. Then select the VPC and AZ to which the endpoint needs to be deplyed  
![alt text](../PNG/VE4.PNG "Title")  
4. Then select secgrp (if it is interface endpoint) for this VPC endpoint (so when req. comes from EC2 to access outside internet, it can accept / block the req. based on thsi rule)  
![alt text](../PNG/VE5.PNG "Title")  
4. b. if it is a gateway endpoint, then select the route table which needs to be modified for this endpoint (so that AWS behind the scene will update the routing rules so that any req made within the selected VPC and subnet will route the reqs to this VPC endpoint)  
![alt text](../PNG/VE6.PNG "Title")  

- **so key advantage of VPC - we can access s3 service, and our EC2 still does not have access to the internet**  

> [!NOTE]
> #### Interface VPC Endpoint Flow
>
> **Example:** EC2 in a private subnet needs to access **Secrets Manager**.
>
> ### Step 1
>
> Create an **Interface VPC Endpoint** for Secrets Manager in your subnet.
>
> ---
>
> ### Step 2
>
> AWS creates an **ENI** inside the subnet.
>
> Example:
>
> ```text
> EC2             : 10.0.1.10
> VPC Endpoint ENI: 10.0.1.100
> ```
>
> ---
>
> ### Step 3
>
> Attach a **Security Group** to the endpoint ENI.
>
> Example:
>
> ```text
> Inbound:
> Allow TCP 443
> Source = EC2 Security Group
> ```
>
> This means **only your EC2 instances are allowed to connect to the endpoint.**
>
> ---
>
> ### Step 4
>
> EC2 makes an HTTPS request to Secrets Manager.
>
> If **Private DNS** is enabled:
>
> ```text
> secretsmanager.amazonaws.com
>        │
>        ▼
> Resolves to
> 10.0.1.100 (Endpoint ENI)
> ```
>
> ---
>
> ### Step 5
>
> The request reaches the **Endpoint ENI**.
>
> The endpoint's **Security Group** checks whether the EC2 is allowed to connect.
>
> ---
>
> ### Step 6
>
> If allowed, AWS privately forwards the request from the endpoint to **Secrets Manager** over the AWS network.
>
> ---
>
> ### Result
>
> - No Internet Gateway required.
> - No NAT Gateway required.
> - Traffic never leaves the AWS private network.


## VPC FLow logs
- captures info about IP traffic going through (VPC, Subnet, ENI)  
- log data gets stored in S3, Cloudwatch, KDS
- can also capture logs for ELB, RDS, Redshift  
![alt text](../PNG/VPCFL.PNG "Title")  

#### Creating VPC FLow logs
![alt text](../PNG/VPCFL1.PNG "Title")  

**AWS Private link** - allows us to connect a service running in our VCP to a service running in another VPC

- **Note - if EC2, connects with S3, the connetion and all the HTTP calls are made via Public internet**  
- this is true for all the resoruces in AWS that talk to each other
- if we wan't AWS services to connect over private connection, then we use VPC endpoints

### VPN
- Connects 2 networks securly (encrypted)
#### VPC vs VPN

| | **VPC** | **VPN** |
|---|---|---|
| What it is | A **private network** in AWS | An **encrypted connection/tunnel** between networks |
| Purpose | Provides network isolation for AWS resources | Provides secure connectivity over another network, usually the internet |
| Contains | Subnets, route tables, security groups, NACLs, etc. | VPN tunnel, encryption, VPN gateway |
| Key idea | **Where resources live** | **How networks connect securely** |

#### Simple Example

```text
                    AWS
              ┌──────────────┐
              │     VPC      │
              │              │
              │  EC2    RDS  │
              │              │
              └──────┬───────┘
                     │
                  VPN Tunnel
                     │
                     │ Encrypted
                     │
              ┌──────┴───────┐
              │ Office       │
              │ Network      │
              └──────────────┘
```

Office VPN Gateway                    AWS VPN Gateway
       │                                     │
       │  "Prove who you are"                │
       │◄──────── Authentication ───────────►│
       │                                     │
       │      Shared secret / certificates   │
       │                                     │
       └────────── VPN Tunnel ───────────────┘

#### Connecting on-prem datacenter with cloud - 
1. using site-to-site VPN  
![alt text](../PNG/pstsvpn.PNG "Title")   
- Note that on AWS site we are using VPN Gateway to establish VPN connection, but it only supports IPv4, to support IPv6, replace the VPN gateway with Transit Gateway
- Transit Gateway will aslo allows connection to multiple VPCs  

![alt text](../PNG/STSVPN2.PNG "Title")   

2. Direct connect (DX)  
![alt text](../PNG/DX.PNG "Title")   
- if we want to setup direct connect with multiple VPCs, then we use DX-Gateway  
- Connection in DX is not encrypted, because it is private conn, if still want encryted conn - use DX + VPN
![alt text](../PNG/DX1.PNG "Title")   
![alt text](../PNG/DX2.PNG "Title")   

![alt text](../PNG/DX3.PNG "Title")   

managing and communicating between VPC can become complicated, solution - **Transit Gateway** 
![alt text](../PNG/VPC5.PNG "Title")   
- Transit gateway is the only service that uses IP Multicast  

#### AWS client-VPN
![alt text](../PNG/pcvpn.PNG "Title")   
- Note that how we can use this AWS client VPN to connect to resources (like RDS) inside private subnet
- without AWS client-vpn, we had to use **bastion hosts**
- so now we have 2 ways to connect to resources in private subnets

> [!NOTE]
> ### VPC Traffic Mirroring
>
> - **VPC Traffic Mirroring** copies **network packets** from an EC2 instance's **Elastic Network Interface (ENI)** to another destination for monitoring and analysis.
> - It is used for **packet inspection, security monitoring, troubleshooting, and intrusion detection** without affecting the original traffic.
>
> ---
>
> #### How it Works
>
> 1. Choose the **source ENI** whose traffic you want to monitor.
> 2. (Optional) Apply **Traffic Mirror Filters** to capture only specific traffic (e.g., TCP 443).
> 3. Configure a **Traffic Mirror Target** (e.g., EC2 running Wireshark, IDS/IPS, or a Network Load Balancer).
> 4. AWS copies matching packets and sends them to the target, while the original traffic continues normally.
>

### IPv6 in VPC
- IPV4 only provides 4.3 Billion IP address, which will exhaust soon
- Every IPv6 in AWS is public and Internet routable
- Resources inside our VPC can have both IPv4 and IPv6 address (IPv4 for public / private IP and IPv6 for public address)

### Egress-only Internet gateway
![alt text](../PNG/EIG.PNG "Title")   
- FLow for IPv6  
![alt text](../PNG/EIG1.PNG "Title")   
- Info - In route tables - 0.0.0.0/0 is for IPv4 and ::/0 is for IPv6  
- Scenario 1 - Web server in public subnet connects to IGW and access internet, and also intenret can initiate the connetion
- Scenario 2 - Web server from private subnet connects to NAT gateway, and can access Internet **(over IPv4)**, however internet cannot initiate connection to this server
- Scenario 3 - Web server from private subnet connects to Egress only IG, and can access Internet (**(over IPv6)**), however internet cannot initiate connection to this server  
- **Summary**
  - To allow **EC2 instances in a private subnet** to access the Internet:
    - **IPv4** → Route traffic to a **NAT Gateway**.
    - **IPv6** → Route traffic to an **Egress-Only Internet Gateway**.
  - **Instances in a private subnet cannot receive unsolicited inbound connections from the Internet.**, which means internet cannot initiate connection requests to resources in private subnets

### Managed Prefix list
- **What:** A managed collection of **CIDR blocks (IP ranges)** that can be referenced as a single object in VPC rules.  
![alt text](../PNG/pmpl.PNG "Title")   


#### Managed Prefix List is needed
Suppose an EC2 instance in a private subnet needs to access **DynamoDB**.

#### Without Managed Prefix List

You would need to maintain the DynamoDB IP ranges yourself:

EC2 → Route Table → DynamoDB IP ranges

AWS can change these DynamoDBIP ranges, so manually maintaining them would be difficult.

#### With AWS-Managed Prefix List

AWS provides a managed prefix list for DynamoDB, for example:

`com.amazonaws.<region>.dynamodb`

You can reference it directly in the Route Table:

Destination: DynamoDB Prefix List
Target: DynamoDB Gateway Endpoint

So the routing becomes:

EC2 → Route Table → DynamoDB Prefix List → DynamoDB

AWS maintains the CIDRs inside the prefix list.

#### Why useful?

If AWS changes DynamoDB's IP ranges:

AWS updates the prefix list → your route automatically uses the updated ranges.

> **You reference the DynamoDB service as a prefix list instead of maintaining its individual IP ranges yourself.**

##### But we use VPC gateway endpoint for DynamoDB, so why do we need managed prefix list. That is correct, because reqs well go through that endpoint, However, AWS-managed prefix lists **can still be used with DynamoDB** in Security Groups.

#### Usecase for managed prefix list
![alt text](../PNG/pmpl1.PNG "Title")   

##### What is the use case?

> **Allow only CloudFront to access your ALB instead of allowing direct access from the entire internet.**

##### Architecture

Internet  
↓  
CloudFront  
↓  
CloudFront Managed Prefix List  
↓  
ALB  
↓  
EC2

---

##### The problem

Suppose your ALB Security Group has:

    Inbound:
    TCP 443
    Source: 0.0.0.0/0

This allows **any internet source** to directly access the ALB.

But your requirement is:

> Users should access the application through **CloudFront only**.

You don't want users to bypass CloudFront and directly access the ALB.

---

##### Solution — CloudFront Managed Prefix List

AWS provides an **AWS-managed prefix list containing CloudFront IP ranges**.

Instead of:

    ALB Security Group

    Source: 0.0.0.0/0
    Port: 443

Configure:

    ALB Security Group

    Source: CloudFront Managed Prefix List
    Port: 443

Now:

    CloudFront IP
        ↓
    Matches CloudFront Prefix List
        ↓
    ALB → Allowed

But:

    Random Internet IP
        ↓
    Doesn't match Prefix List
        ↓
    ALB → Denied

---

##### What is `pl-3b927c52`?

`pl-3b927c52` is the **Prefix List ID**.

Instead of manually adding all CloudFront CIDR ranges to the Security Group, you reference the prefix list:

    Source:
    pl-3b927c52

AWS manages the CIDRs inside the prefix list.

If CloudFront IP ranges change:

    AWS updates Prefix List
            ↓
    Security Group automatically uses
    the updated IP ranges

---

##### Important SAP-C02 point

The CloudFront prefix list represents **CloudFront's AWS-managed IP ranges**.

It does **not inherently identify your specific CloudFront distribution**.

Therefore:

    CloudFront Prefix List
            ↓
    CloudFront IP ranges
            ↓
    ALB

This means the rule allows traffic originating from **any AWS owned CloudFront IP ranges**, that means any other accounts CLoudfront's dstiro can access it, but it is still secure as opposed to opening it to the entire public 

##### Key takeaway

> **Managed Prefix List = a centrally maintained collection of IP ranges that can be referenced as a single source/destination in VPC networking rules.**

For this example:

> **CloudFront Managed Prefix List → ALB Security Group → allow traffic from CloudFront IP ranges without manually maintaining CloudFront CIDRs.**

**if we are anyways going make the app public, then why to force traffic from cloudfront?**  
- cahcing at the edge, TLS termination at the edge

## VPC Networking cost
![alt text](../PNG/NC.PNG "Title")   
- all the price is per Gbps
> [!NOTE]
> ## EC2 to EC2 Communication (Different AZs)
> In above image use see 2 EC2s connecting via public and private IP
> How can we achieve that?
> If both EC2 are connected privately, then they use private IPv4
> If they are conneted over the internet, then public IPv4 is used
> so If both EC2 instances are:
> - In the **same VPC** (or connected VPCs via VPC Peering/Transit Gateway), and
> - You connect using the **private IP** or a DNS name that resolves to the private IP,
>
> then the traffic **stays on the AWS private network**.
>
> No Internet Gateway, NAT Gateway, or public IP is used.

![alt text](../PNG/VC.PNG "Title")   
**Key thing to remember** - To minimze networking cost, try and transfer data within AWS network only wherever possible  
- also, keep communicating EC2s in same AZ to reduce cost related to inter-region commuincation (but this will hamper disaster recovery)  

![alt text](../PNG/VC1.PNG "Title")   

![alt text](../PNG/VC2.PNG "Title")   
- we know 2 ways to connect EC2s from private Subnet to s3/dynamoDB or any other AWS service
1. Using NAT gateway - higher cost, goes over the internet
2. Using VPC endpoint - very cheap, goes over AWS private 

## Shared VPCs
- AWS Resource Access Manager (RAM) allows us to share resource across AWS accounts
- VPCs can be shared with different accounts **and both the accounts must be in the same region**
- You din't share a VPC, but you share a subnet
- Goto RAM, click on share resource, select subnet, which you want to share
- then enter the account ID of the terget AWS account with whome this needs to be shared
- the target account will now directly see the VPC as any other VPC
- note that only subnet is shared, any resources created inside that subnet (EC2 / RDS) will NOT get shared

### Network Address Usage (NAU)

**NAU** is an AWS VPC tool that monitors **how many network addresses/resources you're using** in a VPC and helps identify whether you're approaching **VPC network-address limits**.  
- Since we have provided CIDRs in subnet, so there are limited range of IP address that can be assigned to a resource,  
- For example, if the subnet CIDR is **172.0.0.0/20**:
  - Total IP addresses = `2^(32 - 20)`
  - = `2^12`
  - = **4,096 IP addresses**
- so if number of resources we create inside the subnet comes closer to 4096, then NAU will let us know

#### What does it monitor?

It tracks network-related resource usage such as:

- ENIs
- Private IPv4 addresses
- Public IPv4 addresses
- Other VPC networking resources

#### Example

Suppose:

    VPC
    └── Private IPv4 address usage: 90%

NAU can show the usage and help you determine which resources are consuming the addresses.

#### NAU units
- below is the NAU unit each resource consumes  
| VPC Resource | NAU Units |
|---|---:|
| **EC2 IPv4 address** (private or public) | **1** |
| **EC2 IPv6 address** | **1** |
| **Additional ENI attached to EC2** | **1** |
| **Network Load Balancer (NLB) — per AZ** | **6** |
| **Gateway Load Balancer (GWLB) — per AZ** | **6** |
| **VPC Interface Endpoint — per AZ** | **6** |
| **Transit Gateway attachment** | **6** |
| **Lambda function** | **6** |
| **NAT Gateway** | **6** |
| **EKS Pod** | **1** |  

- **we can measure NAU usage using Cloudwatch metrics - AWS/EC2/NetworkAddressUsage**  


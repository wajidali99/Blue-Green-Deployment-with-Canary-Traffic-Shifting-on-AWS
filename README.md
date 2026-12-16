# Blue-Green Deployment with Canary Traffic Shifting on AWS

A hands-on project that deploys two identical, isolated environments (**Blue = Version 1**, **Green = Version 2**) behind an **AWS Application Load Balancer (ALB)**, then shifts traffic from Blue to Green using a **Canary deployment** strategy, with zero downtime.

> Completed as part of a KodeKloud cloud lab.

---

## Overview

Deploying a new application version should not mean taking the system offline. In this project:

- Two identical environments (Blue and Green) run in separate Availability Zones.
- An ALB is the single entry point for users.
- Traffic is moved gradually: first a small percentage (20%) goes to Green so errors can be watched, and only then is the full 100% cutover done.

This minimizes the blast radius if an update fails, and makes rollback as simple as changing listener weights back.

## Architecture

```
                     Internet
                        |
                 [ Internet Gateway: BG-IGW ]
                        |
        +---------------+----------------+
        |         VPC: BG-VPC            |
        |         10.0.0.0/16            |
        |                                |
        |   [ ALB: BlueGreen-ALB ]       |
        |      HTTP:80 weighted rule     |
        |       /                \       |
        |   80% (then 0%)    20% (then 100%)
        |     /                    \     |
        | [TG-Blue]             [TG-Green]|
        |    |                      |    |
        | Public-1               Public-2|
        | us-east-1a             us-east-1b
        | 10.0.1.0/24            10.0.2.0/24
        | Blue-Server (V1)    Green-Server (V2)
        +--------------------------------+
```

## AWS Services Used

- Amazon VPC (subnets, Internet Gateway, route tables)
- Amazon EC2 (Amazon Linux 2023, `t3.micro`, User Data)
- Security Groups
- Elastic Load Balancing: Application Load Balancer and Target Groups

---

## Implementation

### Task 1: Networking

| Resource | Configuration |
|---|---|
| VPC | `BG-VPC`, CIDR `10.0.0.0/16` |
| Subnet 1 | `Public-1`, `us-east-1a`, `10.0.1.0/24` |
| Subnet 2 | `Public-2`, `us-east-1b`, `10.0.2.0/24` |
| Auto-assign public IPv4 | Enabled on both subnets |
| Internet Gateway | `BG-IGW`, attached to `BG-VPC` |
| Route Table | `BG-RT`, route `0.0.0.0/0` to `BG-IGW`, associated with both public subnets |

An ALB needs at least two subnets in different Availability Zones, which is why both subnets sit in different AZs.

### Task 2: Blue Environment (Version 1)

- **Instance:** `Blue-Server`
- **AMI:** Amazon Linux 2023, **Type:** `t3.micro`, no key pair
- **Network:** `BG-VPC`, subnet `Public-1`
- **Security Group:** `Web-SG` (new), inbound HTTP (80) from `0.0.0.0/0`
- **User Data:**

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo '<html><body style="background-color:blue; color:white"><h1>🟦 VERSION 1 (BLUE)</h1></body></html>' > /var/www/html/index.html
```

### Task 3: Green Environment (Version 2)

- **Instance:** `Green-Server`
- **AMI:** Amazon Linux 2023, **Type:** `t3.micro`, no key pair
- **Network:** `BG-VPC`, subnet `Public-2`
- **Security Group:** existing `Web-SG` (default VPC security group unchecked)
- **User Data:**

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo '<html><body style="background-color:green; color:white"><h1>🟩 VERSION 2 (GREEN)</h1></body></html>' > /var/www/html/index.html
```

### Task 4: Target Groups

| Target Group | Type | VPC | Protocol | Registered Target |
|---|---|---|---|---|
| `TG-Blue` | Instances | `BG-VPC` | HTTP (80) | `Blue-Server` |
| `TG-Green` | Instances | `BG-VPC` | HTTP (80) | `Green-Server` |

Each environment has its own target group, so traffic can be controlled for each one separately.

### Task 5: Application Load Balancer

- **Name:** `BlueGreen-ALB` (Application Load Balancer)
- **Network mapping:** `BG-VPC`, both `us-east-1a` (`Public-1`) and `us-east-1b` (`Public-2`)
- **Security Group:** `Web-SG` (default removed)
- **Listener:** HTTP (80), default action forwards to `TG-Blue`
- Waited for the state to become **Active** before continuing.

At this point 100% of traffic goes to Blue.

### Task 6: Canary Traffic Shift

1. **Verify status quo:** Opened the ALB DNS name (`http://...`). Only **🟦 VERSION 1 (BLUE)** appears, even after repeated refreshes.
2. **Canary rule:** Edited the HTTP:80 listener rule and set weights:
   - `TG-Blue`: **80**
   - `TG-Green`: **20**
3. **Propagation pause:** Waited 30 to 60 seconds for the rule to update.
4. **Test the shift:** Refreshing repeatedly shows roughly 80% Blue and 20% Green.
5. **Full cutover:** Changed the weights to `TG-Blue`: **0** and `TG-Green`: **100**. Now 100% of users see **🟩 VERSION 2 (GREEN)**.

| Stage | TG-Blue | TG-Green | What users see |
|---|---|---|---|
| Initial | 100 | 0 | Blue only |
| Canary | 80 | 20 | Mostly Blue, sometimes Green |
| Full cutover | 0 | 100 | Green only |

---

## Key Learnings

- **Advanced VPC networking:** multi-AZ public subnets for a highly available load balancer.
- **EC2 provisioning:** automating web server setup with User Data scripts at boot.
- **Target group decoupling:** isolating each environment in its own target group for granular traffic control.
- **Application Load Balancer:** using listener rules as the central routing mechanism.
- **Canary deployments:** shifting precise percentages of live traffic to test a new release safely in production.

## Tips

- Weighted routing is probabilistic, so a few refreshes will not show an exact 80/20 split. Refresh many times.
- Browsers may cache pages or reuse connections. Use a hard refresh (`Ctrl+Shift+R`) or an Incognito window to see the split clearly.
- **Rollback is instant:** the Blue server keeps running after cutover, so setting the weights back to Blue 100 / Green 0 reverts the release.

## Possible Improvements

- Restrict the instances' security group so HTTP is allowed only from the ALB's security group, not from `0.0.0.0/0`.
- Use Auto Scaling Groups instead of single instances for each environment.
- Add HTTPS (ACM certificate and a 443 listener).
- Add CloudWatch alarms on 5xx errors and automate the weight shift based on them.

## Cleanup

To avoid unwanted AWS charges, delete the resources when done (in this order):

1. Load Balancer `BlueGreen-ALB`
2. Target Groups `TG-Blue` and `TG-Green`
3. EC2 instances `Blue-Server` and `Green-Server`
4. Security Group `Web-SG`
5. Route Table `BG-RT`, Internet Gateway `BG-IGW` (detach first), subnets, and finally `BG-VPC`

---

## Author

**Wajid Ali Khan**
GitHub: [wajidali99](https://github.com/wajidali99)

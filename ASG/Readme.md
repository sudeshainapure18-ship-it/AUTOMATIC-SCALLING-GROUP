# Auto Scaling Group with Application Load Balancer (AWS)

## Project Title

**Auto Scaling Group with Application Load Balancer using Launch Templates**

---

## Introduction

This project demonstrates how to design and deploy a **highly available and scalable web application architecture** on AWS using **Auto Scaling Groups (ASG)** and an **Application Load Balancer (ALB)**. The setup automatically adjusts the number of EC2 instances based on demand and distributes incoming traffic efficiently.

This project is ideal for **AWS freshers** and showcases real-world cloud infrastructure skills such as load balancing, auto scaling, launch templates, and path-based routing.

---

## Project Objectives

* Achieve **high availability** using multiple Availability Zones
* Automatically **scale EC2 instances** based on demand
* Distribute traffic using an **Application Load Balancer**
* Implement **path-based routing** (Home, Mobile, Laptop)
* Use **Launch Templates** for standardized instance creation

---

## Services Used

* Amazon EC2
* Auto Scaling Group (ASG)
* Application Load Balancer (ALB)
* Target Groups
* Launch Templates
* Amazon VPC (Default VPC)

---

## Architecture Overview

The architecture consists of:

* **Application Load Balancer (Internet-facing)**
* **Multiple Target Groups** for different applications
* **Multiple Auto Scaling Groups**, each linked to a Launch Template
* EC2 instances distributed across **two Availability Zones**

### Traffic Flow:

User → ALB → Listener Rule → Target Group → Auto Scaling Group → EC2 Instance

---

## Architecture Diagram (Conceptual)

![](photos/11.jpeg)

---

## Implementation Steps

### Step 1: Create Launch Templates

Created **three launch templates**:

* `Home-LT`
* `Mobile-LT`
* `Laptop-LT`

Each template includes:

* AMI
* Instance type
* Key pair
* Security group
* User data (Apache installation & sample web page)

![](photos/1.jpeg)
![](photos/2.jpeg)
---

### Step 2: Create Target Groups

Created **three target groups**:

* `Home-TG`
* `Mobile-TG`
* `Laptop-TG`

**Configuration:**

* Target type: Instances
* Protocol: HTTP
* Port: 80
* Health check path: `/`

![](photos/5.jpeg)
---

### Step 3: Create Application Load Balancer

* Load balancer type: **Application Load Balancer**
* Scheme: **Internet-facing**
* IP address type: IPv4
* Listener: HTTP (Port 80)
* Subnets: Public subnets in 2 AZs

![](photos/6.jpeg)
---

### Step 4: Configure Listener Rules (Path-Based Routing)

Created listener rules on ALB:

| Path Pattern | Target Group |
| ------------ | ------------ |
| `/home/*`    | Home-TG      |
| `/mobile/*`  | Mobile-TG    |
| `/laptop/*`  | Laptop-TG    |

This ensures requests are routed to the correct backend service.

![](/photos/7.jpeg)
---

### Step 5: Create Auto Scaling Groups

Created **three Auto Scaling Groups**:

| ASG Name   | Launch Template | Min | Desired | Max |
| ---------- | --------------- | --- | ------- | --- |
| Home-ASG   | Home-LT         | 1   | 2       | 3   |
| Mobile-ASG | Mobile-LT       | 2   | 2       | 2   |
| Laptop-ASG | Laptop-LT       | 1   | 2       | 4   |

* Attached each ASG to its respective **Target Group**
* Enabled **multi-AZ deployment**

![](photos/3.jpeg)

![](photos/4.jpeg)
---

### Step 6: Configure Scaling Policy

* Scaling policy type: **Target tracking**
* Metric: Average CPU Utilization
* Automatic scale-in and scale-out based on load

---

### Step 7: Testing the Application

Used ALB DNS name:
---
* `http://<ALB-DNS>/home/`

![](photos/8.jpeg)
---
* `http://<ALB-DNS>/mobile/`

![](photos/9.jpeg)
---
* `http://<ALB-DNS>/laptop/`

![](photos/10.jpeg)

**Result:**

* Home page loads from Home-ASG
* Mobile page loads from Mobile-ASG
* Laptop page loads from Laptop-ASG

Each page displays its EC2 private IP, confirming load balancing.

---

##  Project Outcome

* Successfully implemented **Auto Scaling with Load Balancer**
* Traffic is evenly distributed across instances
* Instances scale automatically based on demand
* Path-based routing works as expected
* High availability achieved across multiple AZs

---

##  Conclusion

This project demonstrates a **production-ready AWS architecture** using Auto Scaling Groups and an Application Load Balancer. It highlights core AWS concepts such as scalability, fault tolerance, and traffic management. This setup is commonly used in real-world web applications and is a strong addition to an **AWS fresher portfolio**.

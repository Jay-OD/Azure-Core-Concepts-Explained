# Azure-Core-Concepts-Explained
This document summarises the essential Azure concepts I am learning as I prepare for AZ-104 and build hands on cloud experience. It serves as a quick reference and a way to track my understanding as I progress toward junior cloud engineering roles. 

## Core Azure Concepts

### Resource Group (RG)

A logical container that holds related Azure resources.

* Resources must belong to exactly one RG
* RGs help with organisation, lifecycle management, and access control
* Deleting an RG deletes everything inside it

### Subscription

A billing and management boundary.

* All resources incur cost inside a subscription
* RBAC can be applied at the subscription level
* Organisations often use multiple subsciptions for seperation (e.g. Dev, Testing, etc.)

### Tenant

Represents an organisations identity boundary in Microsoft Entra ID.

* Multiple subscriptions
* Users, groups, service principals
* Policies, and security settings

### Virtual Machine (VM)

A cloud hosted server in which you can choose the following:

* OS (Windows/Linux)
* Size (CPU/RAM)
* Storage type
* Networking configuration

Used for workloads that need full OS control.

### Virtual Network (VNet)

A private isolated network in Azure where you can:

* Create subnets
* Control traffic
* Connect VNets together
* Connect on prem networks via VPN

### Subnet

A segment of a VNet used to seperate workloads.

* Web subnet
* App subnet
* Database subnet

### Network Security Group (NSG)

A firewall that filters traffic using rules such as:

* Source
* Destination
* Port
* Protocol
* Allow/Deny

### Public IP

Allows internet access to a resource and is used for:

* VMs
* Load balancers
* Application gateways

### Private IP

Internal only communication inside a VNet.

## Identity and Access

### Role Based Access Control (RBAC)

Controls access to Azure resources and can be applied at:

* Management group
* Subscription
* Resource group
* Resource

### Managed Identity

An identity automatically created for a resource.

* No passwords or secrets
* Used to authenticate Azure services securely
* Works with VMs, Functions, App Services, etc.

### Service Principal

An identity used by applications or automation tools.

* CI/CD pipelines
* Terrafrom
* Automation scripts

## Storage Basics

### Storage Account

A container for Azure storage services.

* Blob Storage
* File Shares
* Queues
* Tables

### Blob Storage

Object storage for:

* Files
* Logs
* Backups
* Application data

### Storage Tiers

* Hot - frequent access, highest cost
* Cool - infrequent access
* Archive - long term storage, very cheap but slow retrieval

### Redundancy options

* LRS - local redundancy
* ZRS - zone redundancy
* GRS - geo redundancy
* GZRS - zone and geo redundancy

## Compute Basics

### App Service

A managed platform for hosting web apps.

* No server managment
* Auto scaling
* Built in monitoring

### Functions

Serverless compute that runs code only when triggered.

* Automation
* Event driven tasks
* Lightweight APIs

### VM Scale Sets

Automatically scale VM instances based on:

* CPU
* Memory
* Custom metrics

## Networking Basics

### Load Balancer

Distributes traffic across VMs at Layer 4 that can be used for:

* High availability
* Scaling workloads

### Application Gateway

Layer 7 load balancer with:

* SSL termination
* URL routing
* Web Application Firewall (WAF)

### VPN Gateway

Connects on prem networks to Azure securely and supports:

* Site to site VPN
* Point to site VPN

## Monitoring and Management

### Azure Monitor

Collects metrics and logs from Azure resources

### Log Analytics Workspace

Stores logs for querying using Kusto Query Language (KQL) and is used for:

* Diagnostics
* Security analysis
* Performance monitoring

### Alerts

Trigger notifications when:

* Metrics exceed thresholds
* Logs match conditions
* Resources become unhealthy

## Cost Managment Basics

### Reserved Instances

Save money by commiting to 1-3 years of VM usage.

### Spot VMs

Very cheap compute that can be evicted at anytime which can be good for:

* Batch jobs
* Dev/test workloads

### Budgets

Set spending limits and recieve alerts when approaching them.

### Tags

Metadata used for:

* Cost tracking
* Automation
* Organisation

## Purpose of This Document

I created this guide to reinforce my understanding of Azure fundamentals while prepering for the AZ-104. It also demonstrates my ongoing learning and commitment to developing practical cloud skills.

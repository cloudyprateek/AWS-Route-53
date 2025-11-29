# AWS Route 53 
---

##  What is Amazon Route 53?

Amazon Route 53 is AWS’s highly available and scalable **DNS (Domain Name System)** service. It helps you:

* Register domain names
* Host DNS records
* Route traffic globally
* Perform health checks

DNS works like the **phonebook of the internet** — it converts domain names into IP addresses.

---

#  Domain Name System (DNS) — Simple Explanation

A domain name (example.com) is easy for humans, but machines use IP addresses.
DNS converts:

```
example.com  →  192.168.x.x
```

### Components of a Domain:

* **SLD (Second Level Domain)** → “example” in example.com
* **TLD (Top Level Domain)** → .com / .org / .net
* **Subdomain** → blog.example.com, api.example.com

---

#  How DNS Works (Step-by-Step)

1. User enters domain ([www.example.com](http://www.example.com))
2. Device sends request to DNS Resolver
3. Resolver checks cache
4. If not found → asks Root Server
5. Root server points to TLD server
6. TLD server points to Authoritative server
7. Authoritative server returns correct IP
8. Resolver returns IP to user
9. Browser connects to the server

---

#  Hosted Zones

A **Hosted Zone** is a container for DNS records for your domain.

## Types of Hosted Zones:

### 1️ Public Hosted Zone

* For internet-facing domains
* Example: example.com → EC2 instance

### 2️ Private Hosted Zone

* Used inside a VPC
* Example: db.internal → RDS private endpoint

---

#  DNS Record Types (Easy Explanation)

### 1. **A Record**

Maps domain → IPv4 address

### 2. **AAAA Record**

Maps domain → IPv6 address

### 3. **CNAME Record**

Maps a subdomain to another domain name.

Example:

```
www.example.com → example.com
```

### 4. **NS Record**

Defines which nameservers control your domain.

### 5. **MX Record**

Routes email (Gmail, Outlook, etc.)

---

#  Routing Policies in Route 53

| Policy                | Meaning                                                |
| --------------------- | ------------------------------------------------------ |
| **Simple**            | One record → One resource                              |
| **Weighted**          | Split traffic based on percentage                      |
| **Latency**           | Sends user to nearest/fastest region                   |
| **Failover**          | Active–Passive setup for DR                            |
| **Geolocation**       | Route users based on country/region                    |
| **Geoproximity**      | Route based on resource location with traffic shifting |
| **Multivalue Answer** | Returns multiple healthy IPs                           |

---

#  Route 53 Setup (GUI Steps)

Below are the steps I personally follow to set up Route 53 in AWS.

---

##  Step 1: Register / Use a Domain

You can:

* Buy a domain from Route 53 **OR**
* Use domain purchased from third-party (GoDaddy/Namecheap)

---

##  Step 2: Create a Public Hosted Zone

1. Open **Route 53 Console**
2. Click **Hosted Zones → Create Hosted Zone**
3. Enter domain name
4. Choose **Public Hosted Zone**
5. Create

Hosted zone automatically generates **NS** and **SOA** records.

---

##  Step 3: Add DNS Records

###  To point domain → EC2

Create an **A Record**:

* Name: @ (root domain)
* Type: A
* Value: EC2 Public IP / Load Balancer DNS

###  To point www → main domain

Use **CNAME**:

```
www → example.com
```

###  To point domain → S3 static website

* Type: A
* Alias: Yes
* Target: S3 website endpoint

---

##  Step 4: Update Nameservers (If Using External Domain Provider)

If domain is from GoDaddy or Namecheap:

1. Copy NS records from Route 53
2. Open GoDaddy DNS settings
3. Replace existing nameservers
4. Save

After propagation (5–30 minutes), your domain will connect to Route 53.

---

##  Step 5: Test Setup

Use terminal:

```
ping example.com
nslookup example.com
```

If it resolves to your IP or Load Balancer → working properly.

---


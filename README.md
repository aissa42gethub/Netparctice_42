
## 📋 Repository Overview

**netpractice_42** is a networking fundamentals project from the 42 School curriculum. It provides hands-on experience with **TCP/IP networking concepts**, focusing on IP addressing, subnetting, routing, and network configuration through a series of progressively challenging scenarios.

---

## ✨ Features

* 10 progressively challenging networking exercises
* Practical understanding of TCP/IP fundamentals
* Hands-on subnetting and CIDR practice
* Routing and gateway configuration scenarios
* Real-world network problem-solving approach
* Visual and logical network architecture exercises

---

## 🎯 Project Objective

* Understand how IP networking works in real scenarios
* Master subnetting and network segmentation
* Learn routing logic and packet forwarding
* Configure valid network topologies
* Develop problem-solving skills in networking

---

---
## 📊 Diagram

![Project Diagram](diagrams/diagram1.png)

---

## 🧠 Concepts Covered

### 🔹 IP Addressing (IPv4)

* 32-bit addressing system used to identify devices
* Represented in dotted decimal format

Example:

```
192.168.1.1
```

---

### 🔹 Subnet Masks

* Define network vs host portions of an IP address

Formats:

* Dotted decimal:

```
255.255.255.0
```

* CIDR notation:

```
/24
```

---

### 🔹 Subnetting & CIDR

* Divides large networks into smaller subnets
* Optimizes IP usage and improves organization
* Determines available hosts per network

---

### 🔹 Routing & Gateway Configuration

* Determines how packets move between networks

Key concepts:

* Default route:

```
0.0.0.0/0
```

* Static routing: manually defined paths
* Gateway: exit point to other networks

---

### 🔹 Network Interfaces

Each interface is defined by:

* IP address
* Subnet mask
* MAC address

---

## 🗂️ Project Structure

```id="netpractice_struct_01"
netpractice_42/
├── level01/
├── level02/
├── level03/
├── level04/
├── level05/
├── level06/
├── level07/
├── level08/
├── level09/
├── level10/
└── README.md
```

---

## 🧩 Levels Overview

### 🔹 Level 1: Basic IP Assignment

* **Concepts**: IP addressing fundamentals
* **Task**: Assign valid IPs to interfaces
* **Goal**: Ensure correct network matching

Example:

```json id="netpractice_lvl1_01"
{
  "ifs": {
    "A1": { "ip": "104.96.23.13" },
    "D1": { "ip": "211.191.234.76" }
  }
}
```

---

### 🔹 Higher Levels (2 → 10)

As levels progress, complexity increases:

* Subnet validation
* Multi-network communication
* Routing table configuration
* Gateway setup
* Advanced subnetting scenarios

---

## ⚙️ How It Works

Each level presents:

* A network diagram
* Misconfigured or incomplete setup
* A goal: ensure all devices can communicate correctly

You must:

1. Analyze network topology
2. Assign correct IP/subnet values
3. Configure routing if needed
4. Validate connectivity

---

## 🧪 Example Workflow

1. Identify network ranges
2. Check subnet compatibility
3. Assign valid IP addresses
4. Configure gateway routes
5. Verify connectivity

---

## ⚠️ Common Mistakes

| Issue          | Description                 |
| -------------- | --------------------------- |
| Wrong subnet   | Devices cannot communicate  |
| Duplicate IP   | Network conflict            |
| Missing route  | No path to destination      |
| Incorrect mask | Misinterpreted network size |

---

## 🧠 Concepts Demonstrated

* IP addressing and subnetting
* CIDR notation and network calculation
* Routing logic and gateways
* Network segmentation
* Problem-solving in network design

---

## 🔧 Requirements

* Basic understanding of networking concepts
* No programming required
* Logical reasoning and problem-solving skills

---

## 👤 Author

Developed by **aaissa** as part of the 42 School curriculum.

---

# SDN Firewall using Ryu and Mininet

## 📌 Project Description
This project implements a Software Defined Networking (SDN) firewall using the Ryu controller and Mininet. The controller dynamically manages network traffic by applying rules that allow or block communication between hosts.

## 🎯 Problem Statement
Traditional networks lack flexibility in controlling traffic dynamically. This project demonstrates how SDN can be used to centrally control and filter network traffic using software-defined rules.

## 🧠 Objective
To design and implement a network where:
- The controller makes forwarding decisions
- Specific communication between hosts can be blocked
- Flow rules are dynamically installed in the switch

## 🛠️ Tools Used
- Mininet
- Ryu Controller
- Python
- OpenFlow Protocol

## 🌐 Network Topology
- 1 Switch (s1)
- 3 Hosts (h1, h2, h3)

## ⚙️ How It Works
- The switch sends unknown packets to the controller
- The controller learns MAC addresses (learning switch)
- A firewall rule is applied:
  - Traffic between h1 and h3 is blocked
- The controller installs flow rules:
  - Forward (allowed traffic)
  - Drop (blocked traffic)

## ⚙️ How to Run

### 1. Start Controller

source ryu-env310/bin/activate
ryu-manager learning_switch.py


### 2. Start Mininet

sudo mn --topo single,3 --mac --controller remote,ip=127.0.0.1,port=6653


## 🔥 Functionality

- h1 ↔ h2 → Allowed ✅  
- h2 ↔ h3 → Allowed ✅  
- h1 ↔ h3 → Blocked ❌  

## 🧪 Test Results

### 🔹 pingall Output
![pingall](screenshots/pingall.png)

### 🔹 Blocked Traffic (h1 → h3)
![blocked](screenshots/block.png)

### 🔹 Allowed Traffic (h1 → h2)
![allowed](screenshots/allow.png)

## 📊 Conclusion
This project demonstrates how SDN enables centralized control over the network. By using a controller, we can dynamically manage traffic and implement firewall rules efficiently.

## 🚀 Future Improvements
- IP-based firewall rules
- Dynamic rule configuration
- Web-based dashboard for control

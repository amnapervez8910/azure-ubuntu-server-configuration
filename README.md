# ☁️ Azure Ubuntu Server Configuration

A cloud-based operating system project developed using **Microsoft Azure** and **Ubuntu Linux**.
This project demonstrates the deployment and configuration of Linux virtual machines along with multiple server services in a cloud environment.

The project includes secure remote access using SSH and the setup of essential networking and server management services such as FTP, Web Server, DNS, DHCP, and Proxy Server.

---

## ✨ Project Objectives

* Deploy Ubuntu Linux virtual machines on Microsoft Azure
* Understand cloud-based operating system management
* Configure Linux server services
* Establish secure communication using SSH
* Test networking and server functionality between virtual machines

---

## 🛠 Technologies Used

| Component        | Technology      |
| ---------------- | --------------- |
| Cloud Platform   | Microsoft Azure |
| Operating System | Ubuntu Linux    |
| Remote Access    | SSH             |
| Web Server       | Apache2         |
| FTP Server       | vsftpd          |
| DNS Server       | Bind9           |
| DHCP Server      | isc-dhcp-server |
| Proxy Server     | Squid           |

---

## 🖥 Virtual Machine Setup

Two Ubuntu virtual machines were created on Microsoft Azure:

| Machine | Role           |
| ------- | -------------- |
| Ubuntu1 | Server Machine |
| Ubuntu2 | Client Machine |

Both virtual machines were connected within the same virtual network for internal communication and testing.

---

## 🔐 SSH Configuration

Secure Shell (SSH) was used to remotely access the Ubuntu virtual machines from Windows PowerShell.

Example:

```bash id="fjlwmx"
ssh -i "ubuntu1_key.pem" username@server-ip
```

---

## 🌐 Network Connectivity Testing

Connectivity between virtual machines was verified using the `ping` command through private IP addresses.

Successful responses confirmed proper network communication between client and server systems.

---

## ⚙️ Configured Server Services

### 📁 FTP Server (vsftpd)

Used for file transfer between client and server machines.

Installation:

```bash id="i9fqpg"
sudo apt update
sudo apt install vsftpd -y
```

---

### 🌍 Web Server (Apache2)

Used to host web pages over HTTP protocol.

Installation:

```bash id="x5lmcb"
sudo apt install apache2 -y
```

---

### 🌐 DNS Server (Bind9)

Used for domain name resolution.

Installation:

```bash id="pn4n4l"
sudo apt install bind9 -y
```

---

### 📡 DHCP Server

Used for automatic IP address assignment.

Installation:

```bash id="8b0f0h"
sudo apt install isc-dhcp-server -y
```

---

### 🔒 Proxy Server (Squid)

Used for monitoring and controlling internet access.

Installation:

```bash id="5m7c5w"
sudo apt install squid -y
```

---

## 📄 Project Report

The complete project documentation and implementation details are included in:

```text id="wqsv5t"
project_report.pdf
```

---

## 📁 Repository Structure

```text id="k5fl6i"
azure-ubuntu-server-configuration/
├── README.md
└── project_report.pdf
```

---

## ✅ Conclusion

This project successfully demonstrates the deployment of Ubuntu Linux virtual machines on Microsoft Azure and the configuration of multiple server services within a cloud environment.

The implementation provided practical experience in:

* Cloud computing
* Linux server management
* Networking
* SSH communication
* Service configuration and testing

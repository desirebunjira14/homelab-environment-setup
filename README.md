# homelab-environment-setup

VirtualBox installation, virtual machine creation, operating system deployment, network configuration and connectivity testing (DC01 + PC01 + UB01).

# 🖥️ Homelab Phase 1 – Virtualization & Environment Setup

**Role alignment:** IT Support Specialist | Junior Systems Administrator | IT Service Desk Engineer | Helpdesk Technician

**Objective:** Build a foundational virtualized IT infrastructure using Windows Server, Windows 11 and Ubuntu Server to develop practical skills in virtualization, operating system deployment, networking, system administration and network diagnostics.

---

## 📦 What I Built

A virtual IT environment representing a small business infrastructure consisting of a Windows Server, a Windows 11 employee workstation and a Linux server.

| VM Name | Operating System | vCPU | RAM | Storage | Network |
|---------|------------------|------|-----|---------|---------|
| DC01 | Windows Server 2025 | 2 | 4GB | 60GB Dynamic | NAT Network |
| PC01 | Windows 11 | 2 | 4GB | 64GB+ Dynamic | NAT Network |
| UB01 | Ubuntu Server 24.04 LTS | 2 | 2GB | 25GB Dynamic | NAT Network |

- **Virtualization platform:** Oracle VirtualBox
- **Virtual network:** LAB
- **Network type:** NAT Network
- **IP addressing:** Static IPv4
- **DHCP:** Disabled

### Virtual Machine Environment

![Virtual Machine Environment](screenshots/virtual-machine-environment.png)

*VirtualBox environment containing the three virtual machines used in this homelab.*

---

## 🌐 Network Architecture

A dedicated NAT Network named LAB was configured to enable communication between virtual machines while providing outbound internet access.

```mermaid
graph TD
    A[Internet] --> B["VirtualBox NAT Gateway<br/>192.168.10.1"]
    B --> C["LAB Network<br/>192.168.10.0/24"]
    C --> D["DC01<br/>Windows Server<br/>192.168.10.10"]
    C --> E["PC01<br/>Windows 11<br/>192.168.10.30"]
    C --> F["UB01<br/>Ubuntu Server<br/>192.168.10.20"]
```

### IP Addressing Scheme

| Device | IP Address | Subnet Mask | Default Gateway | DNS |
|--------|------------|-------------|-----------------|-----|
| DC01 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 | 1.1.1.1 |
| PC01 | 192.168.10.30 | 255.255.255.0 | 192.168.10.1 | 1.1.1.1 |
| UB01 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 | 1.1.1.1 |

DHCP was disabled to allow manual configuration of static IP addresses and prepare the environment for future Windows Server DHCP deployment.

---

## 🎯 Skills Learned & Applied

### 1. Virtualization & Hypervisor Management

- Created and configured three virtual machines using Oracle VirtualBox.
- Allocated virtual CPUs, RAM and storage.
- Configured virtual network adapters.
- Developed an understanding of NAT and NAT Network configurations.
- Used dynamically allocated virtual disks to manage physical storage efficiently.

#### Virtual Machine Resource Allocation

![VM Resource Allocation](screenshots/vm-resource-allocation.png)

*Virtual machine hardware resource allocation within Oracle VirtualBox.*

---

### 2. Operating System Deployment

Performed clean installations of Windows Server, Windows 11 and Ubuntu Server using ISO installation media.

#### Windows Server 2025 – DC01

- Installed Windows Server with Desktop Experience.
- Configured the server hostname.
- Developed familiarity with Windows Server administration.
- Prepared the server for future Active Directory deployment.

![Windows Server DC01](screenshots/windows-server-dc01.png)

*Windows Server virtual machine deployed as DC01.*

#### Windows Server Manager

Explored Server Manager as a centralized interface for managing server configuration, roles, features and system information.

![Server Manager](screenshots/server-manager.png)

*Windows Server Manager administration interface.*

#### Windows 11 – PC01

- Installed Windows 11 as an employee workstation.
- Configured the workstation hostname.
- Prepared the workstation for future Active Directory domain integration.

![Windows 11 PC01](screenshots/windows-11-pc01.png)

*Windows 11 workstation deployed as PC01.*

#### Ubuntu Server – UB01

- Installed Ubuntu Server 24.04 LTS.
- Configured the Linux server hostname and local user account.
- Developed familiarity with Linux command-line administration.

![Ubuntu Server UB01](screenshots/ubuntu-server-ub01.png)

*Ubuntu Server command-line environment.*

---

### 3. Hardware Resource Planning

- Allocated CPU, memory and storage based on operating system requirements.
- Used dynamically allocated virtual disks to optimize storage utilization.
- Developed an understanding of balancing virtual machine performance with available host resources.
- Gained practical experience in virtual hardware configuration.

---

### 4. Windows Network Configuration

Configured static IPv4 addressing on both Windows Server and Windows 11.

This involved manually configuring:

- IP addresses.
- Subnet masks.
- Default gateways.
- DNS servers.

#### Windows Server – Static IP Configuration

Configured DC01 with a static IPv4 address to provide a consistent network identity for future server services.

| Setting | Configuration |
|---------|---------------|
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| Preferred DNS | 1.1.1.1 |

![Windows Server Static IP](screenshots/windows-server-static-ip.png)

*Manual IPv4 configuration on Windows Server DC01.*

#### Windows 11 – Static IP Configuration

Configured PC01 with a unique static IPv4 address within the same subnet.

| Setting | Configuration |
|---------|---------------|
| IP Address | 192.168.10.30 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| Preferred DNS | 1.1.1.1 |

![Windows 11 Static IP](screenshots/windows-11-static-ip.png)

*Manual IPv4 configuration on Windows 11 PC01.*

---

### 5. Linux System Administration & Networking

Configured Ubuntu Server networking using Netplan and YAML configuration files.

Skills developed include:

- Navigating the Linux command-line interface.
- Identifying network interfaces.
- Locating system configuration files.
- Editing configuration files using Nano.
- Configuring static IPv4 addresses.
- Understanding Linux routing tables.
- Validating network configuration changes.

#### Netplan Configuration

The following example represents the Ubuntu Server network addressing scheme.

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.10.20/24]
      routes:
        - to: default
          via: 192.168.10.1
      nameservers:
        addresses: [1.1.1.1]
```

#### Network Configuration Commands

```bash
ip -br link
ls /etc/netplan/
sudo netplan generate
sudo netplan try
ip -br addr
ip route
```

![Linux Network Configuration](screenshots/linux-network-configuration.png)

*Ubuntu Server network configuration using the Linux command-line interface.*

---

### 6. Windows Firewall & PowerShell

Explored Windows Firewall configuration and the use of PowerShell to manage network security rules.

Windows Firewall can block incoming ICMP Echo Requests, preventing a server from responding to ping requests even when its network configuration is correct.

The following PowerShell command creates a dedicated inbound firewall rule to allow ICMPv4 Echo Requests from the lab subnet.

```powershell
New-NetFirewallRule -DisplayName "Lab ICMPv4" `
-Direction Inbound -Protocol ICMPv4 -IcmpType 8 `
-RemoteAddress 192.168.10.0/24 -Action Allow
```

#### Firewall Rule Verification

```powershell
Get-NetFirewallRule -DisplayName "Lab ICMPv4"
```

To inspect the IP address restrictions associated with the firewall rule:

```powershell
Get-NetFirewallRule -DisplayName "Lab ICMPv4" | Get-NetFirewallAddressFilter
```

This approach permits connectivity testing without disabling Windows Firewall.

Key concepts covered:

- Inbound and outbound firewall rules.
- ICMP Echo Requests.
- IP-based access restrictions.
- PowerShell administration.
- Principle of least privilege.

---

### 7. Network Diagnostics & Connectivity Testing

Performed network connectivity testing to assess communication between the Windows 11 workstation and Windows Server.

#### PC01 to DC01 Connectivity Test

| Parameter | Configuration |
|-----------|---------------|
| Source Device | PC01 |
| Source IP Address | 192.168.10.30 |
| Destination Device | DC01 |
| Destination IP Address | 192.168.10.10 |
| Protocol | ICMPv4 |
| Diagnostic Tool | Ping |

The following command was executed on PC01:

```cmd
ping 192.168.10.10
```

The purpose of this test was to verify basic IP connectivity between the Windows 11 workstation and Windows Server across the LAB NAT Network.

![PC01 to DC01 Connectivity Test](screenshots/pc01-connectivity-test.png)

*Network connectivity test performed from Windows 11 PC01 to Windows Server DC01 using the ping command.*

This test provides practical experience in:

- Testing communication between network devices.
- Understanding ICMP Echo Requests and Echo Replies.
- Assessing the effectiveness of static IP configuration.
- Understanding the impact of firewall rules on network communication.
- Interpreting packet transmission and packet loss statistics.

#### Additional Windows Network Diagnostic Commands

```cmd
hostname
ipconfig /all
ping 192.168.10.1
ping 192.168.10.20
nslookup www.microsoft.com
```

#### PowerShell TCP Connectivity Testing

```powershell
Test-NetConnection www.microsoft.com -Port 443
```

#### Linux Network Diagnostic Commands

```bash
hostname
ip -br addr
ip route
ping -c 4 192.168.10.10
getent hosts www.microsoft.com
```

These diagnostic tools can be used to verify:

- Device hostnames.
- IP address configuration.
- Gateway accessibility.
- Communication between virtual machines.
- DNS resolution.
- TCP connectivity.

A successful ping confirms basic IP connectivity but does not necessarily confirm that application-level services such as DNS, Active Directory or HTTPS are functioning correctly.

---

## ⚠️ Key Challenges & Workarounds

### 1. Locating the Ubuntu Netplan Configuration File

**Challenge:** The configuration filename differed from the example provided in the installation guide.

**Workaround:** Used the following command to identify the existing configuration file.

```bash
ls /etc/netplan/
```

**Lesson learned:** Configuration filenames can differ depending on the operating system version and installation method. Existing files should be identified before attempting to modify them.

---

### 2. Identifying Linux Network Interfaces

**Challenge:** Understanding which network interface needed to be configured with a static IP address.

**Workaround:** Used the following command to identify available network interfaces.

```bash
ip -br link
```

**Lesson learned:** Network interface names should always be verified before making configuration changes.

---

### 3. Understanding YAML Configuration

**Challenge:** Understanding the indentation and structure required by Netplan configuration files.

**Workaround:** Used consistent spacing and validated the configuration before applying changes.

```bash
sudo netplan generate
sudo netplan try
```

**Lesson learned:** YAML is indentation-sensitive. Incorrect formatting can prevent network configurations from being applied correctly.

---

### 4. Windows Firewall and ICMP Communication

**Challenge:** Understanding how Windows Firewall can affect communication between devices during network connectivity tests.

**Approach:** Explored the use of a dedicated inbound ICMPv4 firewall rule restricted to the lab subnet.

**Verification:** Performed a ping test from PC01 to DC01 to assess network connectivity.

**Lesson learned:** A failed ping does not necessarily mean that two devices are disconnected. Firewall restrictions must also be considered during network diagnostics.

---

## 🛠️ Technologies & Tools Used

| Technology | Application |
|------------|-------------|
| Oracle VirtualBox | Virtualization and VM management |
| Windows Server 2025 | Server administration |
| Windows 11 | Workstation administration |
| Ubuntu Server 24.04 LTS | Linux administration |
| PowerShell | Windows command-line administration |
| Command Prompt | Windows network diagnostics |
| Bash | Linux command-line administration |
| Netplan | Linux network configuration |
| Nano | Configuration file editing |
| YAML | Network configuration syntax |
| TCP/IP | Network communication |
| IPv4 | Network addressing |
| DNS | Domain name resolution |
| ICMP | Network connectivity testing |
| Windows Defender Firewall | Network security |

---

## 📚 Key Takeaways

- Virtualization enables multiple operating systems to run on a single physical computer.
- Correct IP addressing is essential for communication between network devices.
- NAT Network allows virtual machines to communicate while maintaining outbound internet access.
- Windows and Linux use different tools to configure and manage network settings.
- Firewall rules can influence network connectivity testing.
- Ping is a fundamental tool for testing basic IP connectivity.
- Network diagnostics require a structured and systematic approach.
- Technical documentation is an important part of IT infrastructure management.

---

## 🚀 Next Phase – Active Directory & Domain Services

The next phase of this homelab will focus on:

- Installing Active Directory Domain Services.
- Promoting DC01 to a Domain Controller.
- Creating an Active Directory domain.
- Configuring DNS and DHCP services.
- Joining PC01 to the domain.
- Creating users and security groups.
- Creating Organizational Units.
- Implementing Group Policy.

---

## 👨‍💻 Author

**Desire Bunjira**

Aspiring IT Support & Infrastructure Professional

### Certifications

- CompTIA A+
- CompTIA Network+

### Education

- MSc Engineering Project Management
- BSc Fuels and Energy Engineering

This project forms part of my practical IT portfolio, demonstrating the application of networking, virtualization, network diagnostics and system administration concepts in a simulated business environment.

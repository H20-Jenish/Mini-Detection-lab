# 🛡️ Mini-Detection Lab

## 📖 Overview
This virtual environment is a purpose-built for simulating cyberattacks, monitoring network traffic, and practicing Digital Forensics and Incident Response (DFIR). The lab utilizes a **pfSense** firewall to segment the network into distinct security zones, mirroring a real-world enterprise architecture.

## 🏗️ Network Architecture
The lab is centered around a **pfSense** router/firewall, which manages traffic between five distinct segments:

| Zone           | Description                       | Key Assets                                                              |
| :------------- | :-------------------------------- | :---------------------------------------------------------------------- |
| WAN                      | External network (Internet)       | Kali Linux (Attacker)                                    |
| FIREWALL    | Network perimeter & segmentation  | [pfSense](FW/README.md)                                                  |
| ADMIN_ZONE  | Management & Administrative tasks | [AD-WRK-01](AD_Zone/AD-WRK-01/README.md), [AD-SRV](AD_Zone/AD-SRV/README.md)          |
| DMZ_ZONE  | Public-facing services            | [IIS Server](DMZ_Zone/IIS-SRV/README.md), [VLPE](DMZ_Zone/VLPE-SRV/README.md), [Keycloak](DMZ_Zone/Keycloak-SRV/README.md) |
| SOC_ZONE   | Security monitoring tools  | [Wazuh](SOC_Zone/README.md)                     |

---

## 💻 Component Breakdown

### 1. The Attacker (Kali Linux)
Located outside the network (connected via NAT), this machine simulates external threats attempting to breach the DMZ or pivot into the internal network.

### 2. AD Management Zone (ADMIN_ZONE)
The administrative backbone of the lab, responsible for user management, domain authentication, and infrastructure governance:
- **Windows Server (AD_SRV)**: Active Directory Domain Controller managing users, groups, policies, and authentication.
- **Windows 10 Pro (AD-WRK-01)**: Admin`s workstation for managing the AD infrastructure and deploying configurations.

### 3. The Targets (DMZ_ZONE)
- **Windows IIS Server 2022**: A modern Windows target hosting an ASPX web application. Ideal for testing SQLi, XSS, and web-shell uploads.
- **VLPE (Vulnerable Labs)**: A dedicated host for various vulnerable web applications including DVWA, Mutillidae, WebGoat, bWAPP, Juice-Shop, and Wordpress.

### 4. Keycloak (IAM/SSO Server)
**Deployed in DMZ_ZONE**, Keycloak serves as the Identity and Access Management (IAM) solution, providing Single Sign-On (SSO), multi-factor authentication, and identity federation for the lab environment.
- **Role**: Centralized authentication provider and identity broker.
- **Use Cases**: Testing OAuth 2.0/OIDC flows, SSO implementations, identity provider (IdP) configurations, and authentication bypass techniques.
- **Access**: Web Admin Console and user login pages for testing integrated services.

### 5. The Defense (SOC_ZONE)
- **Wazuh**: Acts as the SIEM/XDR, collecting logs and monitoring host integrity across all zones using open-source Wazuh Agent with centralized management via web portal.

---

## 🔐 Access & Configuration Summary

### Gateway & Core Services
- **pfSense**: `192.168.139.135` (WAN-IP)
  - *Web Portal*: `10443`
  - *SSH*: `1022` (Key-based auth from AD_WRK)
- **AD-SRV**: `192.168.20.11`
  - *SSH*: `2020` (Key-based) | *RPC*: `135` | *SMB*: `445` | *LDAP*: `389/636` | *DNS*: `53`
- **AD-WRK-01**: `192.168.20.25`
  - *Admin computer for management*
### DMZ Services
- **IIS-SRV**: `192.168.50.11`
  - *SSH*: `2220` (Key-based) | *FTP*: `21` | *HTTP/S*: `80/443` (`banking.rudrait.arc`)
- **VLPE (Labs)**: `192.168.50.101`
  - *SSH*: `2121` (Key-based)
  - *Vulnerable Apps*: DVWA (`1335`), Mutillidae (`1336`), WebGoat (`1337`), bWAPP (`8080`), Juice-Shop (`3000`), Ninjas AppSec (`8899`), Wordpress (`8800`)
- **Keycloak**: `192.168.50.51`
  - *SSH*: `2222` (Key-based) | *Admin Console*: `443`

### SOC
- **wazuh-siem**: `192.168.130.11`
  - *SSH*: `2022` (Key-based) | *Wazuh Web Portal*: `443` | *Wazuh Ports*: `1514/1515/1517`

### Network Layout
![Layout](Labs_layout.svg)


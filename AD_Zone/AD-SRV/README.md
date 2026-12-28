# AD-SRV — Active Directory Domain Controller 🖥️ 

The **Active Directory Domain Controller (`AD-SRV`)** is used to manage identity, authentication, and internal name resolution across the `rudrait.arc` lab network. Below are screenshots captured from the Windows Server management consoles, showcasing the actual domain structure, DNS records, Group and RADIUS/NPS policies in place for centralized access management.

---

## 🌐 Network Architecture & Lab Layout

`AD-SRV` resides in `AD_ZONE` (`VMnet2`) and is segmented from the `DMZ_ZONE` and `SOC_ZONE` by the **pfSense** firewall.

| Zone / Segment | vSwitch | Subnet / Gateway | Hosts |
| :--- | :--- | :--- | :--- |
| **WAN** | NAT | External / Lab WAN | Kali Linux (external tester) |
| **AD_ZONE** | `VMnet2` | `192.168.20.0/24` (`192.168.20.1`) | `AD_SRV` (`192.168.20.11`), `AD-WRK-01` (`192.168.20.25`) |
| **DMZ_ZONE** | `VMnet3` | `192.168.50.0/24` | `IIS Server` (`192.168.50.11`), `Keycloak Server` (`192.168.50.51`), `VLPE Server` (`192.168.50.101`) |
| **SOC_ZONE** | `VMnet5` | `192.168.130.0/24` | `SOC-WZH` (`192.168.130.11`) |

### Internal vs. External Routing Note
* **Internal Clients (`AD_ZONE` → `DMZ_ZONE`):** Because the internal DNS records in `rudrait.arc` point directly to the backend IP addresses (`192.168.50.11` for IIS and `192.168.50.101` for VLPE), internal workstations bypass HAProxy and connect directly to the servers through pfSense firewall rules.
* **External Clients (`WAN` → `DMZ_ZONE`):** External traffic (e.g., Kali Linux) routes through the **pfSense HAProxy** reverse proxy to reach the web applications hosted on the IIS and VLPE servers.

---

## 🔧 Service Details

### Running Services on AD-SRV

| Service | Port | Purpose |
| :--- | :--- | :--- |
| **Active Directory Domain Services** | `389 (LDAP)` / `636 (LDAPS)` | Directory authentication and user/group queries |
| **RPC Endpoint Mapper** | `135` | Enables communication between AD and clients |
| **SMB/File Sharing** | `445` | Allows domain members to access shared resources |
| **RADIUS / NPS** | `1812` / `1813` (UDP) | Centralized authentication and accounting for pfSense |
| **SSH** | `2020` | Secure remote management (key-based auth only) |

### System Role
`AD-SRV` is the **Single Point of Truth** for identity in the lab. It handles:
* **User Authentication** — All domain-joined machines validate credentials against this server.
* **Group Policy Enforcement** — Configuration profiles and security policies are pushed from here.
* **DNS Resolution** — Active Directory-Integrated DNS helps machines locate domain and lab resources.
* **Computer Account Management** — Tracks which machines are joined to the domain.

### Access Information
* **IP Address:** `192.168.20.11` (`AD_ZONE` / `VMnet2`)
* **Domain:** `rudrait.arc`

---

## 👤 Promoting an AD User in `rudrait.arc`

Use least privilege for day-to-day lab work; reserve **Domain Admins** for accounts you intentionally want to test as high-value targets.

### Option A: GUI (Active Directory Users and Computers)
1. Sign in to `AD-SRV` (`RUDRAIT\Administrator` or a delegated admin account).
2. Open **Server Manager** > **Tools** > **Active Directory Users and Computers** (`dsa.msc`).
3. Expand **`rudrait.arc`** and locate the target user (or create one under the appropriate OU).
4. Right-click the user > **Properties** > **Member Of** tab.
5. Click **Add...**, enter the target group (e.g., `Domain Admins` or a custom delegated group), click **Check Names**, and click **OK**.
6. Click **Apply** > **OK**.
7. **Verify:** On a domain client (`AD-WRK-01`) or elevated session, run `whoami /groups` (or `net user <username> /domain`) to confirm the new group membership appears.

### Option B: PowerShell (on `AD-SRV`)
```powershell
# Verify the user and current group memberships
Get-ADUser -Identity <username> -Properties MemberOf

# Promote to Domain Admins (or replace with a delegated admin group)
Add-ADGroupMember -Identity "Domain Admins" -Members <username>

# Verify promotion
(Get-ADUser -Identity <username> -Properties MemberOf).MemberOf
```
### Domain Controller Overview
![Domain Controller Overview](Images/Image1.png)

This screenshot captures the `AD-SRV` system showing the Active Directory setup, domain structure, organizational units (OUs), and the overall state of directory services running on this Windows Server.

---

## 🌐 Internal DNS Configuration (`rudrait.arc`)

The following static **Host (A)** records are configured in **DNS Manager** (`dnsmgmt.msc`) under **Forward Lookup Zones** > **`rudrait.arc`** so internal clients resolve lab hostnames directly:

| Hostname (FQDN) | Record Name | Type | Target IP | Timestamp / Type | Notes / Backend Server |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `rudrait.arc` | `(same as parent folder)` | `Host (A)` | `192.168.20.11` | Dynamic | Domain controller root record |
| `ad-srv.rudrait.arc` | `ad-srv` | `Host (A)` | `192.168.20.11` | `static` | `AD_SRV` (`AD_ZONE`) |
| `AD-WRK-01.rudrait.arc` | `AD-WRK-01` | `Host (A)` | `192.168.20.25` | Dynamic | Domain workstation (`AD_ZONE`) |
| `banking.rudrait.arc` | `banking` | `Host (A)` | `192.168.50.11` | `static` | IIS Server (`DMZ_ZONE`) |
| `bwapp.rudrait.arc` | `bwapp` | `Host (A)` | `192.168.50.101` | `static` | VLPE Server (`DMZ_ZONE`) |
| `dvwa.rudrait.arc` | `dvwa` | `Host (A)` | `192.168.50.101` | `static` | VLPE Server (`DMZ_ZONE`) |
| `fw.rudrait.arc` | `fw` | `Host (A)` | `192.168.20.1` | `static` | pfSense `AD_ZONE` gateway |
| `juiceshop.rudrait.arc` | `juiceshop` | `Host (A)` | `192.168.50.101` | `static` | VLPE Server (`DMZ_ZONE`) |
| `keycloak.rudrait.arc` | `keycloak` | `Host (A)` | `192.168.50.51` | `static` | keycloak Server (`DMZ_ZONE`) |
| `labportal.rudrait.arc` | `labportal` | `Host (A)` | `192.168.50.101` | `static` | VLPE Server (`DMZ_ZONE`) |
| `mutillidae.rudrait.arc` | `mutillidae` | `Host (A)` | `192.168.50.101` | `static` | VLPE Server (`DMZ_ZONE`) |
| `ninjas.rudrait.arc` | `ninjas` | `Host (A)` | `192.168.50.101` | `static` | VLPE Server (`DMZ_ZONE`) |
| `wazuh.rudrait.arc` | `wazuh` | `Host (A)` | `192.168.130.11` | `static` | `SOC-WZH` (`SOC_ZONE`) |
| `webgoat.rudrait.arc` | `webgoat` | `Host (A)` | `192.168.50.101` | `static` | VLPE Server (`DMZ_ZONE`) |
| `wordpress.rudrait.arc` | `wordpress` | `Host (A)` | `192.168.50.101` | `static` | VLPE Server (`DMZ_ZONE`) |

### Steps to Add or Update Records
1. Open **DNS Manager** (`dnsmgmt.msc`) > expand **Forward Lookup Zones** > **`rudrait.arc`**.
2. Right-click **`rudrait.arc`** > **New Host (A or AAAA)...**.
3. Enter the **Name** (without `.rudrait.arc`), enter the **IP address**, and click **Add Host**.
4. **Verify:** On `AD-WRK-01`, run `nslookup banking.rudrait.arc` and `Resolve-DnsName wazuh.rudrait.arc` to confirm proper IP resolution.

### DNS Manager (`rudrait.arc` Forward Lookup Zone)
![DNS Manager Configuration](Images/Image2.png)

This screenshot shows the Active Directory-Integrated DNS records configured under `Forward Lookup Zones > rudrait.arc` on `ad-srv`.

---

## 🛡️ NPS Policy for pfSense RADIUS Authentication

This configures `AD-SRV` as the RADIUS authentication server for pfSense (`AD_Server` -> `192.168.20.11`, **MS-CHAPv2**, UDP `1812`/`1813`, NAS IP `192.168.20.1`).

1. **Install NPS (if not already installed):**
   - Open **Server Manager** > **Add Roles and Features** > select **Network Policy and Access Services** > complete installation.
2. **Register NPS in Active Directory:**
   - Open **NPS** (`nps.msc`), right-click **NPS (Local)** > **Register server in Active Directory** > confirm.
3. **Add pfSense as a RADIUS Client:**
   - Expand **RADIUS Clients and Servers** > right-click **RADIUS Clients** > **New**.
   - **Friendly name:** `pfSense_fw`
   - **Address (IP or DNS):** `192.168.20.1`
   - **Shared secret:** Click on `Generate` a secret and copy it in a notepad which can be used in pfSense's step `Centralized Authentication (RADIUS with AD)`.
4. **Create a Connection Request Policy:**
   - Expand **Policies** > **Connection Request Policies** > **New**.
   - Match RADIUS client IPv4 address `192.168.20.1` and authenticate requests locally (`Authenticate requests on this server`).
5. **Create a Network Policy for pfSense Admins:**
   - Expand **Policies** > **Network Policies** > **New**.
   - **Policy name:** `Access to firewall`
   - **Conditions:** Add **Client IPv4 Address** (`192.168.20.1`) and **User Groups** (select the AD group allowed to log in to pfSense).
   - **Access permission:** `Grant access`.
   - **RADIUS Attributes:** > **Click Add** > **Select Class** > **Strig** > **Enter Group name `analyst`**
6. **Verify:** Test authentication in pfSense (**Diagnostics > Authentication**) using a valid AD account and check **Event Viewer > Applications and Services Logs > Microsoft > Windows > Network Policy and Access Services**.

![NPS Policy Configuration4](Images/Image6.png)
![NPS Policy Configuration1](Images/Image3.png)
![NPS Policy Configuration2](Images/Image4.png)
![NPS Policy Configuration3](Images/Image5.png)


---

## 📋 Group Policy Configuration

This section will update soon.

---

## 🧠 Why It Matters

In a real-world attack scenario, compromising `AD-SRV` gives an attacker complete control over the domain. From here, they can:
* Create new admin accounts for persistent access.
* Modify Group Policies to disable security controls.
* Harvest credentials via Pass-the-Hash or Kerberoasting attacks.
* Move laterally to any domain-joined machine.

This lab uses `AD-SRV` to simulate those exact attack paths and practice detecting and responding to domain controller compromise.
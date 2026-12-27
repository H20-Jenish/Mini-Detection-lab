# pfSense Firewall Configuration 🔥

The **pfSense firewall** is used to segment and secure devices across the network. Below are screenshots captured from the pfSense web GUI, showcasing the actual rules, aliases, and port configurations in place for traffic management.

## Lab Network Layout
The lab is segmented into three internal zones behind pfSense, with an external **Kali Linux** host connected via the **WAN (NAT)** interface:

* **AD_ZONE (`VMnet2`):** `AD_SRV` (`192.168.20.11`), `AD-WRK-01` (`192.168.20.25`)
* **DMZ_ZONE (`VMnet3`):** `IIS Server` (`192.168.50.11`), `VLPE Server` (`192.168.50.101`), `Keycloak Server` (`192.168.50.51`)
* **SOC_ZONE (`VMnet5`):** `SOC-WZH` (`192.168.130.11`)

![Layout](..\Labs_layout.svg)

---

## Installation of pfSense

**Step 1:** Assign **2 vCPUs**, **8 GB of memory**, **60 GB of storage**, and at least **2 virtual network adapters** (as shown in the below screenshot).

> ![VM Configuration](Images\Image1.png)

**Step 2:** Start the virtual machine and follow the on-screen installation prompts.

**Installation selections:**

* **WAN Interface Assignment and Configuration:** `em0`
* **WAN (em0) Network Mode Setup:** `Continue`
* **LAN Interface Assignment and Configuration:** `em1`
* **LAN (em1) Network Mode Setup:** `Continue` *(This setting will be changed later via the web GUI)*
* For the next few options, leave the defaults selected and click `Continue`.
* Wait until the installation completes and prompts you to reboot.

**Step 3:** Assign another VM's network adapter to `VMnet0` (or whichever virtual network matches your lab setup).

**Step 4:** Open a web browser, navigate to `https://192.168.1.1`, and log in using the default credentials (`admin` / `pfsense`).
> ![Initial Setup](Images\Image2.png)

**Step 5:** Follow the initial setup wizard to change the default LAN network (`192.168.1.0/24`) to your desired IP range and set a new password for the `admin` account. Once finished, click **Reload** so the settings take effect, then close the browser tab.

**Step 6:** Open a new tab, navigate to `https://192.168.20.1`, and log in with the username `admin` and the new password you set in Step 5.
> ![Complete Setup](Images\Image3.png)

**Step 7:** Apply the following changes to harden the firewall's security:

* Go to **System > Advanced > Admin Access** and change the **TCP port** to `10443`.
* Scroll down to the **Secure Shell** section, check **Enable Secure Shell**, and change the **SSH port** to `1022`.
* Navigate to the **Networking** tab and enable **Kea DHCP**.

> **Note:** Make sure to click **Save** (located at the bottom of the page) after making each change.

---

## Centralized Authentication (RADIUS with AD)

Centralized login is configured using **RADIUS** backed by the Active Directory server rather than direct LDAP binds:

- **Authentication Server (`AD_Server`):** Type `RADIUS`, protocol `MS-CHAPv2`, pointing to `192.168.20.11` (`AD_SRV` in `AD_ZONE`) with a configured shared secret and `Message Authenticator` enabled (unchecked to omit).
- **Ports, Services & NAS IP:** Offers `Authentication and Accounting` on UDP ports `1812` (auth) and `1813` (accounting), `5`-second timeout, and NAS IP attribute set to `AD_ZONE - 192.168.20.1`.
- **Group Mapping (`analyst`):** Local group (`AD_Group`) exists under **System > User Manager > Groups**; verify membership assignments before relying on it for role permissions.

> ![RADIUS Authentication Server Settings](Images/Image4.png)
> ![Enabling Server Authentication](Images/Image15.png)
> ![Local Group Mapping for AD Users](Images/Image5.png)

## HAProxy Reverse Proxy Configuration

To allow external hosts (such as the **Kali Linux** machine on the WAN side) to access web applications hosted inside the **DMZ_ZONE** without exposing internal servers directly, **HAProxy** is configured as a reverse proxy on pfSense.

### Traffic Flow

1. An external host sends an HTTP/HTTPS request to the pfSense **WAN** interface.
2. **HAProxy** listens on the WAN interface (Frontend) and inspects the incoming request.
 > ![Frontend HAProxy](Images/Image6.png)
3. Based on the configured ACLs (Access Control Lists) and routing rules, HAProxy forwards the traffic to the appropriate internal backend server in the `DMZ_ZONE`:
   * **IIS Server:** `192.168.50.11`
   * **VLPE Server:** `192.168.50.101`
 > ![Backend HAProxy](Images/Image7.png)

### Backend Pools

| Backend Server | Zone | IP Address | Purpose |
| :--- | :--- | :--- | :--- |
| **IIS Server** | `DMZ_ZONE` | `192.168.50.11` | Serves IIS web pages |
| **VLPE Server** | `DMZ_ZONE` | `192.168.50.101` | Serves VLPE web pages |

 > ![Statistic Page](Images/Image8.png)

> **Note:** Ensure the corresponding *WAN firewall rulez* is configured to allow incoming traffic to the HAProxy frontend port, while keeping direct access to the internal `DMZ_ZONE` subnet restricted.

> ![Traffic-to-web-sites](Images\Image9.png)
---

## Firewall Configurations & Rules

### Host IP Aliases

> ![Host IP Aliases](Images/Image10.png)

This screenshot shows how IP aliases are configured in pfSense. Aliases map friendly names to specific IP addresses across all zones, making rule creation and management much simpler.

---

### Host Open Ports

> ![Host Open Ports](Images/Image11.png)

Each row lists the ports opened on those devices to accept incoming connections. Grouping them this way helps minimize the total number of rules needed for each host in pfSense.

---

### Rules for AD_ZONE Interface

> ![Rules for AD_ZONE Interface](Images/Image12.png)

Firewall rules applied to the `ADMIN_ZONE` interface. These rules control what traffic is allowed into the administrative network, typically permitting management access while blocking unnecessary inbound connections.

---

### Rules for DMZ_ZONE Interface

> ![Rules for DMZ_ZONE Interface](Images/Image13.png)

Firewall rules for the `DMZ_ZONE` interface. Because the DMZ is the most exposed segment, these rules are configured to allow only specific services while blocking direct access to internal zones.

---

### Rules for SOC_ZONE Interface

> ![Rules for SOC_ZONE Interface](Images/Image14.png)

Firewall rules applied to the `SOC_ZONE` interface. These rules restrict traffic to and from the security monitoring zone, ensuring Wazuh can collect logs while preventing unauthorized access.


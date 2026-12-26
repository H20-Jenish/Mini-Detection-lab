# Keycloak on Alpine Linux with Nginx HTTPS & Active Directory (LDAPS) Integration

This guide provides end-to-end instructions for deploying **Keycloak** on an **Alpine Linux** VM (`192.168.50.51`), exposing it via **Nginx** with HTTPS (`https://keycloak.rudrait.arc`), and integrating it with **Active Directory** over **LDAPS (port 636)** with scoped group-based admin access.

---

## Architecture Overview

| Component | Details |
| :--- | :--- |
| **OS** | Alpine Linux (OpenRC init system) |
| **Java Runtime** | OpenJDK 21 |
| **IAM Server** | Keycloak 26 (optimized build, HTTP on `127.0.0.1:8080`) |
| **Reverse Proxy** | Nginx (HTTPS on `443`, HTTP `80` redirects to `443`) |
| **FQDN / IP** | `https://keycloak.rudrait.arc` → `192.168.50.51` |
| **Identity Source** | Active Directory via LDAPS (`ldaps://<AD_DC_FQDN>:636`) |
| **Bind Account** | Dedicated read-only service account (`Keycloak LDAP`) |

---

## Phase 1: Alpine Linux VM Preparation

### 1.1 Update System and Install Prerequisites
Log in to the Alpine VM as `root` and install OpenJDK 21, OpenSSL, Nginx, and basic utilities:

```sh
apk update && apk upgrade
apk add --no-cache openjdk21-jre-headless openssl nginx curl tar bash iproute2
```

### 1.2 Configure Networking & Hostname
Ensure the VM has a static IP (`192.168.50.51`) and proper DNS pointing to your lab DNS server / Active Directory DC. Verify connectivity:

```sh
ip addr show
ping -c 3 rudrait.arc
```

### 1.3 Create Dedicated Keycloak User and Directories
Create a non-privileged system user for Keycloak:

```sh
addgroup -S keycloak
adduser -S -D -H -h /opt/keycloak -s /sbin/nologin -G keycloak keycloak
```

---

## Phase 2: Install and Configure Keycloak 26

### 2.1 Download and Extract Keycloak
Download Keycloak 26 and extract it to `/opt/keycloak` (replace `<VERSION>` with your exact archive version, e.g., `26.8.4`):

```sh
cd /tmp
curl -LO https://github.com/keycloak/keycloak/releases/download/<VERSION>/keycloak-<VERSION>.tar.gz
tar -xzf keycloak-<VERSION>.tar.gz
mv keycloak-<VERSION> /opt/keycloak
chown -R keycloak:keycloak /opt/keycloak
```

### 2.2 Configure `keycloak.conf`
Configure Keycloak to sit behind Nginx using `xforwarded` proxy headers and the final HTTPS hostname:

```sh
cat <<'EOF' > /opt/keycloak/conf/keycloak.conf
hostname=https://keycloak.rudrait.arc
http-enabled=true
proxy-headers=xforwarded
EOF

chown keycloak:keycloak /opt/keycloak/conf/keycloak.conf
```

### 2.3 Build Keycloak (Optimized Mode)
Run the build step as the `keycloak` user so startup is fast and production-ready:

```sh
su -s /bin/sh keycloak -c '/opt/keycloak/bin/kc.sh build'
```

### 2.4 Create OpenRC Service Script
Alpine's OpenRC uses `supervise-daemon` (not `start_daemon`). Create `/etc/init.d/keycloak`:

```sh
cat <<'EOF' > /etc/init.d/keycloak
#!/sbin/openrc-run

name="keycloak"
description="Keycloak Identity and Access Management Server"
command="/opt/keycloak/bin/kc.sh"
command_args="start --optimized"
command_user="keycloak:keycloak"
pidfile="/run/${RC_SVCNAME}.pid"
output_log="/var/log/keycloak.log"
error_log="/var/log/keycloak.log"
supervisor="supervise-daemon"

depend() {
    need net
    after firewall
}

start_pre() {
    checkpath --file --owner keycloak:keycloak --mode 0640 "$output_log"
    export JAVA_HOME="/usr/lib/jvm/java-21-openjdk"
    export PATH="$JAVA_HOME/bin:$PATH"
    export JAVA_OPTS_APPEND="-Xms512m -Xmx1536m"
}
EOF

chmod +x /etc/init.d/keycloak
sh -n /etc/init.d/keycloak
```

### 2.5 Enable and Start Keycloak
```sh
rc-update add keycloak default
rc-service keycloak start
rc-service keycloak status
```

Verify Keycloak is listening on port `8080`:

```sh
netstat -tln | grep ':8080 ' || ss -tlnp | grep 8080
tail -n 30 /var/log/keycloak.log
```

---

## Phase 3: Configure Nginx Reverse Proxy with HTTPS (Self-Signed)

### 3.1 Generate Self-Signed SSL Certificate with SAN
Modern browsers require Subject Alternative Names (`SAN`) for hostname and IP matching:

```sh
mkdir -p /etc/nginx/ssl

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/keycloak.key \
  -out /etc/nginx/ssl/keycloak.crt \
  -subj "/CN=keycloak.rudrait.arc" \
  -addext "subjectAltName=DNS:keycloak.rudrait.arc,IP:192.168.50.51"

chmod 600 /etc/nginx/ssl/keycloak.key
```

### 3.2 Create Nginx Site Configuration
Disable the default site and configure HTTP→HTTPS redirection plus proxying to Keycloak:

```sh
mkdir -p /etc/nginx/http.d
mv /etc/nginx/http.d/default.conf /etc/nginx/http.d/default.conf.bak 2>/dev/null || true

cat <<'EOF' > /etc/nginx/http.d/keycloak.conf
server {
    listen 80;
    server_name keycloak.rudrait.arc;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name keycloak.rudrait.arc;

    ssl_certificate     /etc/nginx/ssl/keycloak.crt;
    ssl_certificate_key /etc/nginx/ssl/keycloak.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port 443;

        proxy_buffer_size 128k;
        proxy_buffers 4 256k;
        proxy_busy_buffers_size 256k;
    }
}
EOF
```

### 3.3 Validate and Start Nginx
```sh
nginx -t
rc-update add nginx default
rc-service nginx restart
rc-service nginx status
```

### 3.4 DNS & Firewall Rules
- **DNS:** Add an A record in AD-SRV.rudrait.arc DNS Resolver:
  `keycloak.rudrait.arc` → `192.168.50.51`
- **Firewall (pfSense):**
  - Allow TCP `443` (and `80` for redirect) from client zones (e.g., `AD_ZONE`) to `192.168.50.51`.
  - Block direct external access to TCP `8080` so all traffic traverses Nginx.

---

## Phase 4: Bootstrap & Harden Admin Access

Because remote access shows **"Local access required"**, create an initial temporary bootstrap admin via CLI (Keycloak 26 uses `bootstrap-admin user`, not `--user`):

```sh
su -s /bin/sh keycloak -c 'export KC_PASS="StrongTempPassword!"; /opt/keycloak/bin/kc.sh bootstrap-admin user --username admin --password:env KC_PASS'
rc-service keycloak restart
```

### Replace Temporary Admin with a Permanent Admin
1. Open `https://keycloak.rudrait.arc` and sign in as the temporary `admin`.
2. In the **master** realm, go to **Users** → **Add user** (e.g., `kc-admin`) → **Create**.
3. Open **Credentials** → **Set password**, set **Temporary** to **Off**, and save.
4. Open **Role mapping** → **Assign role** → assign **`admin`** (under `realm-roles`).
5. Sign out, sign back in as `kc-admin`, go to **Users**, and **Delete** the temporary `admin` user.

---

## Phase 5: Active Directory LDAPS (Port 636) Integration

### 5.1 Export the Root CA Certificate from Active Directory
On your AD Domain Controller / CA server, open PowerShell as Administrator:

```powershell
# Export the Root CA cert
Get-ChildItem Cert:\LocalMachine\My | Export-Certificate -FilePath C:\ad-srv.rudrait.arc.cer

# Convert to Base-64 PEM if binary
certutil -encode C:\ad-srv.rudrait.arc.cer C:\ad-srv.rudrait.arc.crt
```

Verify `C:\ad-srv.rudrait.arc.crt` starts with `-----BEGIN CERTIFICATE-----`.

### 5.2 Copy the Certificate to Alpine
From PowerShell on the AD server:

```powershell
scp C:\ad-srv.rudrait.arc.crt root@192.168.50.51:/tmp/ad-srv.rudrait.arc.crt
```

### 5.3 Trust the AD Root CA in Alpine & OpenJDK 21
On the Alpine VM (the default OpenJDK `cacerts` keystore password is `changeit`):

```sh
# 1. Add to OS trust store
cp /tmp/ad-srv.rudrait.arc.crt /usr/local/share/ca-certificates/ad-srv.rudrait.arc.crt
update-ca-certificates

# 2. Import into OpenJDK 21 cacerts keystore
keytool -importcert -trustcacerts -noprompt \
  -alias ad-srv.rudrait.arc \
  -file /usr/local/share/ca-certificates/ad-srv.rudrait.arc.crt \
  -cacerts \
  -storepass changeit

# 3. Verify import
keytool -list -cacerts -storepass changeit -alias ad-srv.rudrait.arc

# 4. Restart Keycloak to load the updated truststore
rc-service keycloak restart
```

### 5.4 Test LDAPS Connectivity from Alpine
Ensure pfSense allows TCP `636` from `192.168.50.51` to your AD DC, then test the TLS handshake:

```sh
openssl s_client -connect <AD_DC_FQDN>:636 -showcerts </dev/null
```
- *e.g, openssl s_client -connect ad-srv.rudrait.arc:636 -showcerts </dev/null*

Confirm the output ends with `Verify return code: 0 (ok)`.

### 5.5 Create a Read-Only Bind Account in AD
On the Domain Controller, create a standard domain user (e.g., `Keycloak LDAP`) with a strong password set never to expire, and retrieve its exact Distinguished Name (DN):

```powershell
Get-ADUser -Filter "Name -like '*Keycloak*'" | Select-Object DistinguishedName
```

### 5.6 Configure LDAP User Federation in Keycloak
1. Keep the `master` realm strictly for global Keycloak administration. Create a dedicated realm (top-left dropdown → **Create realm** → name it `Rudrait`).
2. In the **`Rudrait`** realm, go to **User federation** → **Add provider** → **ldap**.
3. Configure the following settings:
   - **UI display name:** `Active Directory`
   - **Vendor:** `Active Directory`
   - **Connection URL:** `ldaps://<AD_DC_FQDN>:636`    *<--Refer Step **5.4** for FQDN*
   - **Enable StartTLS:** `Off`
   - **Use Truststore SPI:** `Always`
   - **Bind type:** `simple`
   - **Bind DN:** `<Exact DN of Keycloak LDAP>` *<--Refer Step **5.5** for DN*
   - **Bind credential:** `<Password for Keycloak LDAP>`
   - **Edit mode:** `READ_ONLY`
   - **Users DN:** `DC=rudrait,DC=arc` *(or your specific Users OU)*
   - **Username LDAP attribute:** `sAMAccountName`
   - **RDN LDAP attribute:** `cn`
   - **UUID LDAP attribute:** `objectGUID`
   - **User object classes:** `person, organizationalPerson, user`
   - **Search scope:** `Subtree`
4. Click **Test connection** and **Test authentication** (both should show green success banners).
5. Under **Synchronization settings**, enable **Import users**.
6. Click **Save**, then **Action** (top-right) → **Sync all users**.

---

## Phase 6: Scoped Admin Access (Optional Filtered Group Mapper)

To allow **only** members of a specific AD security group to access the `Rudrait` Admin Console while all other AD users can only authenticate for applications/services:

1. In the **`Rudrait`** realm, go to **User federation** → **Active Directory** → **Mappers** tab → **Add mapper**.
2. Set:
   - **Name:** `ad-admin-group-mapper`
   - **Mapper type:** `group-ldap-mapper`
   - **LDAP Groups DN:** `OU=Groups,DC=rudrait,DC=arc>`
   - **Group Object Classes:** `group`
   - **Mode:** `READ_ONLY`
   - **User Groups Retrieve Strategy:** `LOAD_GROUPS_BY_MEMBER_ATTRIBUTE`
   - **Member Attribute:** `member`
   - **Ignore Missing Groups:** `On`
   - **LDAP Filter:** `(cn=keycloak-admins)`
3. Click **Save**, then **Action** → **Sync LDAP Groups To Keycloak**.
4. Go to **Groups** → select your synced admin group → **Role mapping** → **Assign role**.
5. Switch filter to **Filter by clients**, search for **`realm-management`**, assign **`realm-admin`**, and click **Assign**.

---

## Verification & Troubleshooting Checklist

| Check | Command / Action | Expected Result |
| :--- | :--- | :--- |
| **Keycloak service** | `rc-service keycloak status` | `status: started` |
| **Nginx config & status** | `nginx -t && rc-service nginx status` | `test is successful` & `started` |
| **Admin Console URL** | `https://keycloak.rudrait.arc/admin/Rudrait/console/` | Accessible only to `realm-admin` group members |
| **Regular AD User Login** | `https://keycloak.rudrait.arc/realms/Rudrait/account/` | Account Console loads; Admin Console is denied |
| **View Keycloak Logs** | `tail -n 100 /var/log/keycloak.log` | No `ERROR`, `PKIX`, or `LDAPException` entries |
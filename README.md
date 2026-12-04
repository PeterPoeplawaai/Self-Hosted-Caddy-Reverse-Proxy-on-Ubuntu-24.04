# Self-Hosted Caddy Reverse Proxy on Ubuntu 24.04

![caddy_reverse_proxy_setup_banner](caddy_reverse_proxy_setup_banner.png)

A complete, step-by-step guide to installing and configuring **Caddy** as a reverse proxy with automatic HTTPS on **Ubuntu 24.04**, using **DuckDNS** for dynamic DNS, **iptables** for host-level firewalling, and subpath/subdomain routing for self-hosted services.

## Network Architecture Overview

| Parameter | Value | Description | 
| ----- | ----- | ----- | 
| **OS** | Ubuntu 24.04 LTS | Host operating system | 
| **Internal IP** | `10.0.0.25` | Local LAN IP of the Ubuntu host | 
| **External IP** | `1.2.3.4` | Public WAN IP address | 
| **Public Hostname** | `your-domain.duckdns.org` | Free public hostname via DuckDNS | 
| **Required Ports** | `80/tcp`, `443/tcp`, `443/udp` | HTTP, HTTPS, and HTTP/3 (QUIC) | 

## Table of Contents

1. [Prerequisites & Router Port Forwarding](#1-prerequisites--router-port-forwarding)

2. [Configure DuckDNS Dynamic DNS](#2-configure-duckdns-dynamic-dns)

3. [Configure `iptables` Firewall Rules](#3-configure-iptables-firewall-rules)

4. [Install Caddy on Ubuntu 24.04](#4-install-caddy-on-ubuntu-2404)

5. [Base Caddyfile Configuration & Verification](#5-base-caddyfile-configuration--verification)

6. [Service Integrations (FreeLLMAPI, n8n, Open WebUI, Bark, Uptime Kuma)](#6-service-integrations)

   * [Option A: Subdomain Routing (Recommended)](#option-a-subdomain-routing-recommended)

   * [Option B: Single-Domain Subpath Routing](#option-b-single-domain-subpath-routing)

   * [Service-Specific Configuration Notes](#service-specific-configuration-notes)

7. [Hardening & Securing the Ubuntu 24.04 Host](#7-hardening--securing-the-ubuntu-2404-host)

   * [SSH Hardening](#71-ssh-hardening)

   * [Automatic Security Updates (`unattended-upgrades`)](#72-automatic-security-updates-unattended-upgrades)

   * [Fail2ban (SSH & Caddy HTTP Protection)](#73-fail2ban-ssh--caddy-http-protection)

   * [CrowdSec (Collaborative Intrusion Prevention)](#74-crowdsec-collaborative-intrusion-prevention)

   * [Caddy Security Headers](#75-caddy-security-headers)

   * [Host Auditing & Monitoring Tools (Lynis & rkhunter)](#76-host-auditing--monitoring-tools)

8. [Single Sign-On (SSO) & Multi-Factor Authentication (MFA)](#8-single-sign-on-sso--multi-factor-authentication-mfa)

   * [Option 1: Self-Hosted Open-Source SSO with Authentik](#81-option-1-self-hosted-open-source-sso-with-authentik)

   * [Option 2: Alternate Method — Connect to Microsoft Entra ID](#82-option-2-alternate-method--connect-to-microsoft-entra-id)

9. [Troubleshooting](#9-troubleshooting)

## 1. Prerequisites & Router Port Forwarding

Before configuring the Ubuntu host, ensure incoming traffic from the internet (`1.2.3.4`) reaches your internal server (`10.0.0.25`):

1. Log in to your router or upstream firewall managing `1.2.3.4`.

2. Create **Port Forwarding (NAT)** rules pointing to `10.0.0.25`:

   * **External Port `80` (TCP)** $\rightarrow$ `10.0.0.25:80` *(Required for HTTP-to-HTTPS redirects and Let's Encrypt ACME HTTP-01 challenges)*

   * **External Port `443` (TCP)** $\rightarrow$ `10.0.0.25:443` *(Required for HTTPS traffic)*

   * **External Port `443` (UDP)** $\rightarrow$ `10.0.0.25:443` *(Optional, enables HTTP/3 / QUIC)*

3. Set a static DHCP lease or static IP (`10.0.0.25`) on your Ubuntu 24.04 host so its LAN IP never changes.

## 2. Configure DuckDNS Dynamic DNS

1. Go to [duckdns.org](https://www.duckdns.org/) and sign in.

2. Create a subdomain (e.g., `myhomelab`, resulting in `myhomelab.duckdns.org`).

3. Set the **current ip** field to `1.2.3.4` and click **update ip**.

4. Copy your **token** from the top of the DuckDNS dashboard.

### Automate IP Updates on Ubuntu 24.04

Even if `1.2.3.4` rarely changes, setting up a cron job ensures your DNS stays updated automatically:

```
sudo mkdir -p /opt/duckdns
sudo nano /opt/duckdns/duck.sh

```

Add the following script (replace `myhomelab` and `YOUR_DUCKDNS_TOKEN`):

```
#!/usr/bin/env bash
echo url="https://www.duckdns.org/update?domains=myhomelab&token=YOUR_DUCKDNS_TOKEN&ip=" | curl -k -o /opt/duckdns/duck.log -K -

```

Make the script executable and schedule it every 5 minutes via `cron`:

```
sudo chmod 700 /opt/duckdns/duck.sh
sudo /opt/duckdns/duck.sh
cat /opt/duckdns/duck.log
# Expected output: OK

```

Add the cron entry:

```
(sudo crontab -l 2>/dev/null; echo "*/5 * * * * /opt/duckdns/duck.sh >/dev/null 2>&1") | sudo crontab -

```

Verify that DNS resolves to `1.2.3.4`:

```
dig +short myhomelab.duckdns.org
# Expected output: 1.2.3.4

```

## 3. Configure `iptables` Firewall Rules

On Ubuntu 24.04, configure `iptables` to allow loopback traffic, established connections, SSH (so you don't lock yourself out), and incoming web traffic on ports `80` and `443`.

### Apply Rules

```
# 1. Allow loopback interface traffic
sudo iptables -A INPUT -i lo -j ACCEPT

# 2. Allow established and related incoming connections
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# 3. Allow SSH (adjust port if you use a custom SSH port)
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# 4. Allow HTTP (80) and HTTPS / HTTP3 (443) for Caddy
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables -A INPUT -p udp --dport 443 -j ACCEPT

# 5. Optional: Allow ICMP (ping)
sudo iptables -A INPUT -p icmp -j ACCEPT

# 6. Set default policy to DROP unsolicited incoming traffic
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT

```

### Persist `iptables` Rules Across Reboots

Install `iptables-persistent` so rules survive server reboots:

```
sudo apt update
sudo apt install -y iptables-persistent
sudo netfilter-persistent save

```

Verify your active rules:

```
sudo iptables -L -n -v

```

> **Note for Docker Users:** Docker automatically modifies `iptables` (`DOCKER-USER` chain) and bypasses standard `INPUT` rules for published container ports. To prevent containers from being exposed directly on `10.0.0.25` outside of Caddy, bind container ports to `127.0.0.1` (e.g., `127.0.0.1:3000:3000`).

## 4. Install Caddy on Ubuntu 24.04

Install Caddy from the official Cloudsmith repository so you receive automatic security updates and the latest ACME/TLS features:

```
sudo apt update
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl

curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list

sudo apt update
sudo apt install -y caddy

```

Verify the installation:

```
caddy version
sudo systemctl status caddy

```

## 5. Base Caddyfile Configuration & Verification

Edit `/etc/caddy/Caddyfile` to test TLS certificate issuance with your DuckDNS domain:

```
sudo nano /etc/caddy/Caddyfile

```

Replace the contents with:

```
{
	email admin@example.com
}

myhomelab.duckdns.org {
	respond "Caddy is live on Ubuntu 24.04!"
}

```

Validate and reload Caddy:

```
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy

```

Test HTTPS from an external device or via `curl`:

```
curl -I https://myhomelab.duckdns.org

```

You should receive an `HTTP/2 200` response with a valid Let's Encrypt certificate.

## 6. Service Integrations

Because DuckDNS supports **wildcard sub-subdomains** out of the box (any `*.myhomelab.duckdns.org` automatically resolves to the IP set on `myhomelab.duckdns.org`), **Option A (Subdomain Routing)** is strongly recommended. Many modern web apps (especially Open WebUI and n8n) expect to run at the root path `/` and break easily under subpaths.

Assume your services run locally on `10.0.0.25` (or `127.0.0.1`) at these default ports:

| Service | Default Local Port | Recommended Hostname | 
| ----- | ----- | ----- | 
| **Open WebUI** | `3000` (or `8080`) | `chat.myhomelab.duckdns.org` | 
| **n8n** | `5678` | `n8n.myhomelab.duckdns.org` | 
| **FreeLLMAPI** | `8000` | `api.myhomelab.duckdns.org` | 
| **Bark Server** | `8080` (or `8085`) | `bark.myhomelab.duckdns.org` | 
| **Uptime Kuma** | `3001` | `status.myhomelab.duckdns.org` | 

### Option A: Subdomain Routing (Recommended)

DuckDNS automatically points `*.myhomelab.duckdns.org` to `1.2.3.4`, so you do not need to create extra records in the DuckDNS dashboard. Caddy will automatically provision a separate Let's Encrypt certificate for each subdomain via HTTP-01.

Edit `/etc/caddy/Caddyfile`:

```
{
	email admin@example.com
}

# 1. Open WebUI (WebSockets & streaming supported automatically by Caddy)
chat.myhomelab.duckdns.org {
	reverse_proxy 127.0.0.1:3000
}

# 2. n8n Workflow Automation (WebSockets & webhooks supported)
n8n.myhomelab.duckdns.org {
	reverse_proxy 127.0.0.1:5678
}

# 3. FreeLLMAPI (Extended timeouts for long LLM streaming completions)
api.myhomelab.duckdns.org {
	reverse_proxy 127.0.0.1:8000 {
		flush_interval -1
		transport http {
			read_timeout 300s
			write_timeout 300s
		}
	}
}

# 4. Bark Push Notification Server
bark.myhomelab.duckdns.org {
	reverse_proxy 127.0.0.1:8085
}

# 5. Uptime Kuma Monitoring (WebSockets supported automatically)
status.myhomelab.duckdns.org {
	reverse_proxy 127.0.0.1:3001
}

```

Apply the configuration:

```
sudo caddy fmt --overwrite /etc/caddy/Caddyfile
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy

```

### Option B: Single-Domain Subpath Routing

If you prefer accessing everything under `https://myhomelab.duckdns.org/<service>`, use `handle_path` (which strips the prefix before forwarding) or `handle` (which preserves the prefix for apps that support base paths):

```
myhomelab.duckdns.org {
	# n8n (requires N8N_PATH=/n8n/ in n8n env vars)
	handle /n8n/* {
		reverse_proxy 127.0.0.1:5678
	}

	# Bark Server (strips /bark prefix)
	handle_path /bark/* {
		reverse_proxy 127.0.0.1:8085
	}

	# FreeLLMAPI (strips /llm prefix)
	handle_path /llm/* {
		reverse_proxy 127.0.0.1:8000 {
			flush_interval -1
		}
	}

	# Uptime Kuma (strips /status prefix - note: assets may break without a subdomain)
	handle_path /status/* {
		reverse_proxy 127.0.0.1:3001
	}

	# Open WebUI on root / (Open WebUI does not reliably support subpaths)
	handle {
		reverse_proxy 127.0.0.1:3000
	}
}

```

### Service-Specific Configuration Notes

#### 1. FreeLLMAPI

* **Streaming responses:** Setting `flush_interval -1` in Caddy disables response buffering so Server-Sent Events (SSE) / token streaming reaches clients immediately without lag.

* **Timeouts:** Large language model prompts can take over 60 seconds before returning tokens; increasing `read_timeout` to `300s` prevents `502 Bad Gateway` timeouts.

#### 2. n8n

Set these environment variables in your n8n `.env` or `docker-compose.yml` so webhook URLs generate with your public HTTPS domain instead of `localhost`:

```
N8N_HOST=n8n.myhomelab.duckdns.org
N8N_PORT=5678
N8N_PROTOCOL=https
WEBHOOK_URL=https://n8n.myhomelab.duckdns.org/
N8N_PROXY_HOPS=1

```

#### 3. Open WebUI

* Caddy automatically forwards `Upgrade` and `Connection` headers required for WebSockets and real-time chat streaming—no extra WebSocket directives are needed.

* Ensure `WEBUI_URL=https://chat.myhomelab.duckdns.org` is set if you use OAuth or external links.

#### 4. Bark Server

* When adding your custom server in the **Bark iOS app**, enter:
  `https://bark.myhomelab.duckdns.org`

* If running Bark via Docker, bind it to localhost so unencrypted HTTP traffic cannot bypass Caddy:

  ```
  docker run -d --name bark -p 127.0.0.1:8085:8080 -v /opt/bark/data:/data finab/bark-server
  
  ```

#### 5. Uptime Kuma

* Uptime Kuma relies heavily on Socket.IO / WebSockets, which Caddy handles natively out of the box.

* In Uptime Kuma **Settings** $\rightarrow$ **Reverse Proxy**, set **HTTP Headers** to `X-Forwarded-For` (or trust proxy) so client IPs are logged accurately.

## 7. Hardening & Securing the Ubuntu 24.04 Host

Because this Ubuntu server is exposed to the public internet (`1.2.3.4`), hardening the host OS and web edge prevents automated bots, brute-force attacks, and unpatched vulnerabilities from compromising your infrastructure.

### 7.1 SSH Hardening

Before disabling password authentication, verify that your SSH public key is installed in `~/.ssh/authorized_keys` and that you can log in using your key.

Create a dedicated drop-in configuration file for `sshd`:

```
sudo nano /etc/ssh/sshd_config.d/99-hardening.conf

```

Add the following settings:

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
ChallengeResponseAuthentication no
X11Forwarding no
MaxAuthTries 3
LoginGraceTime 30

```

Validate the SSH configuration and reload the service:

```
sudo sshd -t
sudo systemctl reload ssh

```

> **Tip:** If you do not need SSH exposed externally, remove port `22` from your router's port-forwarding table so SSH is only accessible from your internal `10.0.0.0/24` LAN or via a VPN (such as WireGuard or Tailscale).

### 7.2 Automatic Security Updates (`unattended-upgrades`)

Ensure critical OS and package security patches are applied automatically:

```
sudo apt update
sudo apt install -y unattended-upgrades apt-listchanges
sudo dpkg-reconfigure -plow unattended-upgrades

```

Verify the timer is active:

```
sudo systemctl status unattended-upgrades

```

### 7.3 Fail2ban (SSH & Caddy HTTP Protection)

**Fail2ban** monitors system and web logs and dynamically injects `iptables` ban rules when an IP triggers repeated authentication failures or vulnerability scans.

#### Install Fail2ban

```
sudo apt update
sudo apt install -y fail2ban

```

#### Configure Caddy Access Logging

Enable structured JSON access logs in `/etc/caddy/Caddyfile` so Fail2ban (and CrowdSec) can inspect HTTP status codes (`401`, `403`, `404`, `429`):

```
(common_logging) {
	log {
		output file /var/log/caddy/access.log {
			roll_size 50mb
			roll_keep 5
		}
	}
}

chat.myhomelab.duckdns.org {
	import common_logging
	reverse_proxy 127.0.0.1:3000
}

```

Ensure the log directory exists and is owned by the `caddy` user:

```
sudo mkdir -p /var/log/caddy
sudo chown -R caddy:caddy /var/log/caddy
sudo systemctl reload caddy

```

#### Create a Caddy Filter & Jail in Fail2ban

Create a filter to detect malicious probing (e.g., repeated `401 Unauthorized` or `403 Forbidden` responses):

```
sudo nano /etc/fail2ban/filter.d/caddy-status.conf

```

```
[Definition]
failregex = ^.*"remote_ip":"<HOST>".*"status":(401|403|429).*$
ignoreregex =

```

Create `/etc/fail2ban/jail.local` to enable both SSH and Caddy jails using `iptables`:

```
sudo nano /etc/fail2ban/jail.local

```

```
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
banaction = iptables-multiport
ignoreip = 127.0.0.1/8 ::1 10.0.0.0/24

[sshd]
enabled  = true
port     = ssh
backend  = systemd

[caddy-status]
enabled  = true
port     = http,https
logpath  = /var/log/caddy/access.log
maxretry = 10
findtime = 5m
bantime  = 2h

```

Enable and verify Fail2ban:

```
sudo systemctl enable --now fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo fail2ban-client status caddy-status

```

### 7.4 CrowdSec (Collaborative Intrusion Prevention)

**CrowdSec** is a modern, open-source alternative or companion to Fail2ban. It analyzes logs locally using behavioral scenarios (detecting botnets, HTTP path traversal, credential stuffing, and CVE exploits) and shares threat intelligence across a global community blocklist.

#### Install CrowdSec & Firewall Bouncer

```
curl -s https://install.crowdsec.net | sudo sh
sudo apt update
sudo apt install -y crowdsec crowdsec-firewall-bouncer-iptables

```

#### Connect CrowdSec to Caddy Logs

Install the official Caddy collection and point CrowdSec to `/var/log/caddy/access.log`:

```
sudo cscli collections install crowdsecurity/caddy
sudo cscli collections install crowdsecurity/http-cve

```

Add Caddy's log file to `/etc/crowdsec/acquis.yaml`:

```
sudo tee -a /etc/crowdsec/acquis.yaml > /dev/null << 'EOF'
---
filenames:
  - /var/log/caddy/access.log
labels:
  type: caddy
EOF

sudo systemctl restart crowdsec

```

Check active metrics and blocked decisions:

```
sudo cscli metrics
sudo cscli decisions list

```

### 7.5 Caddy Security Headers

Add a reusable security-header snippet in `/etc/caddy/Caddyfile` to protect browsers against clickjacking, MIME-sniffing, and cross-site scripting:

```
(security_headers) {
	header {
		Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
		X-Content-Type-Options "nosniff"
		X-Frame-Options "SAMEORIGIN"
		Referrer-Policy "strict-origin-when-cross-origin"
		-Server
	}
}

```

Import it inside any site block:

```
chat.myhomelab.duckdns.org {
	import security_headers
	import common_logging
	reverse_proxy 127.0.0.1:3000
}

```

### 7.6 Host Auditing & Monitoring Tools

* **Lynis (Security Auditing Tool):** Performs an in-depth security scan of your Ubuntu 24.04 system, kernel parameters, SSH configuration, and file permissions, providing a hardening index and actionable recommendations.

  ```
  sudo apt install -y lynis
  sudo lynis audit system
  
  ```

* **rkhunter (Rootkit & Malware Scanner):** Checks for known rootkits, backdoors, and modified system binaries.

  ```
  sudo apt install -y rkhunter
  sudo rkhunter --update
  sudo rkhunter --check --sk
  
  ```

* **ss / Netstat Check:** Regularly verify that internal services (`3000`, `5678`, `8000`, `8085`, `3001`) are bound only to `127.0.0.1` and not `0.0.0.0`:

  ```
  sudo ss -tulpn
  
  ```

## 8. Single Sign-On (SSO) & Multi-Factor Authentication (MFA)

Exposing internal applications to the internet without a centralized identity layer leaves each service's login page vulnerable to credential stuffing or unauthenticated API access. You can enforce **Single Sign-On (SSO)** and **Multi-Factor Authentication (MFA)** across all your services in two ways:

1. **Native OpenID Connect (OIDC):** Used by apps with built-in SSO support (**Open WebUI**, **n8n**).

2. **Proxy-Level Forward Authentication (`forward_auth`):** Caddy intercepts every incoming HTTP request and verifies an active MFA session before forwarding traffic to apps that lack native OIDC (**Uptime Kuma**, **FreeLLMAPI** web UI, **Bark**).

### 8.1 Option 1: Self-Hosted Open-Source SSO with Authentik

[**Authentik**](https://goauthentik.io/) is the premier open-source Identity Provider (IdP) for self-hosted environments. It natively integrates with **Caddy's `forward_auth` directive** via its embedded Outpost, supports **TOTP (Google/Microsoft Authenticator)**, **WebAuthn/Passkeys (YubiKey/TouchID)**, and acts as a full **OIDC/OAuth2** provider for Open WebUI.

#### Step 1: Deploy Authentik via Docker Compose

Create a directory for Authentik and generate secure secrets:

```
sudo mkdir -p /opt/authentik
cd /opt/authentik
sudo apt install -y pwgen

cat << EOF | sudo tee .env
PG_PASS=$(pwgen -s 40 1)
AUTHENTIK_SECRET_KEY=$(pwgen -s 50 1)
AUTHENTIK_ERROR_REPORTING__ENABLED=false
EOF

```

Create `/opt/authentik/docker-compose.yml` binding Authentik strictly to `127.0.0.1`:

```
services:
  postgresql:
    image: docker.io/library/postgres:16-alpine
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -d $${POSTGRES_DB} -U $${POSTGRES_USER}"]
      start_period: 20s
      interval: 30s
      retries: 5
      timeout: 5s
    volumes:
      - database:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: ${PG_PASS:?database password required}
      POSTGRES_USER: authentik
      POSTGRES_DB: authentik
    env_file:
      - .env

  redis:
    image: docker.io/library/redis:alpine
    command: --save 60 1 --loglevel warning
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "redis-cli ping | grep PONG"]
      start_period: 20s
      interval: 30s
      retries: 5
      timeout: 3s
    volumes:
      - redis:/data

  server:
    image: ghcr.io/goauthentik/server:2024.10
    restart: unless-stopped
    command: server
    environment:
      AUTHENTIK_REDIS__HOST: redis
      AUTHENTIK_POSTGRESQL__HOST: postgresql
      AUTHENTIK_POSTGRESQL__USER: authentik
      AUTHENTIK_POSTGRESQL__NAME: authentik
      AUTHENTIK_POSTGRESQL__PASSWORD: ${PG_PASS}
    volumes:
      - ./media:/media
      - ./custom-templates:/templates
    env_file:
      - .env
    ports:
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9443:9443"
    depends_on:
      postgresql:
        condition: service_healthy
      redis:
        condition: service_healthy

  worker:
    image: ghcr.io/goauthentik/server:2024.10
    restart: unless-stopped
    command: worker
    environment:
      AUTHENTIK_REDIS__HOST: redis
      AUTHENTIK_POSTGRESQL__HOST: postgresql
      AUTHENTIK_POSTGRESQL__USER: authentik
      AUTHENTIK_POSTGRESQL__NAME: authentik
      AUTHENTIK_POSTGRESQL__PASSWORD: ${PG_PASS}
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./media:/media
      - ./certs:/certs
      - ./custom-templates:/templates
    env_file:
      - .env
    depends_on:
      postgresql:
        condition: service_healthy
      redis:
        condition: service_healthy

volumes:
  database:
  redis:

```

Start Authentik:

```
sudo docker compose up -d

```

#### Step 2: Configure Authentik & Enforce MFA

1. Add `auth.myhomelab.duckdns.org` to `/etc/caddy/Caddyfile` (shown in Step 4 below) and reload Caddy.

2. Open `https://auth.myhomelab.duckdns.org/if/flow/initial-setup/` in your browser to create the `akadmin` administrator account.

3. **Enforce MFA globally:**

   * Log in to the **Admin Interface** $\rightarrow$ **Flows & Stages** $\rightarrow$ **Flows**.

   * Edit **`default-authentication-flow`** $\rightarrow$ **Stage Bindings**.

   * Ensure **`default-authentication-mfa-validation`** is bound and set **"Not configured action"** to **`Force the user to configure an authenticator`** (supporting TOTP Authenticator Apps and WebAuthn/Passkeys).

#### Step 3: Connect Open WebUI via Native OIDC

1. In Authentik Admin:

   * Go to **Applications** $\rightarrow$ **Providers** $\rightarrow$ **Create** $\rightarrow$ **OAuth2/OpenID Provider**.

   * Set **Name:** `OpenWebUI`, **Authorization flow:** `default-provider-authorization-implicit-consent`.

   * Set **Redirect URIs/Origins (RegEx):** `https://chat.myhomelab.duckdns.org/oauth/oidc/callback`.

   * Copy the **Client ID** and **Client Secret**.

   * Go to **Applications** $\rightarrow$ **Applications** $\rightarrow$ **Create**, name it `Open WebUI`, and attach the `OpenWebUI` provider.

2. Add these environment variables to your **Open WebUI** container/service and restart it:

   ```
   ENABLE_OAUTH_SIGNUP=true
   OAUTH_MERGE_ACCOUNTS_BY_EMAIL=true
   OAUTH_PROVIDER_NAME=Authentik
   OPENID_PROVIDER_URL=https://auth.myhomelab.duckdns.org/application/o/open-webui/.well-known/openid-configuration
   OAUTH_CLIENT_ID=<YOUR_AUTHENTIK_CLIENT_ID>
   OAUTH_CLIENT_SECRET=<YOUR_AUTHENTIK_CLIENT_SECRET>
   OAUTH_SCOPES=openid email profile
   # Optional: Hide local password login form once SSO is verified
   ENABLE_LOGIN_FORM=false
   
   ```

#### Step 4: Protect All Other Services via Caddy `forward_auth`

For services without native OIDC (Uptime Kuma, n8n Community Edition, FreeLLMAPI), create **Proxy Providers** in Authentik:

1. In Authentik Admin $\rightarrow$ **Applications** $\rightarrow$ **Providers** $\rightarrow$ **Create** $\rightarrow$ **Proxy Provider**.

2. Choose **Forward auth (single application)** and enter the external host (e.g., `https://status.myhomelab.duckdns.org`).

3. Create matching **Applications** in Authentik and assign them to the **`authentik Embedded Outpost`** (**Applications** $\rightarrow$ **Outposts** $\rightarrow$ Edit `authentik Embedded Outpost` $\rightarrow$ move your applications to *Selected Applications*).

Update `/etc/caddy/Caddyfile` with a reusable `(authentik_auth)` snippet:

```
(authentik_auth) {
	forward_auth 127.0.0.1:9000 {
		uri /outpost.goauthentik.io/auth/caddy
		copy_headers X-Authentik-Username X-Authentik-Groups X-Authentik-Entitlements X-Authentik-Email X-Authentik-Name X-Authentik-Uid X-Authentik-Jwt X-Authentik-Meta-Jwks X-Authentik-Meta-Outpost X-Authentik-Meta-Provider X-Authentik-Meta-App X-Authentik-Meta-Version
		trusted_proxies private_ranges
	}
}

# Authentik Identity Provider Portal
auth.myhomelab.duckdns.org {
	import security_headers
	reverse_proxy 127.0.0.1:9000
}

# Open WebUI (Protected via Native OIDC in Step 3)
chat.myhomelab.duckdns.org {
	import security_headers
	import common_logging
	reverse_proxy 127.0.0.1:3000
}

# Uptime Kuma (Protected at edge by Authentik MFA)
status.myhomelab.duckdns.org {
	import security_headers
	import common_logging
	import authentik_auth
	reverse_proxy 127.0.0.1:3001
}

# n8n (Allow /webhook/* externally, protect UI with Authentik MFA)
n8n.myhomelab.duckdns.org {
	import security_headers
	import common_logging

	@webhooks path /webhook/* /webhook-test/*
	handle @webhooks {
		reverse_proxy 127.0.0.1:5678
	}

	handle {
		import authentik_auth
		reverse_proxy 127.0.0.1:5678
	}
}

# Bark Server (Allow push endpoint with device key, protect web/register routes if needed)
bark.myhomelab.duckdns.org {
	import security_headers
	import common_logging
	reverse_proxy 127.0.0.1:8085
}

```

> **Note on API Endpoints (`FreeLLMAPI` & `n8n` webhooks):** Machine-to-machine API calls (using `Authorization: Bearer <API_KEY>`) cannot complete interactive browser logins. Either exclude API paths from `forward_auth` (as shown for `/webhook/*` above) or configure your API clients to pass an Authentik App Password / Bearer token.

### 8.2 Option 2: Alternate Method — Connect to Microsoft Entra ID

If you already manage an organization or developer **Microsoft Entra ID (formerly Azure AD)** tenant with Conditional Access and Microsoft Authenticator MFA policies, you can connect your services directly to Entra ID using two approaches:

#### Method A: Native OIDC for Open WebUI with Entra ID

1. **Register the App in Microsoft Entra Admin Center:**

   * Go to [entra.microsoft.com](https://entra.microsoft.com/) $\rightarrow$ **Identity** $\rightarrow$ **Applications** $\rightarrow$ **App registrations** $\rightarrow$ **New registration**.

   * **Name:** `OpenWebUI-Homelab`

   * **Supported account types:** *Accounts in this organizational directory only (Single tenant)*.

   * **Redirect URI:** Select **Web** and enter:
     `https://chat.myhomelab.duckdns.org/oauth/oidc/callback`

   * Copy the **Application (client) ID** and **Directory (tenant) ID** from the Overview blade.

   * Go to **Certificates & secrets** $\rightarrow$ **New client secret** and copy the secret **Value**.

2. **Configure Open WebUI Environment Variables:**

   ```
   ENABLE_OAUTH_SIGNUP=true
   OAUTH_MERGE_ACCOUNTS_BY_EMAIL=true
   OAUTH_PROVIDER_NAME=Microsoft Entra ID
   OPENID_PROVIDER_URL=https://login.microsoftonline.com/<YOUR_TENANT_ID>/v2.0/.well-known/openid-configuration
   OAUTH_CLIENT_ID=<YOUR_ENTRA_CLIENT_ID>
   OAUTH_CLIENT_SECRET=<YOUR_ENTRA_CLIENT_SECRET>
   OAUTH_SCOPES=openid email profile
   MICROSOFT_CLIENT_ID=<YOUR_ENTRA_CLIENT_ID>
   MICROSOFT_CLIENT_SECRET=<YOUR_ENTRA_CLIENT_SECRET>
   MICROSOFT_CLIENT_TENANT_ID=<YOUR_TENANT_ID>
   
   ```

   *(Microsoft Entra ID will automatically enforce your tenant's MFA and Conditional Access policies during sign-in.)*

#### Method B: Protect All Other Services with Entra ID via `oauth2-proxy` + Caddy

Standard Caddy does not natively maintain OIDC cookie sessions on its own without a custom plugin, so the cleanest way to put **Entra ID MFA** in front of Uptime Kuma, n8n, or internal dashboards is [**OAuth2-Proxy**](https://oauth2-proxy.github.io/oauth2-proxy/) paired with Caddy's built-in `forward_auth`.

1. **Create an Entra ID App Registration for OAuth2-Proxy:**

   * Register an app named `Caddy-OAuth2-Proxy` in Entra ID.

   * Add **Redirect URI (Web):** `https://oauth2.myhomelab.duckdns.org/oauth2/callback`.

   * Generate a **Client Secret** and note your **Tenant ID** and **Client ID**.

2. **Deploy `oauth2-proxy` via Docker (`127.0.0.1:4180`):**

   ```
   sudo mkdir -p /opt/oauth2-proxy
   cd /opt/oauth2-proxy
   
   ```

   Create `/opt/oauth2-proxy/docker-compose.yml`:

   ```
   services:
     oauth2-proxy:
       image: quay.io/oauth2-proxy/oauth2-proxy:v7.7.1
       restart: unless-stopped
       ports:
         - "127.0.0.1:4180:4180"
       environment:
         OAUTH2_PROXY_PROVIDER: oidc
         OAUTH2_PROXY_OIDC_ISSUER_URL: https://login.microsoftonline.com/<YOUR_TENANT_ID>/v2.0
         OAUTH2_PROXY_CLIENT_ID: <YOUR_ENTRA_CLIENT_ID>
         OAUTH2_PROXY_CLIENT_SECRET: <YOUR_ENTRA_CLIENT_SECRET>
         # Generate cookie secret with: python3 -c 'import os,base64; print(base64.urlsafe_b64encode(os.urandom(32)).decode())'
         OAUTH2_PROXY_COOKIE_SECRET: <32_BYTE_BASE64_SECRET>
         OAUTH2_PROXY_COOKIE_DOMAINS: .myhomelab.duckdns.org
         OAUTH2_PROXY_WHITELIST_DOMAINS: .myhomelab.duckdns.org
         OAUTH2_PROXY_EMAIL_DOMAINS: "*"
         OAUTH2_PROXY_HTTP_ADDRESS: 0.0.0.0:4180
         OAUTH2_PROXY_REVERSE_PROXY: "true"
         OAUTH2_PROXY_SET_XAUTHREQUEST: "true"
         OAUTH2_PROXY_PASS_ACCESS_TOKEN: "true"
         OAUTH2_PROXY_SKIP_PROVIDER_BUTTON: "true"
   
   ```

   Start the container:

   ```
   sudo docker compose up -d
   
   ```

3. **Configure Caddy `forward_auth` for Entra ID:**
   Add the OAuth2 callback endpoint and reusable `(entra_auth)` snippet to `/etc/caddy/Caddyfile`:

   ```
   (entra_auth) {
   	forward_auth 127.0.0.1:4180 {
   		uri /oauth2/auth
   		header_up X-Real-IP {remote_host}
   		copy_headers X-Auth-Request-User X-Auth-Request-Email
   		@error status 401
   		handle_response @error {
   			redir * https://oauth2.myhomelab.duckdns.org/oauth2/start?rd={scheme}://{host}{uri}
   		}
   	}
   }
   
   # OAuth2-Proxy Callback Endpoint
   oauth2.myhomelab.duckdns.org {
   	import security_headers
   	reverse_proxy 127.0.0.1:4180
   }
   
   # Example: Uptime Kuma protected by Entra ID MFA
   status.myhomelab.duckdns.org {
   	import security_headers
   	import common_logging
   	import entra_auth
   	reverse_proxy 127.0.0.1:3001
   }
   
   ```

   Reload Caddy:

   ```
   sudo caddy validate --config /etc/caddy/Caddyfile
   sudo systemctl reload caddy
   
   ```

> **Tip:** You can also use **Authentik as a broker** in front of Entra ID—configuring Entra ID as a *Federated Source* inside Authentik so users can sign in with their Microsoft corporate credentials while Authentik handles local forward-auth headers for all self-hosted apps.

## 9. Troubleshooting

| Symptom | Likely Cause | Fix | 
| ----- | ----- | ----- | 
| **TLS certificate fails (`timeout` or `connection refused`)** | Router port forwarding or ISP blocking port `80` | Verify router forwards `80` & `443` to `10.0.0.25`, and test externally with `curl -I http://myhomelab.duckdns.org`. | 
| **`502 Bad Gateway`** | Backend service isn't running or is bound to wrong IP | Check `ss -tulpn` on Ubuntu to confirm the app is listening on `127.0.0.1:<port>` or `0.0.0.0:<port>`. | 
| **n8n shows "Connection Lost" in UI** | Missing proxy hop or incorrect `WEBHOOK_URL` | Set `N8N_PROXY_HOPS=1` and `WEBHOOK_URL=https://n8n.myhomelab.duckdns.org/` and restart n8n. | 
| **SSO Redirect Loop (`ERR_TOO_MANY_REDIRECTS`)** | Cookie domain mismatch or HTTP vs HTTPS scheme header | Ensure `OAUTH2_PROXY_COOKIE_DOMAINS=.myhomelab.duckdns.org` starts with a leading dot and Caddy sets `X-Forwarded-Proto`. | 
| **Locked out or legitimate IP banned** | Triggered Fail2ban or CrowdSec rule | Unban via console: `sudo fail2ban-client set caddy-status unbanip <IP>` or `sudo cscli decisions delete --ip <IP>`. | 
| **Check Caddy live logs** | General debugging | Run `sudo journalctl -u caddy -f` to inspect real-time ACME and proxy errors. | 

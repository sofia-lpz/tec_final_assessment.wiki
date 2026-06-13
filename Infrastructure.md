# Network

## Overview

For our assessment, the assigned network was `172.16.10.0/24`. The only devices requiring configuration were the **router** and the **PCs** — all other infrastructure was provided.

> [!IMPORTANT]
> All team communication runs on **VLAN 10**.

## Address Space

| Parameter    | Value              |
|--------------|--------------------|
| Network      | `172.16.10.0/24`   |
| Subnet Mask  | `255.255.255.0`    |
| VLAN         | `10`               |

## Device Addresses

| Device            | IP Address       | Description                        |
|-------------------|------------------|------------------------------------|
| Gateway           | `172.16.10.254`  | Network router                     |
| pcInfra1          | `172.16.10.253`  | Infrastructure PC                  |
| pcInfra1Graphics  | `172.16.10.252`  | Physical ML model server           |
## Network Diagram

<div align="center">
<img width="661" height="511" alt="Diagrama de red drawio" src="https://github.com/user-attachments/assets/1331047e-8c3f-485a-a1cc-63070542710a"/>
</div>

---

## Router Configuration

The router **INFRA1** connects our local network to the internet via the Tec network. All commands below are run in **Global Configuration Mode** unless stated otherwise.

---

### 1. Initial Setup

After the first boot, set the hostname and enable password to prevent unauthorized access.

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname INFRA1
Router(config)# enable secret your_secure_password
```

---

### 2. Interface Configuration

| Interface | Connected To   | IP Address         | Method |
|-----------|----------------|--------------------|--------|
| `g0/0/0`  | Tec Network    | Assigned by DHCP   | DHCP   |
| `g0/0/1`  | Local Network  | `172.16.10.254/24` | Static |

**g0/0/0 — Uplink to Tec (DHCP)**

```cisco
INFRA1(config)# interface g0/0/0
INFRA1(config-if)# ip address dhcp
INFRA1(config-if)# no shutdown
```

**g0/0/1 — Local Network**

```cisco
INFRA1(config)# interface g0/0/1
INFRA1(config-if)# ip address 172.16.10.254 255.255.255.0
INFRA1(config-if)# no shutdown
```

---

### 3. Static Routes

These routes point to cloud networks accessible through the router/firewall at `172.16.10.10`.

| Destination Network  | Subnet Mask       | Next Hop       |
|----------------------|-------------------|----------------|
| `192.168.200.0/24`   | `255.255.255.0`   | `172.16.10.10` |
| `192.168.133.0/24`   | `255.255.255.0`   | `172.16.10.10` |

```cisco
INFRA1(config)# ip route 192.168.200.0 255.255.255.0 172.16.10.10
INFRA1(config)# ip route 192.168.133.0 255.255.255.0 172.16.10.10
```

> [!NOTE]
> These networks are not shown in the diagram above but are reachable via the firewall.

---

### 4. NAT / PAT Configuration

To allow outbound internet access for the local network, we implement **PAT (Port Address Translation) with overload** on the Tec uplink interface.

**Step 1 — Define the ACL for inside traffic**

```cisco
INFRA1(config)# access-list 1 permit 172.16.10.0 0.0.0.255
```

**Step 2 — Bind NAT to the uplink interface**

```cisco
INFRA1(config)# ip nat inside source list 1 interface g0/0/0 overload
```

**Step 3 — Tag interfaces as inside / outside**

```cisco
INFRA1(config)# interface g0/0/0
INFRA1(config-if)# ip nat outside

INFRA1(config)# interface g0/0/1
INFRA1(config-if)# ip nat inside
```

> [!TIP]
> At this point all hosts on `172.16.10.0/24` can reach the internet through PAT.

---

### 5. PAT for Application Exposure

After successfully deploying the application, it can be exposed externally via a static PAT entry.

| Internal Host     | Internal Port | External Interface | External Port |
|-------------------|---------------|--------------------|---------------|
| `172.16.10.154`   | `443` (HTTPS) | `g0/0/0` (DHCP IP) | `8765`        |

```cisco
INFRA1(config)# ip nat inside source static tcp 172.16.10.154 443 interface g0/0/0 8765
```

> [!IMPORTANT]
> The external IP is whatever address the Tec DHCP assigns to `g0/0/0`. In this setup, `172.16.10.154` is the **Nginx** instance. Access the app externally at `<tec-ip>:8765`.

---

*Router configuration complete.*


# Cloud Architecture

## Overview
In the assessment we were given an established amount of resources for cloud per infrastructure team, in our case, our design contemplated 4 instances as the following diagram shows.

## Architecture Diagram

<div align="center">
<img width="601" height="421" alt="Diagrama Arquitectura drawio (1)" src="https://github.com/user-attachments/assets/fa0cf5d8-0e94-4ad9-8539-0cedc04ae5d9" />
</div>

---

## Instances

### Nginx — Reverse Proxy
The **Nginx** instance acts as the central communication layer of the architecture, routing all inbound and internal traffic across the system's components.

All requests originating from the **User** pass through Nginx first. It is responsible for enforcing HTTPS/WSS termination and directing traffic to the appropriate internal service based on the request type.

#### Responsibilities

**1. User-facing ingress**
Every request from the external user is received by Nginx. It acts as the single entry point to the system, abstracting the internal topology from the client.

**2. Frontend ↔ Backend communication**
Nginx proxies traffic between the **Next.js frontend** and the **Node.js backend** over **HTTPS**, using self-signed TLS certificates to encrypt internal service communication.

**3. WebSocket relay to PC Infra1 Graphics**
Nginx maintains a **WSS (WebSocket Secure)** connection between the **PC Infra1 Graphics** machine — which runs the inference model — and the **Frontend**. This enables real-time, bidirectional streaming of model output to the user interface.

#### Communication Summary

| Route | Protocol | Description |
|---|---|---|
| User → Nginx | HTTPS | All inbound user requests |
| Nginx → Frontend | HTTPS | Serves the Next.js UI |
| Nginx ↔ Backend | HTTPS | API proxying (self-signed cert) |
| Nginx ↔ PC Infra1 | WSS | Real-time model output streaming |

#### Security Group — SG-Nginx


| Dir. | Protocol | Port | Source / Destination | Reason |
|------|----------|------|----------------------|--------|
| IN | TCP | 443 | 0.0.0.0/0 | HTTPS from any user |
| IN | TCP | 80 | 0.0.0.0/0 | HTTP → redirect to 443 |
| OUT | TCP | ANY | SG-Front | Proxy to frontend instance |
| OUT | TCP | ANY | SG-Back | Proxy to backend instance |
| OUT | TCP | ANY | Physical network CIDR | WebSocket to ML server |

> [!NOTE]
> The default rules when creating a security group are excluded from this table.

---

### Frontend
The frontend instance runs a **Next.js** production build managed and monitored by **PM2** as the process manager and logger.

It only accepts traffic coming from the Nginx proxy and never exposes itself directly to the internet.

#### Security Group — SG-Front


| Dir. | Protocol | Port | Source / Destination | Reason |
|------|----------|------|----------------------|--------|
| IN | TCP | ANY | SG-Nginx | Only from the proxy, never direct from internet |

> [!NOTE]
> The default rules when creating a security group are excluded from this table.

---

### Backend
The backend instance runs a **Node.js** application also managed by **PM2**, which handles process supervision and logging.

It receives requests exclusively from Nginx and communicates only with the database instance.

#### Security Group — SG-Back


| Dir. | Protocol | Port | Source / Destination | Reason |
|------|----------|------|----------------------|--------|
| IN | TCP | ANY | SG-Nginx | Only requests coming from Nginx |
| OUT | TCP | ANY | SG-DB | Database connection |

> [!NOTE]
> The default rules when creating a security group are excluded from this table.

---

### Database
The database instance runs a **MySQL** server. It is completely isolated from the rest of the network and only accepts incoming connections from the backend instance.

#### Security Group — SG-DB


| Dir. | Protocol | Port | Source / Destination | Reason |
|------|----------|------|----------------------|--------|
| IN | TCP | ANY | SG-Back | Only allowed source |

> [!NOTE]
> The default rules when creating a security group are excluded from this table.

---
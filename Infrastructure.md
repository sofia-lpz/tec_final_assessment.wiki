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

### Nginx service
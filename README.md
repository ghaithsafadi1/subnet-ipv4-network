# 🌐 Subnet an IPv4 Network: Cisco Packet Tracer Lab

Subnetting `192.168.0.0/24` into equal-size subnets for two customer LANs, plus spare subnets for growth. Then configuring the router, switches, and PCs and testing connectivity.

> Based on the Cisco NetAcad Packet Tracer activity "Subnet an IPv4 Network". **Author:** Ghaith

---

## 🌐 Skills Demonstrated

- IPv4 subnetting (host bits, subnet bits, magic number)
- Choosing a subnet mask from host and subnet requirements
- Calculating network, broadcast, and usable host ranges
- Cisco router and switch basic configuration (hostname, passwords, interfaces, SVI)
- Static IP, subnet mask, and default gateway configuration
- Testing with `ping` and troubleshooting



## 🌐 Topology


```
PC-A ── LAN-A Switch ── G0/0 ┐
                             ├── CustomerRouter ── S0/1/0 ══ S0/1/0 ── ISPRouter ── G0/0 ── ISPSwitch ── ISP Workstation / ISP Server
PC-B ── LAN-B Switch ── G0/1 ┘          (209.165.201.0/30)
```

The ISP side is pre-configured in the activity. This lab covers the **Customer** side.

## 🌐 Requirements

| Item | Requirement |
|------|-------------|
| Network to subnet | `192.168.0.0/24` |
| LAN-A | At least **50 hosts** |
| LAN-B | At least **40 hosts** |
| Future growth | At least **2 extra unused subnets** |
| Mask rule | **No VLSM**: all subnets use the same mask |

## 🌐 Subnetting Design

**Step 1: How many subnets?** LAN-A + LAN-B + 2 spare = **4 subnets** minimum.

**Step 2: How many hosts?** The largest subnet needs **50 hosts**.

**Step 3: Compare masks**

| Prefix | Mask | Subnets | Usable hosts | Meets 50 hosts? | Meets 4 subnets? |
|--------|------|:-------:|:------------:|:---------------:|:----------------:|
| `/25` | 255.255.255.128 | 2 | 126 | Yes | No |
| **`/26`** | **255.255.255.192** | **4** | **62** | **Yes** | **Yes** |
| `/27` | 255.255.255.224 | 8 | 30 | No | Yes |
| `/28` | 255.255.255.240 | 16 | 14 | No | Yes |
| `/29` | 255.255.255.248 | 32 | 6 | No | Yes |
| `/30` | 255.255.255.252 | 64 | 2 | No | Yes |

**Result: `/26`.** 6 host bits give 2⁶ − 2 = 62 hosts, and 2 borrowed bits give 2² = 4 subnets. Magic number = 256 − 192 = **64**.

### Subnet Table

| # | Subnet address | Mask | Usable range | Broadcast | Use |
|---|----------------|------|--------------|-----------|-----|
| 1 | `192.168.0.0/26` | 255.255.255.192 | `.1` - `.62` | `.63` | **LAN-A** |
| 2 | `192.168.0.64/26` | 255.255.255.192 | `.65` - `.126` | `.127` | **LAN-B** |
| 3 | `192.168.0.128/26` | 255.255.255.192 | `.129` - `.190` | `.191` | Future |
| 4 | `192.168.0.192/26` | 255.255.255.192 | `.193` - `.254` | `.255` | Future |

## 🌐 Addressing Table

Rule used: router = **first** host, switch = **second** host, PC = **last** host.

| Device | Interface | IP address | Subnet mask | Default gateway |
|--------|-----------|------------|-------------|-----------------|
| CustomerRouter | G0/0 | 192.168.0.1 | 255.255.255.192 | N/A |
| CustomerRouter | G0/1 | 192.168.0.65 | 255.255.255.192 | N/A |
| CustomerRouter | S0/1/0 | 209.165.201.2 | 255.255.255.252 | N/A |
| LAN-A Switch | VLAN1 | 192.168.0.2 | 255.255.255.192 | 192.168.0.1 |
| LAN-B Switch | VLAN1 | 192.168.0.66 | 255.255.255.192 | 192.168.0.65 |
| PC-A | NIC | 192.168.0.62 | 255.255.255.192 | 192.168.0.1 |
| PC-B | NIC | 192.168.0.126 | 255.255.255.192 | 192.168.0.65 |
| ISPRouter | G0/0 | 209.165.200.225 | 255.255.255.224 | N/A |
| ISPRouter | S0/1/0 | 209.165.201.1 | 255.255.255.252 | N/A |
| ISPSwitch | VLAN1 | 209.165.200.226 | 255.255.255.224 | 209.165.200.225 |
| ISP Workstation | NIC | 209.165.200.235 | 255.255.255.224 | 209.165.200.225 |
| ISP Server | NIC | 209.165.200.240 | 255.255.255.224 | 209.165.200.225 |

> G0/0 connects to the LAN-A switch and G0/1 to the LAN-B switch.

## 🌐 Configuration Files

| Device | File |
|--------|------|
| CustomerRouter | [`configs/CustomerRouter.txt`](configs/CustomerRouter.txt) |
| LAN-A Switch | [`configs/LAN-A-Switch.txt`](configs/LAN-A-Switch.txt) |
| LAN-B Switch | [`configs/LAN-B-Switch.txt`](configs/LAN-B-Switch.txt) |

PCs are set to **static IP** (Desktop → IP Configuration) using the addressing table above.

## 🌐 Verification

| Test | From → To | Command | Result |
|------|-----------|---------|--------|
| 1 | PC-A → gateway | `ping 192.168.0.1` | Success |
| 2 | PC-B → gateway | `ping 192.168.0.65` | Success |
| 3 | PC-A → PC-B | `ping 192.168.0.126` | Success |

```
CustomerRouter# show ip interface brief
```

Expected: `GigabitEthernet0/0` = 192.168.0.1 and `GigabitEthernet0/1` = 192.168.0.65, both **up/up**.



## 🌐 Troubleshooting Checklist

- Subnet mask is `255.255.255.192` on **every** device (not `.0`).
- Default gateway matches that LAN's router interface (`.1` for LAN-A, `.65` for LAN-B).
- Router interfaces have `no shutdown`.
- Each router interface is cabled to the correct LAN switch.
- The first ping can time out while ARP resolves. Ping again.

## 🌐 Key Takeaways

- **Host bits** decide hosts per subnet (2^h − 2). **Borrowed bits** decide the number of subnets (2^n).
- The **magic number** (256 − mask octet) gives the network increments: 0, 64, 128, 192.
- Pick the mask that satisfies **both** the host and subnet requirements.
- Plan **spare subnets** for future growth.

## 🌐 Tools

- Cisco Packet Tracer
- Cisco IOS CLI

> Lab passwords in the config files (`Class123`, `Cisco123`) are from the activity and are for lab use only.

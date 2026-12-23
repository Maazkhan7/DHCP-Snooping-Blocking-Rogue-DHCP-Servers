<div align="center">

# 🛡️ DHCP Snooping: Blocking Rogue DHCP Servers
### Trusted vs Untrusted Ports, Binding Table, Rate Limiting and DAI – Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-blue?style=for-the-badge)
![CCNA](https://img.shields.io/badge/CCNA-CCNP-orange?style=for-the-badge)
![DHCP Snooping](https://img.shields.io/badge/Layer%202-DHCP%20Snooping-red?style=for-the-badge)
![Switching](https://img.shields.io/badge/Topic-Switching-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Topology](#-topology)
4. [Addressing Plan](#-addressing-plan)
5. [Theory: DHCP Attacks and DHCP Snooping](#-theory-dhcp-attacks-and-dhcp-snooping)
6. [Configuration](#-configuration)
7. [Stage-by-Stage Testing and Verification](#-stage-by-stage-testing-and-verification)
8. [Before vs After](#-before-vs-after)
9. [Key Takeaways](#-key-takeaways)
10. [Troubleshooting & Best Practices](#-troubleshooting--best-practices)
11. [Possible Improvements](#-possible-improvements)
12. [Files in this Repository](#-files-in-this-repository)
13. [Author](#-author)

---

## 🎯 Project Overview

DHCP has no built-in authentication. A client accepts the **first valid offer** it receives, so any device that runs a DHCP server can hand out wrong addresses, gateways or DNS settings. This is called a **rogue DHCP server** (DHCP spoofing) attack.

In this lab, a Cisco **2950-24** switch (`Switch0`) connects:

- the **company DHCP server** on **Fa0/24**,
- an **attacker DHCP server** on **Fa0/23**,
- three DHCP clients (**PC0, PC1, PC2**) on **Fa0/1 – Fa0/3**.

The attack is shown first, then **DHCP snooping** is enabled to block it. Rate limiting and Dynamic ARP Inspection (DAI) are added as extra hardening.

| Item | Detail |
|---|---|
| Platform | Cisco Packet Tracer |
| Devices | 1 × 2950-24 switch, 2 × Server-PT, 3 × PC-PT |
| Protected VLAN | VLAN 1 |
| Trusted port | **Fa0/24** (company DHCP server) |
| Untrusted ports | Fa0/1 – Fa0/3 (clients) and **Fa0/23 (attacker)** |
| Rate limit | 10 packets per second on Fa0/1 – Fa0/3 |
| Extra | Dynamic ARP Inspection on VLAN 1 |

---

## 🎯 Objectives

- ✅ Show how a rogue DHCP server hijacks client addressing
- ✅ Enable DHCP snooping on a VLAN
- ✅ Trust only the legitimate DHCP server port
- ✅ Prove that the rogue server's offers are blocked
- ✅ Read the snooping binding table and database
- ✅ Add a DHCP rate limit on client ports
- ✅ Enable Dynamic ARP Inspection on the same VLAN

---

## 🗺️ Topology

```
   ┌──────────────────────────┐                    ┌──────────────────┐
   │ Company DHCP-SERVER      │                    │ PC0  (DHCP)      │
   │ 192.168.1.1              │                    └────────┬─────────┘
   └────────────┬─────────────┘                             │ Fa0/1
                │ Fa0/24  ✅ TRUSTED                         │
                │                                    ┌──────┴───────┐       ┌──────────────────┐
                └────────────────────────────────────┤   Switch0    ├───────┤ PC1  (DHCP)      │
                                                     │  2950-24     │ Fa0/2 └──────────────────┘
                ┌────────────────────────────────────┤              │
                │ Fa0/23  ❌ UNTRUSTED               └──────┬───────┘       ┌──────────────────┐
   ┌────────────┴─────────────┐                             │ Fa0/3         │ PC2  (DHCP)      │
   │ ATTACKER-dhcp-server     │                             └───────────────┤                  │
   │ 100.0.0.1                │                                             └──────────────────┘
   └──────────────────────────┘
```

![Topology](topology.png)

---

## 🧾 Addressing Plan

| Device | Port | Role | Address |
|---|---|---|---|
| Company DHCP-SERVER | Fa0/24 | Legitimate DHCP server (**trusted**) | 192.168.1.1 |
| ATTACKER-dhcp-server | Fa0/23 | Rogue DHCP server (**untrusted**) | 100.0.0.1 (shown as 100.100.100.1 in one diagram) |
| PC0 | Fa0/1 | DHCP client | 192.168.1.2 from the company server |
| PC1 | Fa0/2 | DHCP client | 192.168.1.3 from the company server |
| PC2 | Fa0/3 | DHCP client | 192.168.1.4 from the company server |

### Networks handed out

| DHCP server | Network | Mask |
|---|---|---|
| Company server | 192.168.1.0 | 255.255.255.0 |
| Attacker (rogue) | 100.0.0.0 | 255.0.0.0 |

> The client port-to-address mapping can change between runs, because DHCP assigns addresses in the order requests arrive. See the binding tables in Stage 6 and Stage 8.

---

## 📚 Theory: DHCP Attacks and DHCP Snooping

### DHCP in four messages (DORA)

| Step | Message | From → To |
|---|---|---|
| 1 | **D**iscover | Client → broadcast |
| 2 | **O**ffer | Server → client |
| 3 | **R**equest | Client → server |
| 4 | **A**cknowledge | Server → client |

### Attacks against DHCP

| Attack | How it works | Effect |
|---|---|---|
| **Rogue DHCP server** (spoofing) | An attacker answers DHCP requests with its own offers | Clients get a wrong address, gateway or DNS. Enables man-in-the-middle. |
| **DHCP starvation** | An attacker floods Discover messages with fake MAC addresses | The pool is exhausted and real clients get nothing. |

### How DHCP snooping defends

| Feature | What it does |
|---|---|
| **Trusted ports** | Can send DHCP server messages (Offer, Ack). Use for the real DHCP server and uplinks. |
| **Untrusted ports** (default) | Server messages (Offer, Ack, Nak) are **dropped**. Use for clients and everything else. |
| **Binding table** | Records MAC, IP, lease, VLAN and port for every client that got an address through snooping |
| **Rate limit** | Caps DHCP packets per second on a port. Stops starvation floods. On real IOS, exceeding the limit err-disables the port. |
| **Hardware address check** | Verifies that the client hardware address in the DHCP packet matches the source MAC |
| **Option 82** | The switch can insert relay information into DHCP requests |
| **Database agent** | Saves the binding table to flash or the network so it survives a reload |

> 💡 The binding table is also the source of truth for **Dynamic ARP Inspection (DAI)** and **IP Source Guard**.

---

## ⚙️ Configuration

### 🔹 DHCP snooping (core of the lab)

```cisco
Switch(config)# ip dhcp snooping
Switch(config)# ip dhcp snooping vlan 1

! Trust ONLY the legitimate DHCP server port
Switch(config)# interface fastEthernet 0/24
Switch(config-if)# ip dhcp snooping trust
```

### 🔹 Rate limiting on client ports

```cisco
Switch(config)# interface range fastEthernet 0/1 - 3
Switch(config-if-range)# ip dhcp snooping limit rate 10
```

### 🔹 Dynamic ARP Inspection (as configured in the lab)

```cisco
Switch(config)# ip arp inspection vlan 1

Switch(config)# interface range fastEthernet 0/1 - 3
Switch(config-if-range)# ip arp inspection trust
```

> ⚠️ **Design note:** `ip arp inspection trust` was applied to the **client** ports Fa0/1 – Fa0/3. A trusted DAI port is **not inspected**, so this leaves the client ports unprotected against ARP spoofing. See [Possible Improvements](#-possible-improvements) for the recommended trust layout.

---

## ✅ Stage-by-Stage Testing and Verification

### 🧪 Stage 1: Normal operation

The annotated topology shows the DHCP exchange between the clients, the switch and the company server (steps 1 to 3), with the note that the company server works normally, **but if it goes down the attacker server will become active**.

| Observation | Meaning |
|---|---|
| Clients and company server exchange DHCP messages through the switch | Normal addressing |
| Attacker server is also connected and listening | Ready to answer any DHCP request it can reach |

---

### 🧪 Stage 2: The attack (company server offline, no snooping)

The company server's link is down (red markers on Fa0/24). The three clients now receive:

```text
PC0   DHCP request successful.   IPv4 Address: 100.0.0.1   Subnet Mask: 255.0.0.0
PC1   DHCP request successful.   IPv4 Address: 100.0.0.2   Subnet Mask: 255.0.0.0
PC2   DHCP request successful.   IPv4 Address: 100.0.0.3   Subnet Mask: 255.0.0.0
```

| Observation | Meaning |
|---|---|
| `DHCP request successful` | The clients accepted the offers |
| `100.0.0.x / 255.0.0.0` | The addresses come from the **attacker's** pool, not from the company network |
| Wrong network and mask | Clients can no longer reach company resources, and an attacker could also push a malicious gateway or DNS |

❌ **Result:** without snooping, the rogue server wins as soon as the real server is unavailable.

---

### 🧪 Stage 3: Enable DHCP snooping, company server online

```text
PC0   DHCP request successful.   IPv4 Address: 192.168.1.2   Subnet Mask: 255.255.255.0
PC1   DHCP request successful.   IPv4 Address: 192.168.1.3   Subnet Mask: 255.255.255.0
PC2   DHCP request successful.   IPv4 Address: 192.168.1.4   Subnet Mask: 255.255.255.0
```

| Observation | Meaning |
|---|---|
| Addresses are in 192.168.1.0/24 | The clients got their settings from the **company** server |
| Fa0/24 is trusted | The company server's offers are allowed through |

---

### 🧪 Stage 4: Snooping on, company server offline again

```text
PC0   DHCP request failed.
PC1   DHCP request failed.
PC2   Requesting IP Address
```

| Observation | Meaning |
|---|---|
| `DHCP request failed` | No valid offer reached the clients |
| The attacker is still connected | Its offers arrive on **untrusted** Fa0/23 and are **dropped** by the switch |
| `Requesting IP Address` (PC2) | The client is still retrying |

✅ **Result:** DHCP snooping blocks the rogue server. The clients get **nothing** instead of wrong settings.

---

### 🧪 Stage 5: Company server restored

```text
PC0   DHCP request successful.   IPv4 Address: 192.168.1.2   Subnet Mask: 255.255.255.0
PC1   DHCP request successful.   IPv4 Address: 192.168.1.3   Subnet Mask: 255.255.255.0
PC2   DHCP request successful.   IPv4 Address: 192.168.1.4   Subnet Mask: 255.255.255.0
```

✅ **Result:** service recovers normally, and the clients are back on the company network.

---

### 🧪 Stage 6: Snooping status and binding table

```text
Switch#show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  ------------------
00:03:E4:C1:14:93   192.168.1.3      86400       dhcp-snooping  1     FastEthernet0/2
00:05:5E:27:8A:DB   192.168.1.4      86400       dhcp-snooping  1     FastEthernet0/3
00:06:2A:E0:8B:54   192.168.1.2      86400       dhcp-snooping  1     FastEthernet0/1
Total number of bindings: 3

Switch#show ip dhcp snooping
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs:
1
Insertion of option 82 is enabled
Option 82 on untrusted port is not allowed
Verification of hwaddr field is enabled
Interface                  Trusted    Rate limit (pps)
------------------------   -------    ----------------
FastEthernet0/24           yes        unlimited
FastEthernet0/23           no         unlimited
FastEthernet0/2            no         unlimited
FastEthernet0/3            no         unlimited
FastEthernet0/1            no         unlimited
```

| Line | Meaning |
|---|---|
| `DHCP snooping is enabled` | The feature is active |
| `configured on following VLANs: 1` | VLAN 1 is protected |
| `Insertion of option 82 is enabled` | The switch inserts relay information into client requests |
| `Option 82 on untrusted port is not allowed` | Requests that already carry option 82 from untrusted ports are dropped |
| `Verification of hwaddr field is enabled` | The client hardware address must match the source MAC |
| `Fa0/24 yes` | The **only trusted port**: the company server |
| `Fa0/23 no` | The attacker's port is **untrusted** |
| `Fa0/1 – Fa0/3 no` | Client ports are untrusted (the default) |
| Rate limit `unlimited` | No rate limit applied yet at this stage |
| `Total number of bindings: 3` | One entry per client, created from the legitimate DHCP exchange |
| `Lease 86400` | 24-hour lease |
| `Type dhcp-snooping` | Learned dynamically by snooping |

---

### 🧪 Stage 7: Snooping database

```text
Switch#show ip dhcp snooping database
Agent URL :
Write delay Timer : 300 seconds
Abort Timer :

Agent Running : No
Delay Timer Expiry : Not Running
Abort Timer Expiry : Not Running

Last Succeded Time : None
Last Failed Time : None
Last Failed Reason : No failure recorded.

Total Attempts       :       11   Startup Failures :        0
Successful Transfers :        0   Failed Transfers :        0
Successful Reads     :        0   Failed Reads     :        0
Successful Writes    :       11   Failed Writes    :        0
Media Failures       :        0
```

| Line | Meaning |
|---|---|
| `Agent URL :` (empty) | **No database agent is configured**, so bindings are not saved to flash or a server |
| `Agent Running : No` | Nothing is writing the bindings out |
| `Write delay Timer 300 seconds` | The default delay before a write |
| `Failed Writes / Failed Transfers 0` | No errors recorded |

> 📝 Without a database agent, the binding table is lost on reload. Clients keep their leases, but DAI and IP Source Guard have no bindings to check until the clients renew.

---

### 🧪 Stage 8: Rate limit applied, bindings after renewal

```text
Switch#show ip dhcp snooping
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs:
1
Interface                  Trusted    Rate limit (pps)
------------------------   -------    ----------------
FastEthernet0/3            no         10
FastEthernet0/2            no         10
FastEthernet0/23           no         unlimited
FastEthernet0/24           yes        unlimited
FastEthernet0/1            no         10

Switch#show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  ------------------
00:03:E4:C1:14:93   192.168.1.2      86400       dhcp-snooping  1     FastEthernet0/2
00:06:2A:E0:8B:54   192.168.1.3      86400       dhcp-snooping  1     FastEthernet0/1
00:05:5E:27:8A:DB   192.168.1.4      86400       dhcp-snooping  1     FastEthernet0/3
Total number of bindings: 3
```

| Line | Meaning |
|---|---|
| `Fa0/1 – Fa0/3 rate limit 10` | Each client port may send at most 10 DHCP packets per second |
| `Fa0/23 / Fa0/24 unlimited` | The attacker port and the server port have no limit set |
| Binding for `Fa0/2` is now `192.168.1.2` (was `192.168.1.3`) | Clients re-requested and received addresses in a different order |
| `Total number of bindings: 3` | The table was rebuilt for all three clients |

---

### 🧪 Stage 9: Running configuration

```text
ip arp inspection vlan 1
!
ip dhcp snooping vlan 1
ip dhcp snooping
!
interface FastEthernet0/1
 ip arp inspection trust
 ip dhcp snooping limit rate 10
!
interface FastEthernet0/2
 ip arp inspection trust
 ip dhcp snooping limit rate 10
!
interface FastEthernet0/3
 ip arp inspection trust
 ip dhcp snooping limit rate 10
!
interface FastEthernet0/4
!
interface FastEthernet0/5
```

| Line | Meaning |
|---|---|
| `ip dhcp snooping` + `ip dhcp snooping vlan 1` | DHCP snooping is on for VLAN 1 |
| `ip arp inspection vlan 1` | DAI is on for VLAN 1 |
| `ip dhcp snooping limit rate 10` | Rate limit on the three client ports |
| `ip arp inspection trust` on Fa0/1 – Fa0/3 | ⚠️ The client ports are **trusted for ARP**, so DAI does not inspect them |
| Fa0/4 and above have no config | Unused ports are still open and in VLAN 1 |

---

## 🔍 Before vs After

| Scenario | Snooping | Company server | Result for the clients |
|---|---|---|---|
| Attack | ❌ Off | Offline | Addresses from the **attacker** (100.0.0.x) |
| Protected | ✅ On, Fa0/24 trusted | Online | Addresses from the company server (192.168.1.x) |
| Protected | ✅ On, Fa0/24 trusted | Offline | **DHCP request failed**. The rogue offers are dropped. |
| Recovered | ✅ On | Back online | Normal addresses return, bindings are rebuilt |

---

## 🏆 Key Takeaways

| # | Takeaway |
|---|---|
| 1 | DHCP has no authentication. A client accepts the first valid offer. |
| 2 | A rogue DHCP server can place clients in the wrong network, or push a malicious gateway or DNS. |
| 3 | DHCP snooping drops server messages that arrive on **untrusted** ports. |
| 4 | **Trust only** the DHCP server port and uplinks. Everything else stays untrusted. |
| 5 | Snooping builds the **binding table** (MAC, IP, lease, VLAN, port) automatically. |
| 6 | **Rate limiting** protects against DHCP starvation floods. |
| 7 | Configure a **database agent** so the bindings survive a reload. |
| 8 | The binding table is the foundation for DAI and IP Source Guard. |
| 9 | Testing means breaking things on purpose: turn the real server off and prove that the attacker no longer wins. |

---

## 🛠️ Troubleshooting & Best Practices

| Problem | Likely Cause | Fix |
|---|---|---|
| Clients get no address after enabling snooping | The real DHCP server port is not trusted | `ip dhcp snooping trust` on the server port or uplink |
| Clients behind a second switch get nothing | The uplink between switches is untrusted | Trust the uplink port |
| Port goes err-disabled | DHCP rate limit exceeded (real IOS) | Raise the limit, or `errdisable recovery cause dhcp-rate-limit` |
| Bindings empty after a reload | No database agent | `ip dhcp snooping database flash:dhcp-snooping.db` |
| Server behind a router drops requests | Option 82 inserted by the switch | `no ip dhcp snooping information option` (or trust option 82 on the relay) |
| Static-IP devices blocked by DAI | No binding for them | Trust their port or use an ARP ACL |

**Useful commands**

```cisco
show ip dhcp snooping
show ip dhcp snooping binding
show ip dhcp snooping database
show ip arp inspection
show running-config | include snooping
```

**Best practices**
- Enable snooping on **every** user VLAN.
- Trust only the DHCP server port and inter-switch uplinks.
- Add a rate limit (about 10 to 15 pps) on access ports.
- Save the binding table with a database agent.
- Shut down unused ports and combine with **port security**.

---

## 🚀 Possible Improvements

| Idea | Benefit |
|---|---|
| **Fix the DAI trust layout:** trust Fa0/24 (the server) and leave Fa0/1 – Fa0/3 untrusted | DAI then actually inspects the client ports against the binding table |
| Configure a **database agent** | Bindings survive reloads |
| Add **IP Source Guard** (`ip verify source`) | Blocks spoofed source IPs on client ports |
| Test with **both servers online** | Shows the race between the real and the rogue server, and that snooping still blocks the rogue one |
| Add a **DHCP starvation test** | Show the rate limit working |
| Add **port security** on the client ports | Limits MAC flooding |
| Shut down unused ports | Smaller attack surface |

---

## 📁 Files in this Repository

| File | Description |
|---|---|
| `dhcp-snooping.pkt` | Packet Tracer lab file |
| `topology.png` | Topology with the full configuration box |
| `01-normal-operation.png` | Annotated DHCP exchange |
| `02-rogue-server-attack.png` | Clients on the attacker's network (no snooping) |
| `03-snooping-enabled.png` | Clients with correct addresses (snooping on) |
| `04-attacker-blocked.png` | DHCP request failed with the company server offline |
| `05-server-restored.png` | Clients recovered after the server is back |
| `06-snooping-verification.png` | `show ip dhcp snooping` and binding table |
| `07-snooping-database.png` | `show ip dhcp snooping database` |
| `08-rate-limit-and-bindings.png` | Rate limit and rebuilt bindings |
| `09-running-config.png` | Running config with snooping and DAI |
| `README.md` | This documentation |

---

## 📸 Screenshots

**Normal operation**

![Normal operation](01-normal-operation.png)

**Rogue server attack**

![Rogue server attack](02-rogue-server-attack.png)

**Snooping enabled**

![Snooping enabled](03-snooping-enabled.png)

**Attacker blocked**

![Attacker blocked](04-attacker-blocked.png)

**Server restored**

![Server restored](05-server-restored.png)

**Snooping verification**

![Snooping verification](06-snooping-verification.png)

**Snooping database**

![Snooping database](07-snooping-database.png)

**Rate limit and bindings**

![Rate limit and bindings](08-rate-limit-and-bindings.png)

**Running config**

![Running config](09-running-config.png)

---

## 👤 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network & NOC Engineer

![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)

⭐ If this lab helped you, please star the repository!

</div>

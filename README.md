<div align="center">

# Six Branches, 24 VLANs, One PAT Address (EIGRP)

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-EIGRP-2ea44f)

</div>

---

## Overview

A bigger EIGRP design: six branches with 24 VLANs reach the web server through one ISP router and one translated address.

| Item | Detail |
|---|---|
| **Lab date** | 20 February 2026 |
| **Routing** | EIGRP AS 100 |
| **Branches** | 6, each with a multilayer switch and 2 access switches |
| **VLANs** | 24 (192.168.1.0 to 192.168.24.0) |
| **Edge** | PAT overload to 200.100.100.1 |
| **Management** | SSH with two users, and Telnet |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Verification

### Route table first part

Connected links, Null0 summaries and the first LANs.

![Route table first part](01-route-table-first-part.png)

### Route table all LANs

The remaining LANs, split over the two serial links.

![Route table all LANs](02-route-table-all-lans.png)

### Route table continued

The same table, continued.

![Route table continued](03-route-table-continued.png)

### Access list 24 VLANs

ACL 1 permits all 24 VLANs and counts the matches.

![Access list 24 VLANs](04-access-list-24-vlans.png)

### PAT translations

Many hosts use the same source port, so PAT gives each one a new port.

![PAT translations](05-pat-translations.png)

### NAT statistics

31 hits and 51 misses.

![NAT statistics](06-nat-statistics.png)

### Ping server and branch

Ping to the server and to another branch.

![Ping server and branch](07-ping-server-and-branch.png)

### Web page

The web page from a branch PC.

![Web page](08-web-page.png)

### Web page second PC

The page from a second PC.

![Web page second PC](09-web-page-second-pc.png)

### Web page third PC

The page from a third PC.

![Web page third PC](10-web-page-third-pc.png)

### SSH user1

SSH session of user1.

![SSH user1](11-ssh-user1.png)

### SSH user2

user2 logs in while user1 is still connected.

![SSH user2](12-ssh-user2.png)

### Telnet running config

Telnet login and `show running-config`.

![Telnet running config](13-telnet-running-config.png)

## Key Takeaways

- PAT scales: 24 VLANs behind a single address.
- Consistent addressing (VLAN 10 = 192.168.1.0, VLAN 20 = 192.168.2.0) keeps a large network readable.
- Separate local users make it clear who is connected in `show ssh`.

## Files

| File | Description |
|---|---|
| `Six-Branch-EIGRP-Network-24-VLANs-Behind-One-PAT-Address.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-route-table-first-part.png` to `13-telnet-running-config.png` | Verification screenshots |

*Lab completed on 20 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>

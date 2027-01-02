# VIT Chennai Enterprise Network

A Cisco Packet Tracer enterprise LAN simulation demonstrating department-based VLAN segmentation, router-on-a-stick inter-VLAN routing, centralized network services, department access-control policies, switch hardening, secure remote administration, and network monitoring.

## Network topology

![VIT Chennai Enterprise Network topology](screenshots/network-topology.jpg)

**Editable Packet Tracer simulation:** [Download the .pkt file](packet-tracer/VIT_Chennai_Enterprise_Network.pkt)

> The topology image and Packet Tracer file currently in this repository may represent an earlier project revision. Upload the latest locally saved simulation to replace the older .pkt file.

## Overview

The simulated enterprise has four departments connected through two Layer-2 access switches and a Cisco 2911 router. A centralized Server-PT provides DHCP, DNS, HTTP, FTP, and Syslog services. PC12 is used as an SNMP management station for read-only polling of the infrastructure devices.

### Devices

- **Router1 (Cisco 2911):** Router-on-a-stick inter-VLAN routing, DHCP relay, extended ACL enforcement, SSH, Syslog forwarding, and SNMP agent.
- **Switch2 (Cisco 2960):** HR and Finance access ports, VLAN trunks, port security, spanning-tree edge protections, SSH, Syslog forwarding, and SNMP agent.
- **Switch3 (Cisco 2960):** Engineering and Administration access ports plus Server1, VLAN trunking, port security, spanning-tree edge protections, SSH, Syslog forwarding, and SNMP agent.
- **Server1:** Central DHCP, DNS, HTTP, FTP, and Syslog services.
- **Clients:** Eight PCs, two per department. PC12 also runs Packet Tracer's MIB Browser for SNMP queries.

## VLAN and IPv4 plan

All VLANs use a /24 subnet (subnet mask 255.255.255.0).

| Department / purpose | VLAN | Network | Default gateway |
|---|---:|---|---|
| HR | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Finance | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Engineering | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Administration | 40 | 192.168.40.0/24 | 192.168.40.1 |
| Server | 50 | 192.168.50.0/24 | 192.168.50.1 |
| Unused switch ports | 999 | No user subnet | Not applicable |

### Management addressing

| Device | VLAN 50 management address |
|---|---|
| Router1 | 192.168.50.1 |
| Switch2 (SW2) | 192.168.50.2 |
| Switch3 (SW3) | 192.168.50.3 |
| Server1 | 192.168.50.10 |

### Server and DHCP

Server1 uses static address 192.168.50.10/24, gateway 192.168.50.1, and provides DNS, DHCP, HTTP, FTP, and Syslog services. Department DHCP pools reserve host addresses .1–.20; department clients receive addresses from the remaining pool. Router1 relays DHCP requests from VLANs 10, 20, 30, and 40 to Server1 at 192.168.50.10. VLAN 50 is directly connected to the DHCP server.

Example DHCP leases observed during testing included PC8 192.168.10.21, PC10 192.168.20.21, and PC12 192.168.30.22. DHCP leases can vary with request order and renewal history.

## Implemented features

### VLAN segmentation, trunking, and inter-VLAN routing

Five VLANs separate the four departments and server network. Access ports are assigned to the appropriate VLAN. The inter-switch link and router-facing switch link carry the VLANs as 802.1Q trunks.

Router-on-a-stick is configured on Router1's GigabitEthernet0/0:

| Subinterface | VLAN | Gateway |
|---|---:|---|
| G0/0.10 | 10 | 192.168.10.1/24 |
| G0/0.20 | 20 | 192.168.20.1/24 |
| G0/0.30 | 30 | 192.168.30.1/24 |
| G0/0.40 | 40 | 192.168.40.1/24 |
| G0/0.50 | 50 | 192.168.50.1/24 |

### Centralized network services

- **DHCP:** Server1 assigns addresses to department clients. Router1 relays requests from the remote department VLANs.
- **DNS:** The A record server.enterprise.local resolves to 192.168.50.10.
- **HTTP:** Server1 hosts a customized enterprise welcome page.
- **FTP:** Server1 supports lab file-transfer tests. FTP is included for simulation/learning purposes; use a secure alternative in production.
- **Syslog:** Router1, SW2, and SW3 forward event messages to Server1 at 192.168.50.10. The Server1 Syslog event table was verified to contain messages from all three device management addresses.

### ACL-based department restrictions

Two extended ACLs are applied inbound on Router1 subinterfaces:

| ACL | Applied inbound on | Policy |
|---|---|---|
| 101 | G0/0.10 (HR) | Deny IP from 192.168.10.0/24 to 192.168.20.0/24; permit other IP traffic |
| 102 | G0/0.20 (Finance) | Deny IP from 192.168.20.0/24 to 192.168.40.0/24; permit other IP traffic |

These are broad IP restrictions between the specified source and destination subnets, not service-specific rules. Other traffic is permitted by the trailing permit-ip-any-any entries.

### Switch access-layer hardening

Both 2960 switches have the following controls on their nine endpoint-facing ports (four department PCs on SW2; Server1 and four PCs on SW3):

- **Port security:** Sticky MAC learning, maximum one secure MAC address per endpoint port, and violation mode restrict.
- **PortFast:** Enabled on endpoint-facing ports to avoid the normal spanning-tree listening/learning delay for directly connected end devices.
- **BPDU Guard:** Enabled on endpoint-facing ports to protect against unexpected bridge protocol data units on edge ports.
- **Unused-port isolation:** Unused FastEthernet ports Fa0/7–Fa0/24 and GigabitEthernet ports Gi0/1–Gi0/2 are assigned to VLAN 999 (UNUSED_PORTS) and administratively shut down on both switches. Active access ports and trunk ports are left enabled.

### Secure remote administration

SSH version 2 is configured on Router1, SW2, and SW3. VTY lines use local user authentication and accept SSH rather than Telnet. Remote SSH login was tested from PC12 to each device.

No device passwords, password hashes, or SNMP community values are published in this repository. The lab uses SNMPv2c for Packet Tracer compatibility; its community string is not encrypted and must not be reused in production.

### SNMP monitoring

SNMP read-only access (SNMPv2c) is configured on Router1, SW2, and SW3. PC12's Packet Tracer MIB Browser successfully queried each device:

| Device | Target | sysName.0 response | sysUpTime.0 response |
|---|---|---|---|
| Router1 | 192.168.50.1 | R1 | 16 h 38 min 16 s (observed) |
| SW2 | 192.168.50.2 | SW2 | 16 h 37 min 22 s (observed) |
| SW3 | 192.168.50.3 | SW3 | 16 h 36 min 32 s (observed) |

The queries used standard MIB-II objects: sysName.0 (OID 1.3.6.1.2.1.1.5.0) and sysUpTime.0 (OID 1.3.6.1.2.1.1.3.0). Uptime values are snapshots from the test session, not fixed device properties. This demonstrates successful SNMP polling from the MIB Browser; it is not a continuous dashboard or alerting platform.

## Validation results

| Test | Observed result |
|---|---|
| Same-VLAN client connectivity | Successful |
| Inter-VLAN routing before ACL restrictions | Successful |
| HR → Finance after ACL 101 | Blocked |
| Finance → Administration after ACL 102 | Blocked |
| Department client access to Server1 where permitted | Successful |
| DHCP requests from department VLANs | Successful |
| DNS lookup server.enterprise.local | Resolved to 192.168.50.10 |
| HTTP page and FTP transfer tests | Previously tested successfully |
| SSH from PC12 to Router1, SW2, and SW3 | Successful |
| Syslog messages from Router1, SW2, and SW3 | Received by Server1 |
| SNMP sysName.0 queries to all three devices | Returned R1, SW2, and SW3 |
| SNMP sysUpTime.0 queries to all three devices | Returned TimeTicks values |
| Final PC12 ping to Engineering gateway | 4/4 replies |
| Final PC12 ping to Server1 | 4/4 replies |
| Final PC12 DNS lookup | Resolved correctly to 192.168.50.10 |

Some initial ping attempts during the lab showed a first-packet timeout followed by successful replies, consistent with address-resolution activity in the simulation.

## Repository layout

```
.
├── README.md
├── docs/
│   ├── addressing-and-vlans.md
│   ├── acl-policy.md
│   ├── implementation-and-testing.md
│   └── security-and-monitoring.md
├── screenshots/
│   ├── README.md
│   └── network-topology.jpg
└── packet-tracer/
    ├── README.md
    └── VIT_Chennai_Enterprise_Network.pkt
```

## Open the simulation

1. Install Cisco Packet Tracer.
2. Download VIT_Chennai_Enterprise_Network.pkt from the packet-tracer folder.
3. Open the file in Packet Tracer and inspect the topology and device configurations.

## Potential future improvements

- Replace broad subnet ACLs with service-specific least-privilege rules and add explicit policy tests.
- Use SNMPv3 authentication and encryption where supported.
- Add a dedicated monitoring platform/dashboard and alerting for sustained telemetry collection.
- Replace FTP with a secure file-transfer protocol in a real deployment.
- Add redundancy (for example, a second router or switch path) and test failover.
- Add screenshots for the new SSH, Syslog, SNMP, and switch-hardening tests.

## Disclaimer

This is an educational network simulation in Cisco Packet Tracer. The configuration and test results describe the simulated lab and are not a production deployment.

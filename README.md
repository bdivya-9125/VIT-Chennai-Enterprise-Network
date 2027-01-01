# VIT Chennai Enterprise Network

A Cisco Packet Tracer enterprise LAN simulation demonstrating department-based VLAN segmentation, inter-VLAN routing, centralized network services, and access-control policies.

> **Project status:** The topology, network services, ACL policies, and validation tests were completed in Cisco Packet Tracer. Add the editable Packet Tracer `.pkt` file and final screenshots under the folders shown below so others can download and reproduce the simulation.

## Overview

The simulated enterprise has four departments connected through two Layer-2 access switches and a Cisco 2911 router. A centralized Server-PT provides DHCP, DNS, HTTP, and FTP services.

### Devices

- **Router1:** Cisco 2911; router-on-a-stick inter-VLAN routing, DHCP relay, and ACL enforcement.
- **Switch2:** Cisco 2960; connects HR and Finance clients.
- **Switch3:** Cisco 2960; connects Engineering and Administration clients and Server1.
- **Server1:** Central DHCP, DNS, HTTP, and FTP services.
- **Clients:** Eight PCs, two per department.

## VLAN and IPv4 plan

All VLANs use a /24 subnet (subnet mask `255.255.255.0`).

| Department / purpose | VLAN | Network | Default gateway |
|---|---:|---|---|
| HR | 10 | `192.168.10.0/24` | `192.168.10.1` |
| Finance | 20 | `192.168.20.0/24` | `192.168.20.1` |
| Engineering | 30 | `192.168.30.0/24` | `192.168.30.1` |
| Administration | 40 | `192.168.40.0/24` | `192.168.40.1` |
| Server | 50 | `192.168.50.0/24` | `192.168.50.1` |

### Server and DHCP

Server1 uses static address `192.168.50.10/24`, gateway `192.168.50.1`, and provides DNS, DHCP, HTTP, and FTP services. Department DHCP pools start at host address `.21`; addresses `.1`–`.20` are reserved. Router1 relays DHCP requests from VLANs 10, 20, 30, and 40 to Server1 at `192.168.50.10`. VLAN 50 is directly connected to the DHCP server.

Observed example leases during testing were PC8 `192.168.10.21`, PC10 `192.168.20.21`, PC12 `192.168.30.21`, and PC14 `192.168.40.21`. DHCP leases can vary with request order.

## Implemented features

### VLAN segmentation and trunking

Five VLANs separate department traffic logically. Access ports are assigned to the appropriate department VLAN. The inter-switch link and router-facing switch link carry the VLANs as trunks.

### Inter-VLAN routing

Router-on-a-stick is configured on Router1's GigabitEthernet0/0 using 802.1Q subinterfaces:

| Subinterface | VLAN | Gateway |
|---|---:|---|
| G0/0.10 | 10 | `192.168.10.1/24` |
| G0/0.20 | 20 | `192.168.20.1/24` |
| G0/0.30 | 30 | `192.168.30.1/24` |
| G0/0.40 | 40 | `192.168.40.1/24` |
| G0/0.50 | 50 | `192.168.50.1/24` |

### DNS

Server1 provides the DNS A record `server.enterprise.local` → `192.168.50.10`. Name resolution was tested from HR and Engineering clients using `nslookup`.

### HTTP

The HTTP service is enabled on Server1. Its `index.html` page was customized with an enterprise welcome page and department list. The page was opened from HR and Engineering clients using `http://server.enterprise.local`.

### FTP

FTP is enabled on Server1. FTP login and directory listing succeeded. A server file download and a client file upload (`hr_test.txt`) were both observed to complete successfully.

**Security note:** The FTP credentials used during the demonstration are lab credentials only. Do not reuse them in production or publish real credentials.

### ACL-based department restrictions

Two extended ACLs were configured inbound on the relevant router subinterfaces:

| ACL | Applied inbound on | Policy |
|---|---|---|
| 101 | G0/0.10 (HR) | Deny IP from `192.168.10.0/24` to `192.168.20.0/24`; permit other IP traffic |
| 102 | G0/0.20 (Finance) | Deny IP from `192.168.20.0/24` to `192.168.40.0/24`; permit other IP traffic |

These are broad IP restrictions between the specified source and destination subnets, not service-specific rules. Other traffic is permitted by the trailing `permit ip any any` entries.

## Validation results

| Test | Observed result |
|---|---|
| Same-VLAN client connectivity | Successful |
| Inter-VLAN connectivity before ACL restrictions | Successful |
| HR → Finance after ACL 101 | Blocked |
| HR → Server1 | Successful |
| Finance → Administration after ACL 102 | Blocked |
| Finance → Server1 | Successful |
| Engineering → Finance and Administration | Successful using current DHCP client addresses |
| Engineering → Server1 | Successful |
| DHCP from the four department VLANs | Successful |
| DNS lookup from HR and Engineering | Resolved to `192.168.50.10` |
| HTTP page from HR and Engineering | Loaded |
| FTP login and directory listing | Successful |
| FTP file download and upload | Transfer completion reported |

Some initial ping attempts showed a single timeout followed by successful replies, consistent with initial address resolution in the simulation.

## Repository layout

```text
.
├── README.md
├── docs/
│   ├── addressing-and-vlans.md
│   ├── acl-policy.md
│   └── implementation-and-testing.md
├── screenshots/
│   └── topology.png
└── packet-tracer/
    └── VIT_Chennai_Enterprise_Network.pkt
```

The Packet Tracer file and screenshot should be added to their folders to make this repository fully reproducible.

## Open the simulation

1. Install Cisco Packet Tracer.
2. Download `packet-tracer/VIT_Chennai_Enterprise_Network.pkt` after it is added.
3. Open the file in Packet Tracer and inspect the topology and device configurations.

## Future improvements

- Use service-specific ACLs and least-privilege rules rather than broad subnet-level policies.
- Replace FTP with a secure file-transfer protocol in a real deployment.
- Add switch management security, port security, redundancy, and monitoring.
- Include screenshots of the final topology and service tests.

## Disclaimer

This is an educational network simulation in Cisco Packet Tracer. The configuration and test results describe the simulated lab and are not a production deployment.

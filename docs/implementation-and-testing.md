# Enterprise Network Implementation and Test Notes

## Topology

- Cisco 2911 Router1
- Two Cisco 2960 access switches (SW2 and SW3)
- Eight PCs across HR, Finance, Engineering, and Administration
- One Server-PT device in VLAN 50
- PC12 used as the SNMP MIB Browser workstation

SW2 connects HR and Finance clients. SW3 connects Engineering and Administration clients and Server1. Router1 connects to SW2. SW2 and SW3 are interconnected by an 802.1Q trunk.

## Addressing and services

- VLANs: HR 10, Finance 20, Engineering 30, Administration 40, Server 50; all use /24 subnets.
- Management addresses: Router1 192.168.50.1, SW2 192.168.50.2, SW3 192.168.50.3.
- Server1: 192.168.50.10/24, gateway 192.168.50.1.
- DHCP is hosted on Server1; Router1 relays requests from VLANs 10, 20, 30, and 40.
- DNS record: server.enterprise.local resolves to 192.168.50.10.
- HTTP serves a customized enterprise landing page.
- FTP login, directory listing, file download, and upload were tested earlier in the project.
- Syslog is enabled on Server1. Router1, SW2, and SW3 are configured to send logs to 192.168.50.10.

## Security implementation

### Router ACLs

- ACL 101 is applied inbound on Router1 G0/0.10 and denies traffic from HR (192.168.10.0/24) to Finance (192.168.20.0/24), then permits other IP traffic.
- ACL 102 is applied inbound on Router1 G0/0.20 and denies traffic from Finance (192.168.20.0/24) to Administration (192.168.40.0/24), then permits other IP traffic.

### Switch endpoint protections

On SW2, Port Security, sticky MAC learning, maximum one MAC address, violation mode restrict, PortFast, and BPDU Guard are applied to Fa0/2–Fa0/5.

On SW3, the same endpoint protections are applied to Fa0/1–Fa0/5 (Server1 and four PCs). Trunk ports are not configured as PortFast/BPDU Guard edge ports.

Unused FastEthernet ports Fa0/7–Fa0/24 and GigabitEthernet ports Gi0/1–Gi0/2 on both switches are assigned to VLAN 999 (UNUSED_PORTS) and administratively shut down. Active access ports and trunk ports remain enabled.

### SSH

SSH version 2 is configured on Router1, SW2, and SW3, with local user authentication on VTY lines and SSH transport. SSH access from PC12 to all three devices was tested successfully. Credentials are intentionally omitted from this document.

## Monitoring implementation and tests

### Syslog

Server1 Syslog service was turned on. Each infrastructure device was configured to forward log messages to 192.168.50.10. The Server1 Syslog page displayed messages from:
- Router1: 192.168.50.1
- SW2: 192.168.50.2
- SW3: 192.168.50.3

### SNMP

SNMPv2c read-only communities were configured on Router1, SW2, and SW3. PC12's MIB Browser successfully queried each device using the read-only community configured in the lab. The community value is deliberately not included here.

Queries and observed results:
- sysName.0 — OID 1.3.6.1.2.1.1.5.0: returned R1, SW2, and SW3 from their respective management IPs.
- sysUpTime.0 — OID 1.3.6.1.2.1.1.3.0: returned TimeTicks values from all three devices.

Observed uptime snapshots during the session:
- SW3: 16 hours, 36 minutes, 32 seconds.
- SW2: 16 hours, 37 minutes, 22 seconds.
- Router1: 16 hours, 38 minutes, 16 seconds.

These are session observations and will change as device uptime advances. SNMP polling was demonstrated with Packet Tracer's MIB Browser; no persistent monitoring dashboard or alerting system was deployed.

## Final validation observations

From PC12 (Engineering):
- ping 192.168.30.1: 4 packets received, 0% loss.
- ping 192.168.50.10: 4 packets received, 0% loss.
- nslookup server.enterprise.local: resolved to 192.168.50.10.

Earlier project validation also demonstrated same-VLAN and inter-VLAN reachability, the intended ACL restrictions, DHCP lease assignment, DNS, HTTP, FTP, SSH, Syslog, and SNMP.

## Reproducing validation

Use the current DHCP lease addresses displayed on each PC rather than assuming a particular client will always receive a specific host address.

DNS lookup:
    nslookup server.enterprise.local

Example connectivity checks from PC12:
    ping 192.168.30.1
    ping 192.168.50.10

SNMP checks from PC12 Desktop → MIB Browser:
- Device system name: 1.3.6.1.2.1.1.5.0
- Device uptime: 1.3.6.1.2.1.1.3.0

Place the latest Packet Tracer simulation in packet-tracer/Enterprise_Network_Design_Security.pkt and final evidence screenshots in screenshots/.

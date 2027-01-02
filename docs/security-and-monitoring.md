# Security and Monitoring Configuration

This document records the access-layer hardening, secure remote administration, Syslog, and SNMP features configured and tested in the Packet Tracer lab.

## 1. Port security

Port Security is enabled on all nine endpoint-facing ports:

| Switch | Ports | Connected endpoints |
|---|---|---|
| SW2 | Fa0/2–Fa0/5 | HR and Finance PCs |
| SW3 | Fa0/1–Fa0/5 | Server1, Engineering PCs, Administration PCs |

The configured policy uses sticky MAC learning, a maximum of one secure MAC address per endpoint port, and violation mode restrict. Trunk ports Fa0/1 and Fa0/6 on SW2, and Fa0/6 on SW3, are not endpoint Port Security ports.

Useful verification commands:

    show port-security
    show port-security address
    show port-security interface fa0/2

## 2. Spanning-tree edge protection

PortFast and BPDU Guard are enabled on the nine endpoint-facing ports listed above. They are not applied to the trunk links.

Useful verification command:

    show running-config

## 3. Unused-port isolation

Both switches use VLAN 999 named UNUSED_PORTS. The unused ports Fa0/7–Fa0/24 and Gi0/1–Gi0/2 are assigned to VLAN 999, given an unused-port description, and administratively shut down.

Useful verification commands:

    show vlan brief
    show interfaces status

Expected status: unused interfaces are disabled in VLAN 999; active access ports and trunk ports remain connected.

## 4. SSH remote administration

SSH version 2 is configured on Router1, SW2, and SW3. VTY access uses local authentication and SSH transport rather than Telnet. Remote login from PC12 was tested against:
- Router1: 192.168.50.1
- SW2: 192.168.50.2
- SW3: 192.168.50.3

Credentials and password hashes are deliberately omitted. Replace any demonstration credentials with unique lab credentials and never reuse them for personal accounts.

## 5. Centralized Syslog

Server1's Syslog service is enabled at 192.168.50.10. The three infrastructure devices forward logs to this server. The Server1 Syslog event table showed events from:
- 192.168.50.1 (Router1)
- 192.168.50.2 (SW2)
- 192.168.50.3 (SW3)

On these Packet Tracer device images, the host-forwarding commands used were:
- Router1: logging 192.168.50.10
- Switches: logging host 192.168.50.10

The switch image rejected the optional logging trap informational command, but Syslog forwarding was still verified by receipt of interface and configuration events on Server1. Do not document that unsupported severity command as implemented.

## 6. SNMP read-only polling

SNMPv2c read-only access is configured on Router1, SW2, and SW3. PC12's Desktop → MIB Browser was used as the manager. The read-only community value is intentionally omitted from this repository.

The following standard objects were queried successfully:
- sysName.0 — OID 1.3.6.1.2.1.1.5.0
- sysUpTime.0 — OID 1.3.6.1.2.1.1.3.0

Observed system-name responses:

| Target | Response |
|---|---|
| 192.168.50.1 | R1 |
| 192.168.50.2 | SW2 |
| 192.168.50.3 | SW3 |

Observed uptime snapshots from the lab session:

| Device | Uptime at observation |
|---|---|
| SW3 | 16 h 36 min 32 s |
| SW2 | 16 h 37 min 22 s |
| Router1 | 16 h 38 min 16 s |

Uptime values change over time. This lab demonstrates successful on-demand SNMP polling, not continuous collection, graphing, or alerting.

### SNMP security note

SNMPv2c community strings are transmitted without encryption. The configured read-only community is for this educational simulation only. Use SNMPv3 with authentication and privacy where supported in real deployments.

## 7. Known limitations and next steps

- SNMP location/contact commands were rejected by the Packet Tracer device image and were not required for successful polling.
- No dedicated continuous SNMP monitoring dashboard or alerting service was deployed.
- SNMPv3 was not configured.
- Syslog is centralized on Server1, but long-term log retention and alerting were not configured.
- Consider a more granular ACL policy and secure file-transfer service for a production design.

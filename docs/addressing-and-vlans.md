# Addressing and VLAN Plan

All department and server VLANs use subnet mask `255.255.255.0` (/24).

| VLAN | Name | Network | Router gateway |
|---:|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 |
| 20 | FINANCE | 192.168.20.0/24 | 192.168.20.1 |
| 30 | ENGINEERING | 192.168.30.0/24 | 192.168.30.1 |
| 40 | ADMIN | 192.168.40.0/24 | 192.168.40.1 |
| 50 | SERVER | 192.168.50.0/24 | 192.168.50.1 |

## Server

Server1 uses static address `192.168.50.10/24`, gateway `192.168.50.1`, and provides DHCP, DNS, HTTP, and FTP services.

## DHCP

The DHCP pools start at host address `.21` in each subnet. The `.1`–`.20` range is reserved for gateways and static devices. Router1 relays DHCP requests from VLANs 10, 20, 30, and 40 to Server1 at `192.168.50.10`. VLAN 50 is directly connected to the DHCP server.

Observed example leases during testing:
- HR PC8: `192.168.10.21`
- Finance PC10: `192.168.20.21`
- Engineering PC12: `192.168.30.21`
- Administration PC14: `192.168.40.21`

Leases are dynamic and can vary depending on client request order.

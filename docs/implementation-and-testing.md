# Implementation and Test Notes

## Topology

- Cisco 2911 Router1
- Two Cisco 2960 access switches (Switch2 and Switch3)
- Eight PCs across HR, Finance, Engineering, and Administration
- One Server-PT device in VLAN 50

Switch2 connects HR and Finance clients. Switch3 connects Engineering and Administration clients and Server1. Router1 connects to Switch2. Switch2 and Switch3 are interconnected by a trunk.

## Services

- DHCP is hosted on Server1; Router1 relays requests from VLANs 10, 20, 30, and 40.
- DNS record: `server.enterprise.local` → `192.168.50.10`.
- HTTP serves a customized enterprise landing page.
- FTP login, directory listing, file download, and upload were tested.

## Test observations

- Same-VLAN and inter-VLAN connectivity were tested.
- HR-to-Finance traffic was blocked by ACL 101.
- Finance-to-Administration traffic was blocked by ACL 102.
- HR, Finance, and Engineering could reach Server1 during validation.
- DNS name resolution and HTTP web access were tested from HR and Engineering clients.
- FTP download of a server file completed (5,571,584 bytes); upload of `hr_test.txt` completed (46 bytes).
- DHCP requests succeeded for representative clients in all four department VLANs.

## Reproducing validation

Use the current DHCP lease addresses displayed on each PC rather than assuming a particular client will always receive .21.

DNS lookup:
```text
nslookup server.enterprise.local
```

HTTP:
```text
http://server.enterprise.local
```

Place the Packet Tracer simulation file and final screenshots in the `packet-tracer/` and `screenshots/` folders, respectively.

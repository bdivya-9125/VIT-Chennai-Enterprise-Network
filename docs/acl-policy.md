# ACL Policy

Two extended access lists are applied inbound on Router1 subinterfaces.

## ACL 101 — HR

Applied inbound on Router1 `GigabitEthernet0/0.10`.

- Denies IP traffic from `192.168.10.0/24` to `192.168.20.0/24`.
- Permits all other IP traffic.

## ACL 102 — Finance

Applied inbound on Router1 `GigabitEthernet0/0.20`.

- Denies IP traffic from `192.168.20.0/24` to `192.168.40.0/24`.
- Permits all other IP traffic.

## Validation

Observed Packet Tracer tests confirmed HR-to-Finance and Finance-to-Administration traffic was blocked, while server access remained successful. Engineering could reach Finance, Administration, and Server1 using the current DHCP leases.

These ACLs restrict all IP protocols between the specified subnet pairs. They are broad demonstration policies, not service-specific rules. A production design should use least-privilege rules and an explicit access policy review.

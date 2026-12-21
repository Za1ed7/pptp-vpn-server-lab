# Lab Architecture

## Components

- **VPN server:** Ubuntu Server running `pptpd` and PPP support.
- **VPN client:** Windows configured with a built-in PPTP connection profile.
- **Virtualization/networking:** The report describes a VirtualBox-based Ubuntu Server and a bridged network connection for the server's LAN reachability.
- **Tunnel addressing in server configuration:** local endpoint `10.0.0.1`; remote pool `10.0.0.2-254`.
- **Client DNS:** `8.8.8.8` and `8.8.4.4`.
- **NAT:** The report shows a `MASQUERADE` rule using `enp0s3` as the outgoing interface.

## Packet path (as intended in the lab)

1. The Windows client initiates a PPTP connection to the Ubuntu server's reachable LAN address.
2. The PPTP service authenticates a configured account using the PPP secrets file.
3. The client receives an address from the configured PPP address pool.
4. IPv4 forwarding is enabled on Ubuntu.
5. NAT masquerading translates client traffic as it exits through the configured external interface.

## Addressing discrepancy

The server configuration evidence shows `10.0.0.1` and `10.0.0.2-254`, but the Windows PPP adapter evidence shows `192.168.1.1`. The lab report does not explain this mismatch. Treat the diagram/address plan as provisional until the active server and client configuration are checked together.

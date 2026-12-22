# PPTP VPN Server Lab (Ubuntu Server + Windows Client)

> **Educational lab only — PPTP is obsolete and must not be used for production or security-sensitive VPN deployments.**

This repository documents a legacy Point-to-Point Tunneling Protocol (PPTP) VPN exercise based on the submitted lab report. It covers the installation of `pptpd` and `ppp` on Ubuntu Server, address-pool configuration, client DNS, CHAP-based account storage, IPv4 forwarding, NAT masquerading, Windows client setup, and connectivity checks.

## Lab scope

- Install the `pptpd` and `ppp` packages.
- Configure the server-side tunnel address as `10.0.0.1` and the client pool as `10.0.0.2-254` (as shown in the report).
- Configure DNS resolvers `8.8.8.8` and `8.8.4.4`.
- Create a VPN account in `/etc/ppp/chap-secrets` (all credentials are omitted from this public repository).
- Enable IPv4 forwarding and add a NAT `MASQUERADE` rule on the reported external interface `enp0s3`.
- Verify the `pptpd` service, TCP port `1723`, a Windows PPTP client, ping to the tunnel endpoint, and external connectivity.

## Installation and configuration evidence

The following report captures are linked to the corresponding lab stages. They document the historical exercise; they are not instructions to deploy PPTP in production.

### Package installation

![Ubuntu package installation for pptpd and ppp](screenshots/01-pptp-package-installation.png)

### Address pool and client DNS

The address-pool capture shows the reported server and client tunnel addresses. The DNS capture records the client resolver settings.

![PPTP server and client address-pool configuration](screenshots/02-pptp-address-pool.png)

![VPN client DNS configuration](screenshots/03-vpn-client-dns.png)

### Authentication, forwarding, and NAT

The account-file screenshot is redacted. The following captures document IPv4 forwarding and NAT masquerading.

![Redacted CHAP secrets example](screenshots/04-chap-secrets-redacted.png)

![IPv4 forwarding configuration](screenshots/05-ipv4-forwarding.png)

![NAT masquerade rule](screenshots/06-nat-masquerade.png)

### Service and Windows client validation

![pptpd service status](screenshots/07-pptpd-service-status.png)

![Redacted Windows PPTP client configuration](screenshots/08-windows-pptp-client-redacted.png)

![Windows PPP adapter details](screenshots/09-windows-ppp-adapter.png)

![VPN tunnel ping and traceroute results](screenshots/10-vpn-tunnel-ping-and-tracert.png)

## Repository layout

```text
config/       Sanitized example configuration fragments
docs/         Architecture, setup, validation, and security notes
screenshots/  Selected evidence images from the report (sensitive values redacted)
SHA256SUMS.txt  SHA-256 checksums for repository files
```

## Important source-review note

The report's server configuration screenshot shows `localip 10.0.0.1` and `remoteip 10.0.0.2-254`, while its Windows `ipconfig` screenshot shows the PPP adapter assigned `192.168.1.1`. These values do not match. The discrepancy is preserved in the documentation rather than silently corrected; verify the active server configuration and actual assigned pool before reproducing the lab.

The report also uses `enp0s3` as the NAT egress interface. Interface names vary by VM and host configuration; identify the correct external interface in your own isolated lab before applying any rule.

## Security warning

PPTP is a legacy protocol with inadequate security for modern deployments. Microsoft explicitly advises against PPTP because of its lack of security features and documents that new RRAS setups in Windows Server 2025 do not accept PPTP by default. Use a modern VPN protocol such as IKEv2/IPsec, SSTP, OpenVPN, or WireGuard for real deployments.

## Sources

- [Microsoft Learn — Install and configure Remote Access as a VPN server](https://learn.microsoft.com/en-us/windows-server/remote/remote-access/get-started-install-ras-as-vpn)
- [Microsoft Learn — Configure VPN protocols in Routing and Remote Access](https://learn.microsoft.com/en-gb/windows-server/remote/remote-access/configure-vpn-protocols)
- [UK NCSC — Virtual Private Networks](https://www.ncsc.gov.uk/collection/device-security-guidance/infrastructure/virtual-private-networks)

## Attribution

Author: `Za1ed7`

This repository is an English-language technical documentation of an educational lab. It is not a production-ready VPN deployment guide.

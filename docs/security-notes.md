# Security Notes and Limitations

## PPTP is legacy technology

This repository documents a historical educational exercise. PPTP should not be used for production, sensitive data, or new VPN deployments. Microsoft Learn explicitly says that it does not recommend PPTP because of its lack of security features. Microsoft also documents that new RRAS configurations in Windows Server 2025 do not accept PPTP and L2TP connections by default.

Recommended modern alternatives include IKEv2/IPsec and SSTP in Microsoft's Windows Server guidance. OpenVPN and WireGuard are also listed as alternatives in the source lab's review questions. Select a protocol based on the platform, threat model, and supported implementation.

## Credential exposure in source material

One original screenshot displayed a plaintext test password in `chap-secrets`. The credential line and associated username have been redacted from this public repository. Do not commit real passwords, hashes, private keys, or tokens.

## Addressing/interface caveats

- The source shows a client-pool setting of `10.0.0.2-254` but the Windows PPP adapter displays `192.168.1.1`. This discrepancy is retained in the source review.
- The source NAT rule uses `enp0s3`; interface names differ between systems.
- The screenshots are evidence from a particular lab environment, not universally applicable configuration values.

## Scope

The material is a record of what the lab report describes and demonstrates. It is not a security assessment, production hardening guide, or guarantee that the setup is safe against modern attacks.

## External references

- [Microsoft Learn: Install and configure Remote Access as a VPN server](https://learn.microsoft.com/en-us/windows-server/remote/remote-access/get-started-install-ras-as-vpn)
- [Microsoft Learn: Configure VPN protocols in Routing and Remote Access](https://learn.microsoft.com/en-gb/windows-server/remote/remote-access/configure-vpn-protocols)
- [UK NCSC: Virtual Private Networks](https://www.ncsc.gov.uk/collection/device-security-guidance/infrastructure/virtual-private-networks)

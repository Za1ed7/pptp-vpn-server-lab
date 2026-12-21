# Source Review

## Included information

This repository was prepared from the submitted 2026 lab report titled `Laboratory Work No. 11 — PPTP Protocol` and its embedded screenshots. The documented elements include package installation, tunnel address configuration, DNS, a PPP secrets-file account, IPv4 forwarding, NAT, service/listener validation, Windows profile creation, and connectivity tests.

## Redactions and exclusions

- The original `chap-secrets` screenshot exposed a plaintext test secret. The complete credential row and shell identity were redacted.
- The Windows VPN profile screenshot had the actual server LAN address and saved username redacted.
- Terminal usernames/hostnames were removed from the included Linux screenshots.
- A photograph of the document screen showing a full route trace and desktop background was excluded.
- The university logo and administrative cover page were excluded because they are not technical evidence.
- The VLAN access-port screenshot was not included in the core PPTP evidence set because it is an ancillary switching task rather than a PPTP server/client configuration step.

## Inconsistencies to verify

1. `/etc/pptpd.conf` evidence shows `localip 10.0.0.1` and `remoteip 10.0.0.2-254`.
2. Windows `ipconfig` evidence shows the PPP adapter assigned `192.168.1.1`.
3. The report does not explain the mismatch. It is explicitly retained in `architecture.md` and `validation.md`.
4. NAT uses `enp0s3` in the report; confirm that this was the actual external interface in the original VM.

No unsupported success claims or corrected configuration values have been silently substituted.

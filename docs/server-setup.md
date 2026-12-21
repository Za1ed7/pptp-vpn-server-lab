# Ubuntu PPTP Server Setup

> These steps reproduce the educational legacy lab only. Do not expose a PPTP server to an untrusted network.

## Packages

The report installs the `ppp` and `pptpd` packages on Ubuntu Server.

```bash
sudo apt update
sudo apt install ppp pptpd
```

## Server tunnel addressing

The submitted `pptpd` configuration screenshot shows the following active values in `/etc/pptpd.conf`:

```ini
localip 10.0.0.1
remoteip 10.0.0.2-254
```

Older commented address ranges are visible in the original screenshot but are not part of the active settings shown.

## DNS for clients

The report shows these entries in `/etc/ppp/pptpd-options`:

```ini
ms-dns 8.8.8.8
ms-dns 8.8.4.4
```

## Account file

The report creates a PPP account in `/etc/ppp/chap-secrets`. The original screenshot exposed a plaintext test password, so that value and the username were redacted and are not reproduced here. Use only a disposable lab credential if studying this legacy mechanism.

A format-only template is provided in [`../config/chap-secrets.example`](../config/chap-secrets.example). Replace placeholders locally; never commit real passwords.

## IPv4 forwarding

The report shows this runtime kernel setting:

```bash
sudo sysctl net.ipv4.ip_forward=1
```

A persistent sysctl configuration was not clearly documented in the submitted report.

## NAT masquerading

The screenshot shows a `POSTROUTING` MASQUERADE rule using `enp0s3`:

```bash
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
```

`enp0s3` is the interface name used in the report, not a universal value. Determine the real egress interface in an isolated test environment before applying an equivalent rule.

## Service checks

The report records `pptpd` as `active (running)` and shows TCP port `1723` listening. Example inspection commands:

```bash
systemctl status pptpd --no-pager
sudo ss -tulnp | grep ':1723'
```

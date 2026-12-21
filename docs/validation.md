# Validation Results from the Lab Report

| Check | Evidence/result reported |
|---|---|
| PPTP service | `pptpd` reported as `active (running)` |
| Listener | TCP port `1723` shown as listening |
| Tunnel endpoint | Four ping replies from `10.0.0.1`; 0% packet loss |
| Internet connectivity | Ping to `8.8.8.8` reported 4 sent, 4 received, 0 lost |
| Route check | `tracert` to `8.8.8.8` reported as completed |
| Client PPP interface | Windows screenshot shows `192.168.1.1` |

## Verification caveat

The PPP address `192.168.1.1` shown by Windows does not match the `10.0.0.2-254` remote pool shown in the server configuration screenshot. The report does not reconcile the mismatch. Re-check the active `/etc/pptpd.conf`, PPP options, server logs, and the client's actual assigned address before claiming a fully consistent address plan.

The external ping/traceroute demonstrates reachability during the reported test, but it does not establish that the tunnel used modern or adequate cryptographic protection.

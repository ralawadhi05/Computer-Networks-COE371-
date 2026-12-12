# Lab 01 — IPv4 and IPv6 Addressing

## Engineering focus

Analyze address prefixes, distinguish network and host portions, classify address types and understand how IPv4 and IPv6 coexist in modern networks.

## IPv4

The work covers subnet masks, network addresses, public and private address spaces, and the distinction between unicast host, network, broadcast and multicast addresses.

### Address analysis workflow

```mermaid
flowchart LR
    A[IPv4 address and prefix] --> B[Identify network bits]
    B --> C[Determine subnet mask]
    C --> D[Calculate network boundary]
    D --> E[Classify address]
```

## IPv6

The IPv6 exercises cover global unicast, unique-local, link-local, multicast and loopback addressing. They also explore compression and expansion of 128-bit addresses.

| Address type | Illustrative prefix or address |
| --- | --- |
| Link-local | FE80::/10 |
| Unique-local | FC00::/7 |
| Multicast | FF00::/8 |
| Loopback | ::1 |
| Global unicast | 2000::/3 |

The distinction between link-local and globally scoped addressing is important when configuring interfaces and interpreting connectivity.

[Back to portfolio](../README.md)

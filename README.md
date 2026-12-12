# Computer Networks — COE371L

**IPv4 & IPv6 | Subnet Design | Network Troubleshooting | Cisco IOS**

A computer networking laboratory portfolio from the American University of Sharjah (AUS), Spring 2026. The work combines logical addressing, network planning, host connectivity, Ethernet infrastructure and hands-on router inspection.

## Laboratory portfolio

| Lab | Focus | Technical skills |
| --- | --- | --- |
| [01 — IPv4 and IPv6](labs/01-addressing.md) | Address classification and prefix analysis | CIDR, public/private addressing, IPv6 compression and address scopes |
| [02 — IPv4 subnetting](labs/02-subnetting.md) | Network segmentation | Subnet masks, address ranges, host capacity and broadcast addresses |
| [03 — Host configuration](labs/03-host-configuration.md) | Connectivity and Ethernet | ICMP, Windows network diagnostics, MAC addressing and T568A/B |
| [04 — Router hardware](labs/04-router-inspection.md) | Cisco 1941 ISR inspection | Console management, Cisco IOS, interface status and hardware resources |

## Engineering highlights

- Design IPv4 subnets and interpret IPv6 address scopes.
- Diagnose host connectivity using network utilities and ICMP.
- Inspect Cisco router interfaces and hardware through console management.

## Network architecture

The following conceptual topology illustrates how the addressing, host configuration and router concepts fit together.

```mermaid
flowchart LR
    A[Host A] --- S1[Ethernet switch]
    B[Host B] --- S1
    S1 --- R[Cisco router]
    R --- S2[Ethernet switch]
    S2 --- C[Remote host]
```

Hosts on the same subnet exchange frames locally. Traffic destined for a remote subnet is forwarded through a router.

## Address planning

Subnet masks separate the network prefix from host bits. The laboratory work covers network boundaries, usable host ranges and broadcast calculation.

| Illustrative prefix | Subnet mask | Conventional usable host capacity |
| --- | --- | ---: |
| /24 | 255.255.255.0 | 254 |
| /27 | 255.255.255.224 | 30 |
| /30 | 255.255.255.252 | 2 |

IPv6 addressing work includes global unicast, unique-local, link-local, multicast and loopback addresses, as well as compression and expansion of hexadecimal notation.

## Network diagnostics

```mermaid
sequenceDiagram
    participant A as Source host
    participant B as Destination host
    A->>B: ICMP Echo Request
    B-->>A: ICMP Echo Reply
```

ICMP echo messages provide a practical way to assess reachability. Host firewall behavior is also considered when interpreting connectivity tests.

## Cisco router engineering

The hardware laboratory examines the Cisco 1941 Integrated Services Router, including Gigabit Ethernet, serial WAN interfaces, console management, expansion modules and storage.

```mermaid
flowchart TD
    PC[Management workstation] -->|Console via Tera Term| R[Cisco IOS]
    R --> G[Gigabit Ethernet interfaces]
    R --> W[Serial WAN interfaces]
    R --> M[Flash, DRAM and NVRAM]
    R --> D[Interface diagnostics]
```

Commands explored include:

```text
enable
show version
show interface gigabitEthernet 0/0
show interfaces serial 0/0/0
```

## Protocol architecture

The networking coursework also covers layered protocol models and encapsulation, connecting application-level communication with transport segments, IP datagrams and link-layer frames.

```mermaid
flowchart TD
    A[Application message] --> B[Transport segment]
    B --> C[IP datagram]
    C --> D[Link-layer frame]
    D --> E[Physical transmission]
```

## Tools and engineering skills

**Cisco IOS · Tera Term · Windows networking utilities · IPv4/IPv6 · CIDR · ICMP · Ethernet · Router hardware · Network troubleshooting**

## About this portfolio


**Rouda Alawadhi** — Computer Engineering, American University of Sharjah. Labs 3 and 4 were completed with Jory Alkhoori.

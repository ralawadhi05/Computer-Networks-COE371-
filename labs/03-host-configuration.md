# Lab 03 — Host Configuration

## Engineering focus

Understand host connectivity through IP configuration, ICMP diagnostics, Ethernet cabling, MAC addressing and firewall behavior.

## Connectivity diagnostics

The laboratory covers Windows ping options, ICMP Echo Request and Echo Reply messages, and the effect of firewall rules on reachability tests.

```mermaid
sequenceDiagram
    participant A as Local host
    participant B as Remote host
    A->>B: Echo Request
    B-->>A: Echo Reply
    Note over A,B: Firewall policy can affect ICMP reachability
```

Illustrative Windows commands using a documentation-only address:

```bat
ping -n 4 192.0.2.10
ping -t 192.0.2.10
```

The first command specifies a finite count; the second continues until interrupted.

## Ethernet infrastructure

The work compares T568A and T568B wiring conventions, straight-through and crossover cable termination, twisted-pair media, MAC addresses and the role of switches and access points.

## Collaboration

Completed with Jory Alkhoori.

[Back to portfolio](../README.md)

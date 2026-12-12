# Lab 02 — Calculate IPv4 Subnets

## Engineering focus

Design and analyze IPv4 subnets by identifying borrowed network bits, remaining host bits, network boundaries, usable host ranges and broadcast addresses.

## Subnet planning workflow

```mermaid
flowchart TD
    A[Original prefix and target prefix] --> B[Calculate borrowed bits]
    B --> C[Determine subnet count]
    A --> D[Calculate remaining host bits]
    D --> E[Determine host capacity]
    E --> F[Identify address boundaries]
```

For conventional IPv4 subnets, the usable host capacity is 2^h − 2, where h is the number of host bits.

## Illustrative network plan

The following example demonstrates the method using a private /24 network divided into /27 subnets.

| Metric | Value |
| --- | --- |
| Borrowed bits | 3 |
| Subnets | 8 |
| Host bits | 5 |
| Usable hosts per subnet | 30 |
| Address block size | 32 |

Each block reserves its first address as the network identifier and its last address as the broadcast address.

## Skills demonstrated

Binary addressing, CIDR interpretation, subnet design, address allocation and network capacity planning.

[Back to portfolio](../README.md)

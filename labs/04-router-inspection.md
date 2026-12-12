# Lab 04 — Exploring Router Physical Characteristics

## Engineering focus

Inspect the physical and logical architecture of a Cisco 1941 Integrated Services Router using console access and Cisco IOS diagnostic commands.

## Hardware overview

```mermaid
flowchart LR
    A[Cisco 1941 ISR] --> B[Gigabit Ethernet]
    A --> C[Serial WAN interfaces]
    A --> D[Console and AUX]
    A --> E[EHWIC expansion]
    A --> F[Flash and system memory]
```

The lab explores management ports, LAN and WAN interfaces, expansion slots, USB connectivity and status indicators.

## Console-based diagnostics

Tera Term is used to access the router console. The following Cisco IOS commands support inspection of system information and interface properties.

| Command | Purpose |
| --- | --- |
| enable | Enter privileged EXEC mode |
| show version | Inspect IOS version, memory and configuration register |
| show interface gigabitEthernet 0/0 | Inspect Ethernet interface characteristics |
| show interfaces serial 0/0/0 | Inspect serial interface and encapsulation |

## Selected observations

The report records Gigabit Ethernet and serial interfaces, RJ45 Ethernet media, HDLC serial encapsulation and the configuration register setting 0x2102. Interface status is interpreted alongside physical indicators to understand device operation.

## Collaboration

Completed with Jory Alkhoori.

[Back to portfolio](../README.md)

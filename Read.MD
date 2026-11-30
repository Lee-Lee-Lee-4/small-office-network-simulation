# Basic Network Configuration Using Cisco Packet Tracer

## Project Description

This project demonstrates the creation and configuration of a simple network using **Cisco Packet Tracer**. It consists of one router, two switches, and four PCs divided into two separate networks.

The router is configured with two Gigabit Ethernet interfaces, each assigned a different IP address to serve as the gateway for its respective network.

The project focuses on basic router configuration, IP addressing, enabling network interfaces, and testing connectivity between connected devices using the `ping` command.

## Network Topology

The network consists of:
- 1 Cisco 1941 Router
- 2 Cisco 2960 Switches
- 4 End Devices (PCs)

Each switch connects two PCs to the router, forming two separate LAN networks.

## IP Addressing

| Device | IP Address | Subnet Mask |
|---|---|---|
| Router G0/0 | 192.168.1.1 | 255.255.255.0 |
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.11 | 255.255.255.0 |
| Router G0/1 | 192.168.2.1 | 255.255.255.0 |
| PC2 | 192.168.2.11 | 255.255.255.0 |
| PC3 | 192.168.2.10 | 255.255.255.0 |

## Router Configuration

The following Cisco IOS commands were used to configure the router:

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
```

## Connectivity Testing

The `ping` command was used through each PC's Command Prompt to verify network connectivity.

**Test Results:**
- PC0 successfully pinged 192.168.1.10.
- PC1 successfully pinged 192.168.1.11.
- PC2 successfully pinged 192.168.2.11.
- PC3 successfully pinged 192.168.2.10.

All displayed ping tests received 4 out of 4 replies, with 0% packet loss.

## Skills Practiced

- Basic Cisco IOS command-line interface (CLI)
- Router interface configuration
- IPv4 addressing and subnet masks
- Basic LAN setup
- Enabling router interfaces using `no shutdown`
- Network connectivity testing using `ping`
- Basic network topology design

## Tools Used

- Cisco Packet Tracer

## Project Purpose

This project was created as a beginner networking exercise to develop practical knowledge of basic network configuration, IP addressing, and troubleshooting fundamentals relevant to entry-level IT support and help desk roles.
This project is focused on communication within a local network. It does not include features like internet access, IP assignment using DHCP, VLANs to separate traffic or advanced security measures like firewalls. These features are more advanced. Would require more complex configurations.

This simulation is a starting point for understanding how a small office network works.. To make it more realistic, more features would need to be added.

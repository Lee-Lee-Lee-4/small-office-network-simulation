# Small Office Network Simulation

## Project Overview

This project shows how to build and set up a Small Office Network using Cisco Packet Tracer. The goal is to create a working Local Area Network where computers can talk to each other and to a router. The network includes two desktop computers, one Cisco 2960 switch and one Cisco 1941 router. This setup helps in understanding how devices communicate within a network.

The main focus is on setting up IP addressing, configuring the router and testing if the devices can connect properly. It’s a hands-on way to learn how a small office network operates at a level.

(PS, this is still ongoing and i might change things a little)

(I haven't uploaded the file yet cs i have yet to finish and polish it a little)


## Objectives

- Get an idea of what a Local Area Network really means.

- See how computers send data to each other inside a local network.

- Practice giving computers fixed IP addresses using static configuration.

- Learn how subnet masks help in dividing a network into parts.

- Understand what a default gateway does and why its important.

- Get familiar with basic router setup using Cisco IOS commands.

- Use the ping command to check if devices are reachable on the network.

## Tools and Devices Used

- Cisco Packet Tracer – the simulation tool used to build the network.

- Cisco 2960 Switch – used to connect the computers.

- Cisco 1941 Router – acts as the gateway between the network and other networks.

- 2 Desktop Computers – serve as end-user devices in the network.

- Copper Straight-Through Ethernet Cables – used to connect devices together.

All of these tools and devices were used to create a small office network setup.

## Network Topology

The network has the following layout:

- Two desktop computers

- One network switch

- One router

Both computers are connected to the switch using Ethernet cables. Then, the switch is connected to the router. This setup forms a star topology where all the devices connect through the switch and the router allows access beyond the local network.

You can find pictures of the network setup in the `screenshots/` folder.

## IP Addressing Configuration

Each device in the network is assigned an IP address to ensure communication works properly.

| Device | IP Address | Subnet Mask | Default Gateway |

|---|---|---|---|

Office-PC1 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |

Office-PC2 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |

Office-Router | 192.168.1.1 | 255.255.255.0 | N/A |

All devices use the subnet mask, which means they are on the same network. The router has its IP address and serves as the default gateway for the computers.

## Implementation

Here are the steps taken to build the network:

1. First, I opened Cisco Packet Tracer. Created the network layout.

2. Then, I added two desktop computers, one switch and one router to the workspace.

3. Next, I connected both computers to the switch using copper through cables.

4. After that, I connected the switch to the router with another cable.

5. I then configured the IP addresses on both computers manually using settings.

6. I accessed the router. Set up the GigabitEthernet interface.

7. I assigned the router the IP address 192.168.1.1 so it could act as the gateway.

8. Finally, I enabled the interface by using the `no shutdown` command.

Every step was done carefully to make sure the network would work as expected.

## Network Testing

To check if everything was working, I used the ping command to test communication between devices.

**PC1 to PC2**

```cmd

ping 192.168.1.11

```

**PC2 to PC1**

```cmd

ping 192.168.1.10

```

**PC1 to Router**

```cmd

ping 192.168.1.1

```

All of these tests confirmed that the computers could reach each other and the router. This meant that the network was properly configured and that data could move between devices.

## Skills Practiced

This project helped me gain experience in key areas:

- Basic Networking – understanding how networks are built

- Local Area Network (LAN) Configuration – setting up a small office network

- IPv4 Addressing – assigning IP addresses correctly

- Subnet Masks – using them to define network boundaries

- Default Gateways – learning their role in routing traffic

- Router and Switch Fundamentals – knowing how these devices work

- Cisco IOS CLI Commands – using the command line to configure devices

- Network Connectivity Testing – verifying that devices can communicate

- Basic Network Troubleshooting – identifying and fixing connection issues

These skills are essential for anyone who wants to work with computer networks.

## Learning Outcomes

By completing this project, I learned how to build an office network from scratch. I practiced setting up IP addresses, configuring the router and testing connections. I also saw how important it is to configure each device. A small mistake in IP settings or interface status can break the network.

I now understand how devices use IP addresses and default gateways to send data. I also realized how useful tools like the ping command are in checking if a network is working. This hands-on experience was very helpful in building a foundation in networking.

## Project Files

The project includes files to support the simulation:

- `small-office-network.pkt` – the main simulation file in Cisco Packet Tracer format.

- `screenshots/` – contains images of the network setup and configurations.

- `ip-addressing-table.md` – a document listing all the IP addresses used.

- `troubleshooting.md` – notes on issues and how to fix them.

These files make it easier to review the setup and share the project with others.

## Project Limitations

This project is focused on communication within a local network. It does not include features like internet access, IP assignment using DHCP, VLANs to separate traffic or advanced security measures like firewalls. These features are more advanced. Would require more complex configurations.

This simulation is a starting point for understanding how a small office network works.. To make it more realistic, more features would need to be added.

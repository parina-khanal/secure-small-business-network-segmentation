# Secure Small Business Network Segmentation

## Project Overview

This project demonstrates the design and implementation of a secure small business network using Cisco Packet Tracer.

The goal of this project was to create a segmented network environment that improves security by separating departments, controlling communication between networks, and protecting critical resources.

The network was designed using VLAN segmentation, inter-VLAN routing, Access Control Lists (ACLs), and a dedicated server VLAN.

## Business Scenario

A small business required a secure network design to separate different departments while allowing controlled communication between users, IT resources, and servers.

The organization had four main network segments:

- Administration Department
- IT Department
- Employee Department
- Server Network

Network segmentation was implemented to reduce unauthorized access and limit potential lateral movement in the event of a security incident.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- VLANs
- 802.1Q Trunking
- Router-on-a-Stick Inter-VLAN Routing
- Access Control Lists (ACLs)
- Network Segmentation
- Basic Security Controls

## Network Architecture

The network was designed using a segmented architecture where each department was placed into its own VLAN.

The design includes:

- Router for inter-VLAN communication
- Layer 2 switch for VLAN segmentation
- Dedicated VLANs for departments and servers
- ACL-based access restrictions between networks

### Network Segments

| Department | VLAN ID | Network Address |
|------------|---------|----------------|
| Administration | VLAN 10 | 192.168.10.0/24 |
| IT Department | VLAN 20 | 192.168.20.0/24 |
| Employee Network | VLAN 30 | 192.168.30.0/24 |
| Server Network | VLAN 40 | 192.168.40.0/24 |

## Configuration Summary

### VLAN Segmentation

Created separate VLANs to isolate network traffic between departments:

- VLAN 10 - Administration
- VLAN 20 - IT
- VLAN 30 - Employees
- VLAN 40 - Servers

Each VLAN was assigned to specific switch ports to control network membership.

---

### Trunk Configuration

Configured an 802.1Q trunk link between the switch and router to allow multiple VLANs to communicate over a single physical connection.

The trunk connection allowed VLAN traffic to be forwarded between the switch and router for inter-VLAN routing.

---

### Inter-VLAN Routing

Implemented router-on-a-stick configuration using router subinterfaces:

- GigabitEthernet 0/0.10 → VLAN 10
- GigabitEthernet 0/0.20 → VLAN 20
- GigabitEthernet 0/0.30 → VLAN 30
- GigabitEthernet 0/0.40 → VLAN 40

## Security Controls Implemented

### Access Control List (ACL)

An ACL was configured to restrict unauthorized communication between network segments.

Security policy:

- Employee VLAN was prevented from accessing the IT VLAN.
- Other required network communication remained available.

Example security rule:

This control helps reduce the risk of lateral movement during a security incident.

## Testing and Validation

Security controls were tested before and after implementation.

### ACL Testing

Before ACL implementation:

- Employee devices were able to communicate with the IT network.

After ACL implementation:

- Employee devices were blocked from accessing the IT network.
- Authorized communication paths remained functional.

Testing method:

- ICMP ping tests between VLANs
- Verification of ACL behavior using Cisco IOS commands

## Project Screenshots

### Network Topology
![Network Topology](Screenshots/01_Network_Topology.png)

### VLAN Configuration
![VLAN Configuration](Screenshots/02_VLAN_Configuration.png)

### Trunk Configuration
![Trunk Configuration](Screenshots/03_Trunk_Configuration.png)

### Router Inter-VLAN Routing
![Router Subinterfaces](Screenshots/04_Router_Subinterfaces.png)

### ACL Testing - Before
![Before ACL Test](Screenshots/05_Before_ACL_Test.png)

### ACL Testing - After
![After ACL Test](Screenshots/06_After_ACL_Test.png)

### Server VLAN Configuration
![Server VLAN](Screenshots/07_Server_VLAN.png)

## Lessons Learned

Through this project, I gained hands-on experience with:

- Designing a segmented network architecture
- Configuring VLANs and trunk links
- Implementing inter-VLAN routing
- Applying ACL-based access controls
- Testing security controls through validation
- Documenting network configurations

This project strengthened my understanding of how network design decisions impact cybersecurity and access control.
## Skills Demonstrated

- Network segmentation using VLANs
- Cisco IOS configuration
- Switch port configuration
- 802.1Q trunking
- Router-on-a-stick inter-VLAN routing
- Access Control List (ACL) implementation
- Network troubleshooting and validation
- Security documentation
- Technical project documentation

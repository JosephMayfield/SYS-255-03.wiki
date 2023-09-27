## Introduction 
In this lab, we had to manually configure an IP address when connecting to a wifi or cellular network. This lab illustrates how DHCP works and why it is a core service in any network with clients. 

## 3 Other items Related To DHCP

DHCP Discover Packet:

Description: Initial broadcast message requesting an IP address.
Wireshark: Type "DHCP", subtype "DHCP Discover", source IP: 0.0.0.0, destination IP: 255.255.255.255.
DHCP Offer Packet:

Description: The server's response provides an available IP address and network configuration.
Wireshark: Type "DHCP", subtype "DHCP Offer", source IP: DHCP server, destination IP: Broadcast address.
DHCP Request and Ack Packet:

Description: Client's request for the offered IP, and server's acknowledgment.
Wireshark (Request): Type "DHCP", subtype "DHCP Request", source IP: Client (initially 0.0.0.0), destination IP: DHCP server.
Wireshark (Ack): Type "DHCP", subtype "DHCP Ack", source IP: DHCP server, destination IP: Client's offered IP.

## Deliverables 

![dev 1](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/50f895d9-84a4-44ca-80c2-81d0c31f03b9)

results of ipconfig /all.  With the DHCP server of 10.0.5.3, With my IP address in the scope that was set prior to this. With my domain name, netmask, and gateway which is set correctly.

![dev 2](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/52e9bda1-fff0-46b1-bd4c-4baab5dc567d)

The DHCP log is associated with wks01's request for DHCP information.

![dev 3](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/a2b642c6-b727-47fb-b0b0-9dcdf0e7bd00)

4 Key DHCP messages within Wireshark.










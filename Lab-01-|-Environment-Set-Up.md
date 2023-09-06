## Introduction
In this lab, we had to build a small enterprise network so that way we could have the base foundation for future labs within the class. This lab allows us to have remote access and leverage to the VMWare vsphere product. 

## Goal for this lab 
* Become familiar with our lab environment
* Configure our own firewalls that separate my local area network from other students in the class (SYS255-WAN) 
* Configure a single Windows 10 Workstation to communicate with the internet. 

# Deliverables and Screenshots 
Deliverable 1 

![Capture](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/f11cda3e-a93b-4fda-8418-5850d4f53063)

This screenshot shows a successful ping from Champlain. with one ICMP packet that was successful because the highlighted message shows 64 bytes returned, 1 packet was transmitted 1 packet was received, and there was 0.0% packet loss. 

Deliverable 2 

![deliver 2 lab 1](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/1c87bf76-835c-4103-bbdf-c09497d73c11)

In this screenshot it shows a list of commands within Windows Powershell of command saying whoami which shows us the computer name, then we ask for the hostname which shows us the host of the computer itself, and then we ping google.com which shows us a successful ping of 32 bytes returned and 1 packet sent and 1 packet received with 0% of packet loss. 

Deliverable 3

![deliverable 3 lab 01](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/4c8fa223-3adf-435e-88e1-8e42fa4a1946)

This is a successful navigation from the wks01 VM to the champlain.edu home page. 

Deliverable 4 

![Deliver 4 lab01](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/9d557e54-4937-49a0-8a52-5a2352997350)

This command shows a successful tracert command against the champlain.edu site with a maximum of three hops this command illustrates how the packets are being routed from my private LAN to my WAN.

## Technical Questions I Have
Deliverable 5 

* When minimizing the hops when running the tracert command why do we have to put a -h in between tracert and the website or IP address in the command? 
* When trying to get the internet connected to the windows system why is it so hard to get into the page to do so is there an easier way to do it. 
* Why did we need to make our own administrator user 








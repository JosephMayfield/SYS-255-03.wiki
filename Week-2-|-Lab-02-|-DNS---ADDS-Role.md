## Introduction
In this lab, we had to take a look at ADDS and DNS (Domain Name Server) set them up for our ad01 virtual machines configure their properties, and ping the servers from within the Windows Powershell. 

## Goal
The goal for this lab is to configure such a system on a Windows Server 2019 virtual machine that provides domain name and active directory services for the 10.0.5.0/24 network. 

## Deliverables and What They Are
 Deliverable 1:  On AD01, find the Active Directory Users and Computers App, and provide a screenshot showing that WKS01 has been successfully added to the domain.

![Deliv 1 Lab 2](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/7c9ffdb2-9888-46a8-a6b4-bda8cd114b5c)

Deliverable 2.  On AD01, select the two new users you have added and provide a screenshot.

![Deliv 2 lab 2](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/1d06be6b-c8f9-4be1-91ba-95b780b10410)

Deliverable 3.  From powershell or a command prompt on WKS01, provide the results of the following commands in one screenshot:
* nslookup 10.0.5.2 (this will perform a reverse dns query)
* nslookup fw01-yourname (this will query by host name)
* nslookup yourname.local (this will find the domain's DNS server)
* whoami (this will show that you are logged in as DOMAIN/User
* Hostname (this will show the name of your workstation)

![Deliv lab 3](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/707ef8c8-52c5-4fb1-9010-d344fec23930)

## What I Thought About This Lab
This lab was pretty simple and fun to do. I learned some new things and new ways that Domain Name Servers work. I did get stuck on some things like setting up the new Domain Name Server installation and pinging my server from Powershell but with time I had fixed it and solved the issue and figured it out. 



  
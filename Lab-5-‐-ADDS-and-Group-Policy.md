## Introduction 
In This lab, we took a look at adding groups, users, and different domain computers into our WKS01 VMs using our ad01 Vms 

## Objective

* Create an organizational unit (OU) in our domain.
* Create a group policy that enforces various options.
* Apply settings to the groups and computers in the newly created OU.

# Deliverables and What They Are

Login to WKS01 as Alice, and your desktop should not include the Recycle Bin.  Provide a screenshot showing both your VM name, the lack of Recycle Bin, and the results of gpresult /r (using Alice's account).

![unnamed](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/f45a78f9-a31f-481d-bbfc-5eb75ecd04e6)


Deliverable 2:  On WKS01, from an elevated domain administrative command prompt, issue the following commands:
gpupdate /force
gpresult /scope computer /r  
Provide a screenshot showing the DisableLastLogin Policy was applied.

![unnamed (1)](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/3e7abc65-4a24-44b2-b089-4de4895b9ab1)

Deliverable 3.  Sign out of WKS01, and provide a screenshot showing the changes to the login screen.  You should no longer see evidence of the last user who had logged in.

![unnamed (2)](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/6d26d7a5-a3c0-480a-adde-b77a9f35e12e)

## What Will I Do For The Assessment This Upcoming Week

I am going to first do the environmental setup because that one is quick and easy. When finished with that I'm going to do lab 02 while doing lab 03 at the same time making it more efficient to look at the directions carefully and then do lab 04 and lab 05 at the same time as well because they are both within the same domain and Vms. 











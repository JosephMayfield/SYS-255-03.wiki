## Introduction 

In this lab, we had to figure out how to disable SSH root user access to dhcp01. 

## Goal 
The goal of this lab is to figure out if we disabled the SSH root user access to log into dhcp01 correctly via root. 

## Deliverables And What They Are. 

Deliverable 1.  Once you are convinced that the root can no longer log in, provide a screenshot that shows how this failure was captured in the logs:

![Screenshot 2023-09-29 181513](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/8ce2433c-bce2-4a2c-ac12-832e72ac1eed)


Deliverable 2.  Figure out how to determine what root’s uid (user id) is.  What is it and based on the logs, what logic is used to prevent root login?

For SSH servers, the logic to block root login is controlled by the sshd_config file. The PermitRootLogin directive is utilized:

Allows root login, yes.

Allows root login using the public key rather than a password using prohibit-password or without-password.

No: Prohibits login as root.

By encouraging the usage of normal users with sudo rights for administrative duties, root login can be disabled to improve security.





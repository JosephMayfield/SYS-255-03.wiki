## Introduction
In this lab, we had to, find the dhcp01 Virtual Machine in your vsphere environment, & configure the network so that it is using your internal LAN segment. And don’t forget the Snapshot prior to powering dhcp01 on, if you like to have a backup before changing configurations. 

## 3 New Linux Commands
`alias ` You can give any shell text, such as a command or file name, a shortcut name by using an alias. You can save a ton of time while performing routine chores by using aliases.

`rm file_to_copy.txt ` Knowing how to remove files will be useful now that you know how to copy them.

The rm command can be used to delete files and directories. However, use caution since it can be very challenging (though not impossible) to recover files lost in this manner.

You would type: to remove a normal file.

 To transfer (or rename) files and directories around your file system, use the mv command.

You would input this command's name along with the source and destination files to use it: `mv source_file destination_folder/ `



## Screenshot and Deliverables
Deliverable 1.  Log in as the named user (not root!) and attempt to ping google.com, ad01 and fw01.  Provide a screenshot similar to the one below that shows the three successful pings.
![lab de 1](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/9e3cc7fa-ab16-473c-9de5-485eceda3607)

Deliverable 2.  Using WKS01, Provide a screenshot showing the successful ping using dhcp01's hostname only (leave off yourname.local).
![lab de 2](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/018dea27-bd45-4f9c-9cbb-31ebddde7efd)

Deliverable 3.  Provide a screenshot that shows a successful ssh session as your named Linux user from wks01:
![lab de 3](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/6a66a384-b05d-4e49-ba84-0b7bd27edd85)

Deliverable 4:  Provide the first 10 commands recorded in your history file:
![lab de 4](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/e98ec029-1d58-4534-9ad8-88e9b52ba797)

Deliverable 5.  This is a two-part question:
What security implications does this file represent?  List at least one pro and one con.

Benefits:

Audit Trail: It enables administrators to examine user-executed commands, supporting incident investigation, security policy enforcement, and troubleshooting.

Reproducibility: Users can quickly remember and run prior instructions again, saving time on difficult or time-consuming tasks.

Risks:



Exposure of Sensitive Information: If the history file is not correctly managed, it may be possible for users to mistakenly input sensitive information, such as encryption keys or passwords.

What command is used to clear bash history? 
The command would be: history -c 





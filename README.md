Swap Space Management in CentOS Stream 9


Overview

This repository provides a comprehensive hands-on guide to Swap Space management in CentOS Stream 9 using VMware Workstation.

The guide explains the concept of swap memory, when it is used, and demonstrates two methods of managing swap space:

Classic Swap Partition
Logical Volume Manager (LVM)

The document includes theoretical background, practical Linux commands, and screenshots for each step.

Objectives
Understand the purpose of Swap Space in Linux.
Learn the difference between RAM and Swap.
Create a traditional Swap Partition.
Activate and verify Swap Space.
Configure persistent Swap through /etc/fstab.
Extend Swap Space using LVM.
Verify storage changes using Linux utilities.
Topics Covered
1. Introduction to Swap Space
What is Swap?
Swap vs Virtual Memory
Recommended Swap sizes
Advantages and limitations
2. Traditional Swap Partition
Add a new virtual disk
Detect the new disk
Create a partition using fdisk
Format the partition with mkswap
Enable Swap using swapon
Verify using swapon and free
Configure automatic mounting in /etc/fstab
3. Swap Management with LVM
Create a Physical Volume (PV)
Extend the Volume Group (VG)
Extend the Swap Logical Volume (LV)
Recreate Swap metadata
Reactivate Swap
Verify the new Swap capacity
Requirements
VMware Workstation
CentOS Stream 9
Root/Sudo privileges
Additional virtual disks
Basic Linux command-line knowledge
Learning Outcomes

After completing this lab you will be able to:

Configure Swap Space using the traditional method.
Manage Swap Space with LVM.
Extend existing Swap without reinstalling the operating system.
Understand Linux memory management basics.
Verify Swap configuration using standard Linux commands.


# Screenshots

![img](images/swap-info.png)
![img](images/lvm-part-2(8).png)
![img](images/lvm-part-2(9).png)

# Author

**Duha Naasan**

System Administrator | Linux Administrator | Windows Server Administrator

- GitHub: https://github.com/DUHA-na
- LinkedIn: https://linkedin.com/in/duha-naasan
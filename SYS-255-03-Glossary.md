+ ### OpnSense
  - OPNsense is an open-sourced firewall and routing system to machines that have two NICs (Network Interface Cards) (for LAN and WAN). It offers actions such as reassigning interfaces, assigning interface IP addresses, and accessing a shell.
  - In LAB01, we used OPNsense to provide routing between the LAN and the WAN from a VSphere environment.
+ ### Interface
  - An Interface is the point of connectivity between devices; typically, it may be used to connect a machine to a public or private network. It may be implemented through software or through a NIC.
  - In LAB01, we connected the machine (using OpnSense) through two interfaces -- em0 and em1 -- to WAN and LAN connections, respectively.
+ ### Upstream Gateway
  - (IPv4) Upstream Gateway tells OpnSense to treat the interface as a WAN and directs traffic to the correct destination. Typically, it is used to connect a router to a different network segment through the same WAN interface.
  - In LAB01, the Upstream Gateway for the WAN was set to 10.0.17.2 to connect the WAN to CYBER domain. The LAN had no Upstream Gateway assigned because the machine being used functioned as the gateway.
+ ### Active Directory
  - An Active Directory (AD) is a tool developed by Microsoft to manage computers and systems on a network. On Windows machines, it is combined with DNS (Domain name Server) on one platform in order to provide services to direct users to a destination's IP address given its domain or host name. ADs are used to manage domains, users, privileges, and objects within the network. Its structure is composed of domains, trees, and forests.
  - In LAB02, we set up and managed an Active Directory made up of Windows 10 Workstation (wks10) and OpenSns Firewall (fw01). Inside the Active Directory "Users and Computers" explorer on ad10 VM, we can browse through Computers and Users within the set-up domain. In the lab, we used this interface to organize the machines on the network, create users, assign PTR records, and assign privileges and groups to the users.
+ ### Domain
  - A domain refers to several objects (such as users, devices, or servers) within the same database. It is used to manage user functions and privileges within the group (domain). Domains are usually controlled by "domain controllers" or domain administrators, who can edit, add, or remove features, roles, privileges, access, etc. of the users and devices within the domain.
  - In LAB02, we configured and controlled a domain from the Active Directory (ad01) machine. We created a forest for our domain (alexandra.local, in the .local Top Level Domain (TLD)); then, each machine had its own domain name (such as fw01.alexandra.local) that was managed by the domain controller.
+ ### Forest
  - Multiple domains may be combined into a group called a "tree," multiple of which can be grouped together to make a forest. Members of specific trees or forests may be assigned special access right or privileges. The forest, trees, and domains are managed by the Active Directory.
  - In LAB02, we created a forest to maintain the directory, users, and machines involved in the lab.
+ ### PTR Record
  - The PTR (Pointer) Record configures reverse lookups for DNS (Reverse DNS), such as for resolving IP addresses to hostnames. PTR Records work in conjunction with A records as they do the reverse work of each other.
  - In LAB02, we connected a PTR record between the firewall machine (fw01) and the Active Directory so that the AD and the workstation would be able to ping the firewall from the IP address and have the hostname be returned.
+ ### Wheel Group
  - Adding a user to the Wheel group in Linux (CentOS) gives them administrative access to use command modifiers such as "sudo." These people can also be called "sudoers"
  - To add a user (charles) to the wheel group:
    - Log in to root user
    - Create a user (optional): `adduser charles`
    - Give the user a password (optional): `passwd charles` (then press enter, enter and confirm password) 
    - Add user into wheel group: `usermod -aG wheel charles`
    - charles now may use "sudo" and "su"
  - In LAB03, we needed to add a user of the CentOS VM to the "wheel" group in order to give him access to files in the /etc/ directory for modification and access.
+ ### SSH
  - SSH (Secure Shell) is a protocol that allows users to access other machines remotely and access certain utilities from the terminal. Typically, it is used by system administrators to gain access to other machines on the network if the network or machine is configured in such a way that allows SSH connections to move, modify, or create files. Windows 10 comes with a preconfigured SSH utility, whereas other machines may need to use a program application such as PuTTy. By default, it listens on Port 22.
  - In LAB03, we used SSH to test connectivity between two machines (Windows 10 to CentOS) and access the .bash_history file to access the history of commands run by CentOS. The .bash_history folder is important file that may be dangerous if an attacker gains access to it because they may view and collect sensitive information ran by the user before the SSH connection.
  - In LAB04, we...
  - How to disable root login of Linux machine:
    - edit the /etc/ssh/ssdh_config file (```vi /etc/ssh/sshd_config```)
    - find "```#PermitRootLogin yes```" under "#Authentication"
    - change it to "PermitRootLogin no" by removing the comment and changing <b>yes</b> to <b>no</b>
    - save it by exiting (Esc) then write+quit (:wq)
    - start the SSH process by using command: ```systemctl restart sshd```
+ ### Root
  - The Root (in terms of Linux) is the user/account on a Linux machine that has access and ability to run any and all commands on the machine. A user with root access or root privilege has absolute power over the OS, including granting or altering privileges of other users. <i>Also, the top-level directory of Linux OS is also called the "root" because it is the top of the subdirectory tree below it.</i>
  - In LAB03, we granted a user of CentOS to be part of the Wheel group (see above for explanation). In this case, we need root access to grant privileges to the user by logging into the Root user and adding the user to Wheel Group. Then, once the user is part of the Wheel Group, they are granted access to administrative rights, similar to the root.
+ ### Static IP
  - A static IP is a IP address that remains static, or the same, without being automatically assigned or reassigned to a network.
  - In LAB03, we needed to assign a static IP to the CentOS Linux Machine.
  - To set up a static IP on Linux:
    - View the current IP configuration with `ifconfig`. Under the first adapter heading (ens192), find "inet" -- the address that follows (if present) is the IP address
    - Change directory to /etc/sysconfig/network-scripts, then edit the <b>ifcfg-ens192</b> file (with nano, vim, or vi) to include the following values (where IPADDR field is the IP you want to statically assign to it) (`cd /etc/sysconfic/network-scripts` > `nano ifcfg-ens192`):
      - `BOOTPROTO=none`
      - `ONBOOT=yes`
      - `IPADDR=10.0.5.3`
      - `PREFIX=24`
      - `GATEWAY=10.0.5.2`
      - `DNS1=10.0.5.5`
      - `DOMAIN=example.local`
    - Restart the network using the command `systemctl restart network`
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

+ ### Root
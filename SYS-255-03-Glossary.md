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
  - In LAB02, 
+ ### Forest
  - Multiple domains may be combined into a group called a "tree," multiple of which can be grouped together to make a forest. Members of specific trees or forests may be assigned special access right or privileges.
+ ### PTR Record
  -
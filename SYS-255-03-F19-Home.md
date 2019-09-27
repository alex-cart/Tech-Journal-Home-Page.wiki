# Tech Journal Entries:
<img src="https://media0.giphy.com/media/CO8wN7YrZ3X0Y/source.gif" width="1000" height="300" /> <br/>
## 09/04/2019 <br/>
+ <b>LAB 01 - Virtual Firewall and Windows 10 Configuration </b>: 
  - In this lab, we configured a OpnSense firewall on a VSphere Virtual Machine; using this, we were able to isolate the machine to having its own IP in the LAN; then we were able to configure a Windows 10 Workstation (wks01) to communicate outside the LAN using a WAN. The firewall was set up intermediary to act as a gateway from a host machine to the WAN.
  - Items for research:
    - [OpnSense](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#opnsense)
    - [Interface](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#interface)
    - [Upstream Gateway](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#upstream-gateway)
  - Other Notes: Using tracert to trace the hops between connections: 
    - ><b> tracert -h 3 www.champlain.edu </b>
    - <b> tracert </b> command shows the hops that a connection needs to make to reach the destination.
    - The parameter <b> -h [number] </b> defines the maximum hops that it may use; <em> in this case -h 3 sets it to 3 maximum hops </em>
    - www.champlain.edu is the destination
    - In the output, the first line shows the first hop to the LAN IP (10.0.5.2)
    - The next hop goes to the WAN IP (10.0.17.2)
    - The final hop reaches 192.168.4.250, which is the IP address of the website, www.champlain.edu
+ <b>VSphere Remote Access Lab</b>
  - In this lab, we used Champlain's ViewPortal to access Remote Student VDI Instance, then accessed VCenter to have access to VMs for class from remote desktops. From here, we may access Virtual Machines, such as fw01 (firewall through OpnSense) and wks01 (Windows 10 workstation)
  - Items for Research:
    - none

## 09/11/2019 <br/>
+ <b>LAB 02 - DNS and the ADDS Roles </b>
  - In this lab, we added the VM machines (ad01, fw01, and wks01) into a domain, then created a forest through which the domain, the machines, and all their users were connected. We created an Active Directory that worked with the DNS server in order to reach the hosts using both the hostnames and the IP addresses associated in order to optimize communications between machines. From the Windows Server virtual machine, we hosted an Active Directory that provided domain names and other Active Directory services and maintenance to the entire network.
  - Items for Research:
    - [Active Directory](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#activedirectory)
    - [Domain](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#domain)
    - [Forest](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#forest)
    - [PTR Record](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#ptrrecord)
+ <b>A Deeper look into DNS

## 09/18/2019
+ <b>LAB 03 - Linux </b>
  - In this lab, we connected both Linux and Windows machines to a network to create a heterogeneous environment. We introduced CentOS into our domain and worked to be able to manage it under the Domain Controller/Domain Admin's control.
    - First, we configured the CentOS DHCP machine to connect to the same network as our other VMs with a new static IP Address (see [Glossary](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#static-ip)). We assigned its DNS to be the address of our Active Directory and the Gateway to that of the Firewall VM, as well as the domain to be "alexandra.local," the domain name of the domain.
    - Then, we tested connectivity between the CentOS VM and external addresses through the ping command, which worked. In order to be able to ping between machines in the network, we needed to incorporate an A and a PTR record for the DHCP01 machine through the AD01 machine. After this step, we were able to ping to and from the DHCP01 CentOS machine.
    - We also tested the functionality of SSH from the Windows AD01 machine into the CentOS DHCP01 machine using the "ssh" command, specifying the user and hostname of the DHCP01 machine ("ssh alexandra@dhcp01-alexandra").
    - With our access through SSH, we can view and potentially modify files inside the CentOS computer, such as the .bash_history file to view previously run commands.
      - Open AD01 VM, open powershell, type `ssh alexandra@dhcp01-alexandra` -- ssh [username]@[hostname/IP]
  - Items for research:
    - [Wheel Group](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#wheel-group)
    - [SSH](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#ssh)
    - [Root](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#root)
    - [Set a Static IP](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#static-ip)

## 09/25/2019
+ <b>LAB 04 - DHCP</b>
  - In this lab, we used DHCP to assign IPs to machines dynamically. To do so, we first need to configure the DHCP services through a config file, <i>/etc/dhcp/dhcpd.conf</i> from the dhcp01 machine to include a section for the subnet information. This includes indicating the router (10.0.5.2), the subnet mask (255.255.255.0), the domain name (alexandra.local), and the domain name server (10.0.5.5), with the host range from 10.0.5.100 to 10.0.5.150. Any configurations done to change DHCP require that DHCP services get restarted, using "systemctl start dhcpd" then "systemctl enable dhcpd" to re-enable it. We also configured the DHCP machine to allow ICMP and SSH requests via enabling the firewall (firewall-cmd --list-all ; firewall-cmd --add-service=dhcp --permanent ; firewall-cmd --reload ; firewall-cmd --list-all). Finally, we need to connect the Windows10 machine to the DHCP server so that the DHCP can dynamically assign it its IP address. If all is configured correctly, then it will work when calling ipconfig.
  - Items for Research:
    - [SSH Login](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#ssh)
    
+ ### <b>Securing SSH Assignment</b>
  - How to disable root login of Linux machine:
    - edit the /etc/ssh/ssdh_config file (```vi /etc/ssh/sshd_config```)
    - find "```#PermitRootLogin yes```" under "#Authentication"
    - change it to "PermitRootLogin no" by removing the comment and changing <b>yes</b> to <b>no</b>
    - save it by exiting (Esc) then write+quit (:wq)
    - start the SSH process by using command: ```systemctl restart sshd```

+ ### <b>Linux Permissions</b>
  - To create user:
    - ```useradd alex```
  - To add a password:
    - ```passwd alex```
  - To create group:
    - ```groupadd *groupname*```
  - To put a user in a group:
    - ```usermod -aG *groupname* alex```
  - Change folder's owner group
    - ```chgrp *groupname* /filepath```
  - To change permissions: <br/>
<img src="https://media0.giphy.com/media/3otPoIohp3elV46VEY/giphy.gif" width="300"  /> <br/>
    - ```chmod u+rwx,g+rwx,o-rwx /filepath```
    - u = user, g = group, o = other; (+) adds permissions, (-) removes permissions; filename can be file or directory
    - `chmod 777`
    - u/g/o : 4=read, 2=write, 1=execute
  - To change owner of a file/directory:
    - ```chown alex /filepath```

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



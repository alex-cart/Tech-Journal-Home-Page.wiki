[Link to my Google Drive](https://docs.google.com/document/d/15PqtBkjausvSkwQR472LRkb4iIvr1GsqsuZb6_6DMKY/edit?usp=sharing)
# How to redo 5 weeks of work:
1. AD : install the things
## LAB 01
2. To add the firewall (fw01):
    * Open Actions > Edit settings > Set the adapters to the correct LAN and WAN
    * Assign the first network adapter to WAN, second network adapter to LAN-yourname
3. The default username and password for opnsense is root/Ch@mpl@1n!19
4. Reassign Interfaces: 
    * Select option 1 
    * Do not configure VLANs now
    * The WAN interface name should be changed to em0
    * The LAN interface name should be changed to em1
    * When prompted for an optional interface, just select <ENTER>
5. Set Interface IP address
    * WAN interface
      * Select 2 to Set interface IP Address
      * Select 2 again to pick the WAN interface
      * no DHCP to configure WAN IPv4
      * Enter an address that is described here (10.0.17.x/24)
      * set subnet mask to 24
      * set upstream gateway to 10.0.17.2
      * use gateway as IPv4 name server
      * no IPv6 or DHCP of it, bypass IPv6 configuration
      * no to HTTP for GUI
    * LAN interface
      * Select 2 to configure other interface’s IP address
      * Select 1 to pick LAN interface
      * not using DHCP
      * LAN IP address: 10.0.5.2, 24-bit submask
      * no upstream LAN gateway, no DHCP
      * bypass IPv6 configuration
      * do not enable DHCP, do not revert HTTP
6. Configure Win10 machine
    * Network Adapter 1 = LAN-yourname
    * IPv4 Properties:
      * IP address: 10.0.5.100
      * Sub: 255.255.255.0
      * DG: 10.0.5.2
      * Preferred DNS: 10.0.5.2
    * rename the hostname to wks01-yourname (may need to restart)
7. Navigate to fw01's IP LAN IP address through web browser … 10.0.5.2
    * Use the same password you used when logging into the OpnSense console
    * The following are screens where you need to change the default.
      * System Wizard: General Information
        * Hostname: fw1-yourname
        * Domain: yourname.local
      * System Wizard:  Configure WAN Interface
        * RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
      * System Wizard:  Set Root Password
        * Up to you.  If you set it you need to remember it.
8. test… you should now be able to ping fw01 to champlain.edu through option 8 <b> <i>Deliverable 3</b> </i>
9. test… workstation should also be able to ping to the internet <b> <i> Deliverable 1 </i> </b>
## LAB 02
10. Server 2019 set Network adapter 1 to be LAN
11. Skip the product key, windows will continue without it
12. Create administrator password
13. Initiate the local server manager, Configure the following:
    * IP Address 10.0.5.5
    * Netmask 255.255.255.0
    * Gateway 10.0.5.2 (fw01 must be running)
    * DNS 10.0.5.2
    * If prompted, select yes for the discoverable option
    * Set time to UTC-5:00 Easter Time
    * Computer name ad01-yourname
    * reboot
14. Check networking(whoami, ping google)
15. In server manager, from the manage menu, select Manage -> add roles and features
16. Active Directory Domain Services -> Add Features then select Active Directory Domain Services
17. Choose restart destination server option, select yes
18. Promotion
    * In top right click the flag, click the link that says “promote this server to a domain controller”
    * This will open a configuration wizard, select add a new forest, name it yourname.local
    * DNS Error - Don’t give a shit, literally doesn’t matter
    * After you reboot and log back in you should be domain admin instead of local admin
19. Adding DNS Records
    * Open DNS Manager from Server Manager
    * Expand forward lookup zones
    * Under ad01-yourname right click and select New Host (A or AAA)
      * Name: fw01-yourname IPAddress: 10.0.5.2, select Create associated pointer (PTR) Record
    * Expand Reverse Lookup Zones
    * Select New Zone…
      * Network ID : 10.0.5
      * Create new PTR records for fw01 and ad01 by unchecking, applying, and checking the update PTR record check box in 20. the forward references you previously created for fw01 and ad01
    * Create Named Users on ad01
    * Under AD DS select Active Directory Users and Computers from AD01-yourname
    * Under the “Users” folder add a new User
      * This user will be “first.lastname-adm” uncheck “this user will have to change password on next login”
        * Under groups add this previous user to Domain Admins
    * Add another user
      * This user will just be “first.lastname”
21. Preparing wks01 to join yourname.local
    * Set ws01’s DNS to 10.0.5.5 under the IPv4 properties
22. Joining wks01 to the domain
    * Control Panel > System and Security > System > ... Change hostname: wks01-yourname and Domain: yourname
    * When prompted for an admin password use the one you created on ad01
    * Restart the wks01
    * On AD01, find Active Directory Users and Computers ... find the WKS01 computer in > Computers, find the new users in > Users
  + Login to WKS01 normal user, open Powershell to do nslookup on the IPs of other machines <b> <i>Deliverable 2</i></b>
## LAB 03
23. In Vsphere environment, configure CentOS/dhcp01 to use LAN-yourname
    * Default root password for CentOS is root/Ch@mpl@1n!19
24. Configure the Network
    * edit interface settings, vim /etc/sysconfig/network-scripts/ifcfg-ens192, note: ifcfg-ens192 might change the specific file name
    * edit/add the following lines:
      * BOOTPROTO=none
      * ONBOOT=yes
      * IPADDR=10.0.5.3
      * PREFIX=24
      * GATEWAY=10.0.5.2
      * DNS1=10.0.5.5
      * DOMAIN=yourname.local
    * restart network: ```systemctl restart network```
25. Add a user who is member of wheel group
    * log into root
    * useradd nameofuser … (yourname)
    * passwd nameofuser > enter password
    * usermod -aG wheel nameofuser
    * test…. should be able to ping google, ad02-yourname, fw02-yourname,
    * should be able to ping dhcp01-yourname
26. Add an A and PTR record for dhcp01 to DNS config on ad01
    * In the AD01 machine…
    * Go to DNS Manager > DNS > ad01-yourname.yourname.local > Forward Lookup Zones > yourname.local > Right-click, New Host (A or AAAA)
    * add new host dhcp02-yourname, IP address 10.0.5.3, “create associated pointer (PTR) record” <b><i>Deliverable 7</i></b>
    * test… ping from wks01 to dhcp02-yourname
27. test… SSH into yourname@dhcp01-yourname (ssh yourname@dhcp01-yourname)
## LAB 04
28. SSH from ad01 into dhcp01 (ssh yourname@dhcp01-yourname)
29. Install dhcp
    * `sudo yum install dhcp`
30. Configure dhcp
    * Enter root (root@dhcp01-yourname): sudo -i
    * Edit configuration: nano/vim `/etc/dhcp/dhcpd.conf`
      * Add the following section to the end of the file:
```
subnet 10.0.5.0 netmask 255.255.255.0 {
	option routers 10.0.5.2;
	option subnet-mask 255.255.255.0;
	option domain-name “yourname.local”;
	option domain-name-servers 10.0.5.5;
	range 10.0.5.100 10.0.5.150;
} 
```
31. Start DHCP services from root
    * `systemctl start dhcpd`
32. Enable service to start at boot
    * `systemctl enable dhcpd`
33. Configure firewall to allow incoming DHCP requests
    * `firewall-cmd --list-all`
    * `firewall-cmd --add-service=dhcp --permanent`
    * `firewall-cmd --reload`
    * `firewall-cmd --list-all`
34. Loginto WKS01...Reconfigure networking on WKS01 to use dynamic addressing
    * Open Ethernet Properties > IPv4 Properties
      * Check, “Obtain an IP address automatically”
      * Check, “Obtain DNS server address automatically”
      * make sure to close all the windows in order for it to apply
35. WKS01 - Release current DHCP and renew it
    * `ipconfig /release`
    * `ipconfig /renew`
    * `ipconfig /all` <b><i> Deliverable 6</i></b>
    * DHCP: login to user, get to root (`sudo -i`), `nslookup 10.0.5.6`, `cat /var/log/messages | grep -i wks`<b><i>Deliverable 5</i></b>
## Linux File Permissions Assignment <probably doesn't need to be done>
36. Key:
    * To create user:
      * `useradd username`
    * To add a password:
      * `passwd username`
    * To create group:
      * `groupadd groupname`
    * To put a user in a group:
      * `usermod -aG groupname username`
    * Change folder's owner group
      * `chgrp groupname /filepath`
    * To change permissions:
      * `chmod u+rwx,g+rwx,o-rwx /filepath`
      * u = user, g = group, o = other; (+) adds permissions, (-) removes permissions; filename can be file or directory
      * `chmod 777`
      * u/g/o : 4=read, 2=write, 1=execute
    * To change owner of a file/directory:
      * `chown username /filepath`
37. What we did in the lab:
    * create users alice, bob, and charlie
    * bob should be in marketing and accounting group
    * alice should be in management and accounting group
    * charlie should not be in any group
## Securing SSH Assignment <probably doesn't need to be done>
38. How to disable root login of Linux machine:
    * edit the /etc/ssh/ssdh_config file (vim /etc/ssh/sshd_config)
    * find "#PermitRootLogin yes" under "#Authentication", change it to "PermitRootLogin no" by removing the comment and changing yes to no
    * save and exit
39. start the SSH process by using command: systemctl restart sshd
## LAB 05
40. OU structure creation
    * Under Active Directory Users and Computers go to yourname.local, right click, select New -> Organizational Unit
      * Create one called SYS255
        * Create a folder under that for “Accounts” “Computers” “Groups”
    * Under accounts create alice, bob, and charlie
41. Drag WKS01 from yourname.local\computers to SYS255 OU
42. Add a global security group called custom-desktop with users alice and bob
43. Select SYS255 OU and create a new group policy called sys255-desktop the right click and select edit
44. Add the custom desktop group and  domain computers to the security filter and remove authenticated users
45. Domain Computers -> Delegation->Advanced(Uncheck Apply Group Policy, Select Deny)
46. Select edit on the sys255-desktop policy <br/>
~47. Its done; cocktail party~


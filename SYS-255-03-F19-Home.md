# Tech Journal Entries:
<img src="https://media0.giphy.com/media/CO8wN7YrZ3X0Y/source.gif" width="1000" height="300" /> <br/>
## 09/04/2019 <br/>
### <b>LAB 01 - Virtual Firewall and Windows 10 Configuration </b>: 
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
### <b>VSphere Remote Access Lab</b>
  - In this lab, we used Champlain's ViewPortal to access Remote Student VDI Instance, then accessed VCenter to have access to VMs for class from remote desktops. From here, we may access Virtual Machines, such as fw01 (firewall through OpnSense) and wks01 (Windows 10 workstation)
  - Items for Research:
    - none

## 09/11/2019 <br/>
### <b>LAB 02 - DNS and the ADDS Roles </b>
  - In this lab, we added the VM machines (ad01, fw01, and wks01) into a domain, then created a forest through which the domain, the machines, and all their users were connected. We created an Active Directory that worked with the DNS server in order to reach the hosts using both the hostnames and the IP addresses associated in order to optimize communications between machines. From the Windows Server virtual machine, we hosted an Active Directory that provided domain names and other Active Directory services and maintenance to the entire network.
  - Items for Research:
    - [Active Directory](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#activedirectory)
    - [Domain](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#domain)
    - [Forest](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#forest)
    - [PTR Record](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#ptrrecord)
+ <b>A Deeper look into DNS

## 09/18/2019
### <b>LAB 03 - Linux </b>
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
### <b>LAB 04 - DHCP</b>
  - In this lab, we used DHCP to assign IPs to machines dynamically. To do so, we first need to configure the DHCP services through a config file, <i>/etc/dhcp/dhcpd.conf</i> from the dhcp01 machine to include a section for the subnet information. This includes indicating the router (10.0.5.2), the subnet mask (255.255.255.0), the domain name (alexandra.local), and the domain name server (10.0.5.5), with the host range from 10.0.5.100 to 10.0.5.150. Any configurations done to change DHCP require that DHCP services get restarted, using "systemctl start dhcpd" then "systemctl enable dhcpd" to re-enable it. We also configured the DHCP machine to allow ICMP and SSH requests via enabling the firewall (firewall-cmd --list-all ; firewall-cmd --add-service=dhcp --permanent ; firewall-cmd --reload ; firewall-cmd --list-all). Finally, we need to connect the Windows10 machine to the DHCP server so that the DHCP can dynamically assign it its IP address. If all is configured correctly, then it will work when calling ipconfig.
  - Items for Research:
    - [SSH Login](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-03-Glossary#ssh)
    
 ### <b>Securing SSH Assignment</b>
  - How to disable root login of Linux machine:
    - edit the /etc/ssh/ssdh_config file (```vi /etc/ssh/sshd_config```)
    - find "```#PermitRootLogin yes```" under "#Authentication"
    - change it to "PermitRootLogin no" by removing the comment and changing <b>yes</b> to <b>no</b>
    - save it by exiting (Esc) then write+quit (:wq)
    - start the SSH process by using command: ```systemctl restart sshd```

 ### <b>Linux Permissions</b>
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
## 10/2/2019
+ ### <b>Ass</b>essment Ⅎnɔʞsɥᴉʇ
  - [Here is link to my guide](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/SYS-255-04-Assessment-1-Guide)
  - Quick Resources:  
    - [LAB 01 - Win10 config](https://docs.google.com/document/d/1-XcJ2gEjgBkTEluPB4NYKCjHchag2m1UZANIAqLSLMU/edit)
    - [LAB 02 - Server 2019, ADDS, DNS](https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit)
    - [LAB 03 - Linux Config](https://docs.google.com/document/d/125Ow1J6dk_h_MnZB4vrpCgLh4LokoBaU-RCKISzvHsY/edit)
    - [LAB 04 - DHCP](https://docs.google.com/document/d/1xNNudD7ch0pSXqaX4MQz4uvHGico4nzwpXnDekzWbws/edit)
    - [LAB 05 - ADDS/GP](https://docs.google.com/document/d/1x9crY4B8ykKc1JTd3JYN8G-cKPt9YJsb_GH1wrTxhoo/edit)
  - Assessment Guidelines:
    - Configure a firewall
    - Domain Controller -- configure ADDS
    - DHCP Server
    - Join a workstation to the domain and network via DHCP
  - Tips:
    - Allow RFC 1918 on OpnSense after configuration
    - DHCP and ADDS  can be build in parallel
    - In all cases, the netmask is 255.255.255.0
    - 10.0.5.x/24 nmtui
    - systemctl restart service
    - firewall-cmd permanent and reload
    - vSphere Network Adapters
    - Close all windows ip configuration windows for changes to take effect
    - PTR records, refresh the page
  - Criteria:
    1. (4 Points) whoami, ipconfig, tracert
        - On WKS02 Using powershell or cmd.exe, provide screenshots similar to the one below that shows: 
          * `whoami` <b>(1 Point)</b> looking for a named domain user account 
          * `ipconfig /all` <b>(2 Points)</b> looking for DHCP provided ip in the 150-200 range, correct gateway, dns, domain as well as a properly named host 
          * `tracert -h 3 champlain.edu` <b>(1 Point)</b> looking for first three hops through your LAN default gateway, the SYS255 default gateway and the CYBER.LOCAL default gateway 
    2. (4 Points) nslookup
        - Provide a screenshot that shows a nslookup/PTR lookup of the following IP addresses from WKS02 (4 points): 
          - 10.0.5.2
          - 10.0.5.4
          - 10.0.5.6 
        - Looking for appropriately named A records. Server should not be "unknown" 
    3. (2 Points) champlain.edu
        -  Provide a screenshot showing a browsing session between wks02 and champlain.edu, make sure to grab the wks02 banner for screenshot 
    4. (3 Points) Get-ADComputer, Get-ADGroup
        - On ADO2, as the named domain admin, provide the output of the following commands: 
          - `Get-ADComputer -Filter "*"` <b>(2 points)</b> - Looking for ad02 and wks02 and you better be logged in as a named administrative user. 
          - `Get-ADGroup` <b>(1 points)</b> Looking for the named admin and user. 
Use the following Powershell commands: `Get-ADGroup - Identity "Domain Users" - Property member`, `Get-ADGroup -Identity "Domain Admin" - Property member` 
    5. (5 Points) sudo -1, nslookup, messages
        - On DHCPO2, provide a screenshot (with vSphere dhcp02 banner) showing the following: login as a named user and 
          - `sudo -i` to root (2 points) 
          - `nslookup 10.0.5.6` (1 point) 
          - `cat /var/log/messages | grep -i wks` - (2 points) looking for indications that WKS02 received an IP address from DHCP02
    6. (2 Points) 10.0.3.33 & DHCP
        - Re-configure DHCPO2 to have the IP address of: 10.0.5.33 Make sure you update the A and PTR records for DHCP02 IP in DNS on WKS02, release and renew your ip address 
          - `ipconfig /release`
          - `ipconfig /renew`
        - Provide a screenshot that similar to the one below that shows `ipconfig /all` looking for a new DHCP server as well as a valid IP address
    7. (1 Point) PTR
        - On WKS02, run an nslookup 10.0.5.33. Looking for indications that you adjusted the PTR and A records for dhcp02. 

## 10/15/2019
 + ### <b> LAB 06 - Server Core / Remote Administrator Tools </b>
    - How to allow users to log in (I've been having trouble with this)
      - So if you create a user in AD under <i>Active Directory Users and Computers</i> > SYS255 OU > Users, and apply the users as domain users, you <i>should</i> be able to log into these accounts from any computer in the domain... however this may not happen by default
      - To fix this, go into Group Policy editor
      - Domain > Group Policy Objects > Default Domain Controller Policy > right-click > Edit
      - Computer Configuration > Policies > Windows Settings > Security Settings
      - Local Policies > User Rights Assignment > <i>Allow Log on Locally</i>
      - Add User or Group > add users to this policy
    - How to create a mapped drive using Group Policies through Active Directory
      - Open Group Policy Management
      - Right-click on the domain, <i>Create new GPO in this domain </i>.... name it something ("Mapped Drives")
      - Right-click on the GPO you just created, select <i>Edit</i>
      - User Configuration > Preferences > Windows Settings > Drive Maps > <i>right-click</i> > New... Mapped Drive
[![](https://drive.google.com/uc?export=view&id=1_nQROMf_5EiyY0BCa5I0eGWN1FwVSlgs)](https://drive.google.com/uc?export=view&id=1_nQROMf_5EiyY0BCa5I0eGWN1FwVSlgs)
    - Make this mapped drive only apply to a User Group
      - Common tab > Select "Run in logged-on user's security context" and "Item-level targeting"
      - Targeting... > New Item > Security Group > Group: ALEXANDRA\Sales-Users > Check "User in group"
      - Okay... back to New Drive Properties... Apply Okay
    - Restart the target machines (WKS02) 
## 10/23/2019
### LAB07 - File Transfer
How to edit and push information from Linux machine to your GitHub repository.

#### A new Repository:
* Create a new Repo on GitHub
* Install Git on Linux machine
  * `sudo apt install git-all` ... it will take a while
* Clone the package
  * `git clone URL` where URL = URL given on software's GIT Page if applicable
* Create Local repository
  * `mkdir ~/REPONAME ; cd ~/REPONAME`
* Create new files if you want... for example, a readme. If you save it as README.md, it will be the file to automatically open at the homepage of the Repository
  * `git add README.md`
  * `echo "Welcome to my badass Repository" >> README.md`
  * `git commit -m "first commit"`
  * `git remote add origin git@github.com:alex-cart/Tech-Journal-Home-Page.git`
  * `git push -u origin master`
* Check the status of how updated the current repo is
  * `git status`
  * You will see something like: <b>"     new file: README.md"</b>... this means that there is a new file in the local repo that hasn't been pushed to the github repo
* Configure your account
  * `git config --global user.email YOUREMAIL`
  * `git config --global user.name "FULL NAME"`... as seen on GitHub
* Create a commit... <i> a record of the files you've changed... <b> it is necessary </b></i>
  * `git commit -m "Here is my important commit"`
  * <i>You should get a message like "[master (root-commit) xxxxxxx] Here is my important commit \n x files changed, x insertions(+), x deletions(-) \n create mode xxxxxx file.txt"
* Create a new branch to push it to GitHub
  * `git checkout -b BRANCHNAME`
* Push the data from our local repo
  * `git remote add origin URL` where URL is the URL of the new repo you made in GitHub
  * `git push -u origin master`
  * login

#### To edit the repo you already made:
* Reinitialize the repo
  * `git init`
* Make the edit... for example, edit the README.md
  * `echo "this is a change" >> README.md`
  * check that the `git status` lists the modification. Take note of the branch, <i>"On branch <b>BRANCHNAME </b>"</i>
* Add the changed file(s)
  * `git add README.md`
* Add a commit to the new edit
  * `git commit -m "A spicey update to README.md"`
  * Again, you should get a message that says "<i>[BRANCHNAME xxxxxxx] A spicey update to README.md \n x files changed, x insertions(+)</i>...."
* Switch to the branch
  * `git checkout BRANCHNAME`
* Push it
  * `git push -u origin BRANCHNAME`
  * login
  * You should now see a message saying, "<i>Counting objects: x, done. \n Compressing objects: 100% (x/x), done..."</i>
* You need to accept the branch merge from GitHub website

## 10/30/2019
### LAB08 - Apache Lab
* In this lab, we set up web01 CentOS 7 machine to access its web client through HTTP and HTTPS by other machines on the network and to be part of the domain we set up (alexandra.local). Using php, we were able to access the machine's web page by entering its hostname in a web browser and present a custom webpage. We also configured its membership in the alexandra.local domain using realm utility.
* #### <b>How to join Linux machine to a Windows Active Directory Domain </b>
  + <i>Make sure that the Linux machine is in the same time-zone as the AD machine </i>
  + Use the command: `realm join --user=alex.cartwright-adm@alexandra.local alexandra.local` to join the domain
    - `realm join --user=[domain-admin-name]@[domain].local [domain].local
    - This command joins with user [domain user] from [domain].local to [domain].local
  + Use command `realm list` to list the realms/domains it is apart of. It should output the domain you just joined, along with other information, such as its type, realm-name, domain-name, etc.
  + You can now log into web01 machine (or SSH into it) through a domain user
    - `ssh [domain-user]@alexandra.local@web01-alexandra`
* #### <b>Installing Apache, Firewall Configuration</b>
  + Install Apache HTTPD utility/package
    - `yum install httpd`
    - If you need to also install PHP: `yum install php`
  + To add firewall rules to open ports
    - `firewall-cmd --zone=public --add-port=[portnumber]/[tcp] --permanent` ex. 80/tcp = HTTP, 443/tcp = HTTPS...
    - `firewall-cmd --reload`
  + Use the command `firewall-cmd --list-all` to list all active firewall information, including open ports

### DHCP is Down Assignment 
* <i>I accidentally setup web01 already as DHCP, so I'm going to ignore it for now and set up fs01 as DHCP then fix it later.</i>
* Add alex.cartwright-adm (your Domain User) as a Local Admin
  * Open Computer Management for FS01 (All Servers > right-click on FS01)
  * Local Users and Groups > Groups > Administrator > <i>select the Domain User (alex.cartwright-adm)</i>
* Reference: [https://sourcedaddy.com/networking/configuring-dhcp-servers-and-clients.html](https://sourcedaddy.com/networking/configuring-dhcp-servers-and-clients.html)
* Setup the FS01 Server as the DHCP Server
  * On AD02, go to Server Manager > All Servers > Right-click on FS01-ALEXANDRA server > Add Roles and Features
    * Select FS01 server under Server Selection
    * Select DHCP Server under Server Roles
    * Install
    * Complete DHCP Configuration (in Tasks notification)
    * Restart FS01 just in case
* Configure DHCP Server from FS01
  * Authorize the DHCP server
    * Log into FS01 with your Domain Admin (alex.cartwright-adm)
    * Enter DHCP
    * `netsh dhcp add server <server name> <ip address>`
      * `netsh dhcp add server FS01-ALEXANDRA.alexandra.local 10.0.5.8'
      * This command will probably tell you "The specified servers are already present in the directory service." Yay
    * Test out that its all good by typing: `netsh dhcp show server`
      * Output : `Server [fs01-alexandra.alexandra.local] Address [10.0.5.8] Ds location: cn=fs01-alexandra.alexandra.local`
  * Enter this server... `netsh dhcp server 10.0.5.8`
  * Configure the scopes
    * This is where we need to specify the subnet information.... net address, subnet mask, host ranges, DNS, domain
    * Create scope: `netsh dhcp server add scope NETADDR SUBNETMASK "NAME-OF-SCOPE"`
      * `netsh dhcp server add scope 10.0.5.0 255.255.255.0 "fs01-scope"`
    * Add a range to scope: `netsh dhcp server scope 10.0.5.0 add iprange 10.0.5.150 10.0.5.200"
  * Add Default Gateway and DNS 
    * DG: `netsh dhcp server 10.0.5.8 scope 10.0.5.0 set optionvalue 003 IPADDRESS 10.0.5.2` ... [set optionvalue <ROUTER code> IPADDRESS <DEFAULT GATEWAY ADDRESS>
    * DNS: `netsh dhcp server 10.0.5.8 scope 10.0.5.0 set optionvalue 006 IPADDRESS 10.0.5.6` ... [set optionvalue <DNS code> IPADDRESS <DNS ADDRESS>
  * Activate it (just in case): `netsh dhcp server 10.0.5.8 scope 10.0.5.0 set state 1`
* Renew the IP of WKS machine (since it uses DHCP)... `ipconfig /release` and `ipconfig /renew`

## 11/19/2019
### LAB10 - Powershell Scripting Lab
* How to add a single user to an Active Directory
  + <b>Sign in as local administrator on AD02</b>
  + `Import-Module ActiveDirectory`
  + `New-ADUser [username]` ex. `New-ADUser powersherry`
  + `Get-ADUser -Filter * -Properties samAccountName | select samAccountName`
* How to create a new Domain Group
  + `New-ADGroup -Name "DomainGroupName" -groupScope Global`
* How to add that user to Domain Group
  + `Add-ADGroupMember -Identity alexandraDomainGroup -Members powersherry`
* How to enable remote PowerShell Sessions
  + `Enable-PSRemoting`

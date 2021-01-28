# Table of Contents 
 * [Week 1 - Intro, Routing, DMZ](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/_new#week-1---intro-routing-dmz)

_**NEVER be root. Try to be alex@pc-alexandra or other user**_
# Week 1 - Intro, Routing, DMZ
 * We begin to build our Enterprise network with a DMZ. The firewall will act as the bridge between the DMZ and the outside world. The Firewall (FW01) will be connected to the SEC-350 WAN with network address 10.0.17.0/24, along with RW01 to test the firewall and the cyber.local server. Connected to the Firewall will be a LAN with network address 172.16.150.0/24 and the DMZ with network address 172.16.50.0/29, with two systems: WEB01 (web server) and LOG01 (logs). In this module, we will set this up, along with appropriate permissions, forwarding, address translation, and firewall rules through the firewall.
## Lab 1 - Routing and DMZ
### Network Configuration
   + SEC350-01-WAN:
     - rw01 (Network Adapter 1)
     - fw01 (Network Adapter 1)
     - web01 (Network Adapter 1)
   + SEC350-01-DMZ
     - fw01 (Network Adapter 2)
     - log01 (Network Adapter 1)
   + SEC350-01-LAN
     - fw01 (Network Adapter 3 / New Network)
### RW / RoadWarrior 
 * RW is a Linux-based Ubuntu (xubuntu) system that will be used to test firewall in our Enterprise
   + To edit network configurations, go into **Advanced Network Settings** and edit IPv4 Settings to assign manual IP address, netmask, Gateway, and DNS according to table
     + RW01 : `10.0.17.16`
     + Gateway, DNS : `10.0.17.2`
     + Network Mask : `255.255.255.0` (/24)
 * Later in the Lab, we need to reroute traffic from DMZ through the firewall's WAN interface by setting a static route on RW01
   - In the **Advanced Network Settings** for the Wireless connection, enter IPv4 Settings and add a Route with the following properties:
     - Address: 172.16.50.0 (Net Addr of DMZ)
     - Netmask: 255.255.255.248 (Network Mask of DMZ Net Addr)
     - Gateway: 10.0.17.116 (IP of FW01's WAN interface)

 ### FW / VyOS 
 * used for firewalls, similar to Cisco. For now we set it up as a router, but it uses special language for configurations
   + `configure` - used to make configs. Config mode shows as `vyos@fw01-alexandra#`. Normal mode is `vyos@fw01-alexandra:~$`
   + `commit` - used to commit changes to current config session
   + `save` - used to save configs from the commit session
   + `exit` - used to exit from the configure mode, or exit to logon
   + for now, we don't use DHCP on WAN/eth0; running `# show interfaces` will show the network interface configurations; to disable DHCP, run `# delete interfaces ethernet eth0 address dhcp` , `# set interfaces ethernet eth0 address 10.0.17.116/24` , then commit and save; same for DMZ and LAN where appropriate
   + to configure Default Gateway, use `# set protocols static route 0.0.0.0/0 next-hop 10.0.17.2` ... tells it that the next hop to get through the IPv4 static routing is to 10.0.17.2, the IP address of Default Gateway
   + to configure DNS, use `# set system name-server 10.0.17.2`
   + Configure NAT using Firewall Rule 
     - `set nat source rule 10...` -- basis for setting NAT/SNAT routing to translate internal IPs to a single IP address using firewall rule 10
       - `description "NAT FROM DMZ to WAN"` -- sets the description of this rule
       - `outbound-interface eth0` -- sets which interface will be directed to
       - `source address 172.16.50.0/29` -- sets source address
       - `translation address masquerade` -- sets translation type to masquerade
     - commit and save
     + You can now view the firewall rule by issuing `show nat source rule 10`
   + Configure DNS Forwarding
     - `set service dns forwarding listen-address 172.16.50.2` -- listens on DMZ interface
     - `set service dns forwarding allow-from 172.16.50.0/29` -- forwards from the 172.16.50.0/29 network
     - commit and save. These two settings will reroute DNS traffic from 172.16.50.0/29 network through 172.16.50.2 to reroute through the firewall rule 10, towards the WAN and the internet.

### Web01 
 * our web server uses CentOS with Apache to host web services in the DMZ Network
   + create sudo user using `adduser` , `passwd` , and `usermod -aG` to give him a name, password, and add him to `wheel` group (sudo); change hostname using `hostnamectl set-hostname`
   + to edit network configurations, edit `/etc/sysconfig/network-scripts/ifcfg-ens192` file to include IP (`IPADDR`), Netmask (`PREFIX`), Gateway (`GATEWAY`), DNS (`DNS1`), boot protocol to "no" (`BOOTPROTO`) and set Automatically Connect to "yes" (`ONBOOT`) using DG and DNS addr 172.16.50.2; `CONFIG=SETTING` then save file and `systemctl restart network` to restart the network
   + Once NAT and DNS forwarding are setup through the FW on DMZ interface, you can ping by IP or hostname
 * Install, enable, start HTTPD and open ports
   - to open ports 80 and 443 permanently, use the command: `firewall-cmd --zone=public --add-port=[portnumber]/[tcp] --permanent` and reload (`firewall-cmd --reload`)
 * Finally, configure it to forward syslog traffic to the log01 machine
   - after installing rsyslog, create a new config file under /etc/rsyslog.d/sec350.conf with the command `user.notice @172.16.50.5` and restart rsyslog.
     - user = syslog facility
     - notice = syslog priority
     - @ = UDP; _@@=TCP_
     - 172.16.50.5 = address of remote syslog server
   - after this, you can use the `tail -f /var/log/messages` to view logs on log01
   - you can now send syslog message through logger to log01 using a command like `logger -t test HEREISAMESSAGE`

### Log01
 * Will be monitoring traffic through the Web server and DMZ
 * should be configured with a local user, hostname, IP address on DMZ network, DNS, Default Gateway
   + Open ports 514/tcp and 514/udp permanently on the firewall
   + Install syslog (`yum -y install rsyslog`)
     - Modify /etc/rsyslog.conf to allow traffic over ports 514/tcp/udp; uncomment lines 15-16, 19-20 ($ModLoad imtcp/imudp, $InputTCPServerRun 514/$UDPServerRun 514)
     - Restart rsyslog and run `sudo netstat -tupan | grep 514` to make sure it is running. You should see two entries for TCP and two entries for UDP
     - After the forwarding is set up on web01, you can use the `sudo tail -f /var/log/messages` command to view new logs

### Troubleshooting
 * I ran into issues with web01 not working the right way... after setting up NAT to only forward IP without hostname address resolution, I could still ping 8.8.8.8 and google.com. I tried restarting the network, then it gave me an error and I had no IP. I restarted the WEB01, and then I could still ping both addresses. To remedy it, I tried to ping the firewall (172.16.50.2, success) and its hostname (fw01-alexandra, fail), then re-try the pings and the hostname resolution for google did not work.

# Week 2 - Logging
_Coming Soon..._

# Week 3 - Segmentation
_Coming Soon..._

# Week 4 - Network Firewalls
_Coming Soon..._

# Week 5 - Firewall 2 and Proxies
_Coming Soon..._

# Week 6 - Enterprise DNS
_Coming Soon..._

# Week 8 - AppLocker
_Coming Soon..._

# Week 9 - Log Visualization
_Coming Soon..._

# Week 10 - Enterprise PKI
_Coming Soon..._

# Week 11 - VPN
_Coming Soon..._

# Week 12 - Zeek
_Coming Soon..._

# Week 13 - Data Exfiltration
_Coming Soon..._
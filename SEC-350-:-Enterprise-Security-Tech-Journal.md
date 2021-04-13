![My Enterprise](https://lh4.googleusercontent.com/t5kttB1Xp5jw2TNrvXQaVK_nur7RajRefKf0xmybo0pJSnQJdR0h58kbPJf_40Y1oOBxDjWTEElvDQ=w962-h892-rw)

# Table of Contents 
 * [Week 1 - Intro, Routing, DMZ](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/_new#week-1---intro-routing-dmz)
 * [Week 2 - Logging](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/_new#week-2---logging)
 * [Week 3 - Segmentation](https://github.com/alex-cart/Tech-Journal-Home-Page/wiki/_new#week-3---segmentation)

_**NEVER be root. Try to be alex@pc-alexandra or other user**_

# More room on log01
 * Format new drive using fdisk
   + `fdisk /dev/sdb` --> new primary partition, writequit
   + `mkfs.ext4 /dev/sdb1` --> put EXT4 FS on partition
 * Mount it
   + `vim /etc/fstab` and add the line, `/dev/sdb1 <tab> /data <tab> defaults <tab> 0 0` where <tab> means press Tab
   + Create "home" directory to store that data: `mkdir /data` and mount to it `mount -a`
 * Verify
   + `lsblk -f` : see that sdb1 partition has a file system
   + `mount | grep data` : see sdb1's home directory (/data)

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
   + `# set system host-name <hostname>` to set hostname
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
   + For more VYOS commands, reference [here](https://docs.vyos.io/en/equuleus/cli.html)
 * **SUPER IMPORTANT, set the timezone with** `#set system time-zone US/Eastern`

### Web01 
 * our web server uses CentOS with Apache to host web services in the DMZ Network
   + create sudo user using `adduser` , `passwd` , and `usermod -aG [wheel] [uname]` to give him a name, password, and add him to `wheel` group (sudo); change hostname using `hostnamectl set-hostname`
   + to edit network configurations, edit `/etc/sysconfig/network-scripts/ifcfg-ens192` file to include IP (`IPADDR`), Netmask (`PREFIX`), Gateway (`GATEWAY`), DNS (`DNS1`), boot protocol to "none" (or "static"???) (`BOOTPROTO`) and set Automatically Connect to "yes" (`ONBOOT`) using DG and DNS addr 172.16.50.2; `CONFIG=SETTING` format, then save file and `systemctl restart network` to restart the network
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
     - Modify /etc/rsyslog.conf to allow traffic over ports 514/tcp/udp; uncomment lines 15-16, 19-20 ($ModLoad imtcp/imudp, $InputTCPServerRun 514/$UDPServerRun 514) [*this will get re-commented later in order to configure log organization*]
     - Restart rsyslog and run `sudo netstat -tupan | grep 514` to make sure it is running. You should see two entries for TCP and two entries for UDP
     - After the forwarding is set up on web01, you can use the `sudo tail -f /var/log/messages` command to view new logs

### Troubleshooting
 * I ran into issues with web01 not working the right way... after setting up NAT to only forward IP without hostname address resolution, I could still ping 8.8.8.8 and google.com. I tried restarting the network, then it gave me an error and I had no IP. I restarted the WEB01, and then I could still ping both addresses. To remedy it, I tried to ping the firewall (172.16.50.2, success) and its hostname (fw01-alexandra, fail), then re-try the pings and the hostname resolution for google did not work.

# Week 2 - Logging
## Lab 2 - Logging
 * In this lab, we configure Logging protocols across our Enterprise to make log analysis easier through Log01
### Log01
 * You will need to re-comment the lines un-commented in the previous lab; Modify /etc/rsyslog.conf to stop traffic over ports 514/tcp/udp on lines 15-16, 19-20 ($ModLoad imtcp/imudp, $InputTCPServerRun 514/$UDPServerRun 514)
 * Get the config file to dynamically create and name files based upon hostname, date and process name. Input over udp 514 is associated with the RemoteDevice ruleset which in turn uses the dynamic template configuration called “DynFile”. Use `wget -O /etc/rsyslog.d/03-sec350.conf 10.0.17.3/sec350/03-sec350.conf`
   + Make sure Log01 is on the network (systemctl restart network), fw01 is online, and you can ping 10.0.17.3 :^)
   + restart syslog **see Troubleshooting**
 * logs will show up in /var/log/remote-syslog/pc01-alexandra/ directories by date and log type
 * Install Splunk
   + use `wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm` to copy the RPM file, then install it using `rpm -ivh splunk-8.0.5.rpm`. It is okay if it says "cannot create directory"
   + Start Splunk> , `cd /opt/splunk/bin` ; `sudo ./splunk start --accept-license` ; `sudo ./splunk enable boot-start`
     - see **Troubleshooting**
   + Configure firewall ports for Splunk as listed under the Splunk header, then access the web UI from rw01 using the URI, 172.16.50.5:8000


### Web01
 * In order to send authenticated log messages to log01, edit the /etc/rsyslog.d/sec350.conf to include the line, `authpriv.* @172.16.50.5` and restarting rsyslog
 * sent logger log to log01 using the logger command from before to test if it works. It should show up in the target's /var/log/remote-syslog/web01-alexandra directory with an appropriate file for the log

### FW01
 * send authentication messages from fw01 to log01 by issuing `#set system syslog host 172.16.50.5 facility authpriv level info`, then commit, save, restart (log out and log in again)
   + This is not necessary for setup, but you can check if it works to be a good egg
 * enable SSH on WAN interface of fw01; `# set service ssh listen-address 10.0.17.116` ; commit, save

### Splunk
 * To Install Splunk on log01
   + use `wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm` to copy the RPM file, then install it using `rpm -ivh splunk-8.0.5.rpm`. It is okay if it says "cannot create directory"
   + Start Splunk> , `cd /opt/splunk/bin` ; `sudo ./splunk start --accept-license` ; `sudo ./splunk enable boot-start`
     - see **Troubleshooting**
 * Other Commands
   + `sudo ./splunk show web-port` = to see which port should be accessible from web
   + `sudo ./splunk show splunkd-port` = to see which local port runs splunkd
   + You will need to allow it through the firewall with the following ports: 8000 - Splunk Web, 8089 - Splunk Management Port, 8191 - KVStore
     -  use the command: `firewall-cmd --zone=public --add-port=[portnumber]/[tcp] --permanent` for each port and reload (`firewall-cmd --reload`)
 * Access Splunk web UI (172.16.50.5:8000) and log in from rw01
   + Add Data to Splunk: Settings > Data:Data Inputs > Files and Directories > New Local File Directory
   + Select Source: add the path to the directory of remote syslogs (/var/log/remote-syslog)
   + **Input Settings**: Source Type: Select/linux_messages_syslog; Host: Segment in path/Segment number **4**; Index: Create new Index "remote-syslog"
   + Start Searching, or search for `index="remote-syslog"` **IMPORTANT**

### Generate Auth Logs on VyOS and web01
 * After SSH is enabled on FW01, you should SSH from local/remote computer (viewportal) to 192.168.4.31:2222 using standard cyber.local credentials (alexandra.cartwright@cyber.local / cyberlocalpassword); this is the web server/jump box. We will use this to see if we can connect to fw01, then web01 and check the logs. Use PuTTy
   + SSH to the fw01 machine
   + from that session (2), SSH to web01
   + see if you can run logger from web01

### Troubleshooting
 * Early on in the lab, I changed the /etc/rsyslog.conf, copied over the 03-sec350.conf file, and restarted rsyslog on log01 and web01. However, once I did this, logger messages from web01 were not reaching the /var/log/remote-syslog directory.... the ./remote-syslog/ directory didn't even exist! I tried checking over all the config files, restarting rsyslog, using sudo and not using sudo, restarting the machine, everything I could think of.
   + I checked the fw01 rules and it looked normal, I checked pinging from web to log and back, and restarted the networks again if it failed. Then it worked I guess? Make sure web01 has an IP and can ping log01
 * When I try to accept license for splunk, I get the message "warning, cannot create "/opt/splunk/var/log/splunk", "/opt/splunk/var/log/introspection", "/opt/splunk/var/log/watchdog", "/opt/splunk/etc/licenses/download-trial"". I used chmod to change ownership of /opt directory to root:root recursively. Then I also issued the ./splunk commands with sudo

## Homework 4 - New VyOS Admin & Key-Based Authentication
 * Goals: add admin account to VyOS, create Key-Pair on SEC350.cyber.local, Log into new user using RSA key, provide log excerpt in Splunk that shows RSA-based login to fw01

### Troubleshooting
 * The standard commands for VyOS to create users are as follow:
```Java
$ configure
# set system login user USERNAME full-name "NAME NAME"
# set system login user USERNAME authentication plaintext-password PASSWORD
# commit
# save
```


# Week 3 - Segmentation

## Lab 3 - Segmentation
### WKS01
 * wks01 machine will need hostname, IP (172.16.150.50) + DG + DNS, new admin user account

### FW01
 * Create new NAT firewall rule (rule 15) for LAN and forward DNS requests from LAN
```Java
set nat source rule 15 description “NAT FROM LAN to WAN”
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.150.0/24
set nat source rule 15 translation address masquerade
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
```
 * After FW-MGMT, LOG, and WKS are set up, we've gotta add a route to get LAN to communicate to MGMT through the FW.
   + `set protocols static route 172.16.200.0/28 next-hop 172.16.150.3` -- lets incoming traffic that in order to get to 172.16.200.0 MGMT network, they should next go to the LAN 172.16.150.0 network through FW-MGMT's interface on the LAN network
 * Reconfigure logging to new LOG IP
   + `# set system syslog host 172.16.200.10 facility authpriv level info`, then commit, save, restart (log out and log in again)
   + Then also remove the old entry, `# delete system syslog host 172.16.50.5`

### FW-MGMT
 * Configure Firewall Management with host name, IP addresses for LAN and MGMT, and next hop
   + `# set system host-name <hostname>`
   + `# delete interfaces ethernet eth0 address dhcp` , `# set interfaces ethernet eth0 address 172.16.150.3/24` and eth1 for 172.16.200.2/28
   + `# set protocols static route 0.0.0.0/0 next-hop 172.16.150.2`
 * Once LOG is set up to be on MGMT network, create NAT source rules and DNS forwarding for MGMT network and system gateway & name server to 172.16.150.2
   + `# set nat source rule 10` description, outbound-interface eth0, source address 172.16.200.0/28, translation address masquerade
   + `# set service dns forwarding` listen-address 172.16.200.2, allow-from 172.16.200.0/28

### LOG01
 * Let's get this bad boy out of the DMZ and into the MGMT network where it can be safe and protected.
   + Change the Network Adapter on VCenter
   + edit /etc/sysconfig/network-scripts/ifcfg-ens192 with the new IP, `172.16.200.10, Prefix 28`, and DG and DNS `172.16.200.2`
 * If all goes right and you set up the FW-MGMT correctly, you should be able to ping DG and to the internet
   + From Log01 -> Internet, the path is: `Log01 -> MGMT Network -> DG FW-MGMT (eth1) -> LAN (eth0) -> DG FW01 (eth2) -> internet :^)`
 * To re-enable logging on WEB and FW, you will need to set up the authpriv on both. See entries on those headings
   + it won't hurt to restart rsyslog... speaking of troubleshooting

### WEB
 + In order to send authenticated log messages to log01, edit the /etc/rsyslog.d/sec350.conf to include the line, `authpriv.* @172.16.50.5` and restarting rsyslog

### MGMT
 * Another management system... 
   + put it on the MGMT network
   + change the hostname, create new Admin user account (with -adm) in name
   + Give it IP (172.16.200.11/29) and DG + DNS (172.16.200.2)
   + test ping, nslookup, curl

# Week 4 - Network Firewalls

## Lab 04 - Network Firewall
Make sure
 - rw01 can ping web01, rw01 can browse to web01
 - web01 can ping wks01 (you will likely need to create a windows firewall rule to allow in ICMP)
 - web01 can ping log01
 - log01 can ping wks01 and web01

### FW01
 * Create firewall zones
   + `set zone-policy zone WAN interface eth0`
   + `set zone-policy zone DMZ interface eth1`
   + `set zone-policy zone LAN interface eth2`
   + After this, traffic will stop.
 * Set up firewall rules to **drop** traffic between WAN and DMZ (bidirectional) and enable logging. MAKE SURE that you spell *everything* correctly! Especially "DMZ"!!!
   + `set firewall name WAN-to-DMZ default-action drop`
   + `set firewall name WAN-to-DMZ enable-default-log`
   + `set firewall name DMZ-to-WAN default-action-drop`
   + `set firewall name DMZ-to-WAN enable-default-log` (commit + save)
   + `set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ` (**Don't forget this**)
   + `set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN` (**Also don't forget this**)
 * Enable/accept traffic from WAN to DMZ
   + `set firewall name WAN-to-DMZ rule 10 action accept`
   + `set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3`
   + `set firewall name WAN-to-DMZ rule 10 destination port 80`
   + `set firewall name WAN-to-DMZ rule 10 protocol tcp`
   + `set firewall name WAN-to-DMZ rule 10 description "Allow WAN access to web01 HTTP"`
   + now allow communication back...
     - `set firewall name DMZ-to-WAN rule 1 action accept`
     - `set firewall name DMZ-to-WAN rule 1 state established enable`
 * Do the same step as above for DMZ-to-LAN and LAN-to-DMZ, except the Enable commands will be:
   + `set firewall name DMZ-to-LAN rule 10 action accept`
   + `set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10`
   + `set firewall name DMZ-to-LAN rule 10 destination port 514`
   + `set firewall name DMZ-to-LAN rule 10 protocol udp`
   + No bidirectional needed from LAN-to-DMZ to require additional rules, since communication uses UDP... *but*
 * Create firewall rule on LAN-to-DMZ to allow 80/TCP for web01 and create firewall for DMZ-to-LAN for the reply
   + `set firewall name LAN-to-DMZ rule 10`... action accept, destination address 172.16.50.3, destination port 80, protocol tcp, description "...", commit;save, [make sure that DMZ-to-LAN has rule 1 action accept, state established enable, commit;save]
 * Allow LAN-to-WAN, WAN-to-LAN as well. See below

### FW-MGMT
 * Create LAN and MGMT zones
   + LAN-to-MGMT
      - Allows 514/udp from LAN to log01
      - Allow ICMP to log01 from LAN (rule 20), using protocol icmp
      - Allow established connection traffic back through firewall
   + MGMT-to-LAN
      - Allow MGMT to initiate connection to anywhere (LAN)
   + Don't forget to set zone-policies to each interface, then map the zone-policies to the firewall after creating the correct firewall


```Java
FW01 Firewall Rules
name DMZ-to-LAN {
   default-action drop
   enable-default-log
   rule 1 {
      action accept
      state {
         established enable
      }
   }
   rule 10 {
      action accept
      destination {
         address 172.16.200.10
         port 514
      }
      protocol udp
}
name DMZ-to-WAN {
   default-action drop
   enable-default-log
   rule 1 {
      action accept
      state {
         established enable
      }
   }
}
name LAN-to-DMZ {
   default-action drop
   enable-default-log
   rule 10 {
      action accept
      description "Allow LAN to web01 HTTP"
      destination {
         address 172.16.50.3
         port 80
      }
      protocol tcp
   }
}
name WAN-to-DMZ {
   default-action drop
   enable-default-log
   rule 10 {
      action accept
      description "Allow WAN to web01 HTTP"
      destination {
         address 172.16.50.3
         port 80
      }
      protocol tcp
   }
}
name LAN-to-WAN {
   default-action drop
   enable-default-log
   rule 1 {
      action accept
      }
   }
}
name WAN-to-LAN {
   default-action drop
   enable-default-log
   rule 1 {
      action accept
      state {
         established enable
      }
   }
}
```

```Java
FW-MGMT Firewall Rules
name LAN-to-MGMT {
   default-action drop
   enable-default-log
   rule 1 {
      action accept
      state {
         established enable
      }
   }
   rule 10 {
      action accept
      destination {
         address 172.16.200.10
         port 514
      }
      protocol udp
   }
   rule 20 {
      action accept
      destination {
         address 172.16.200.10
      }
      protocol icmp
}

name MGMT-to-LAN {
   default-action drop
   enable-default-log
   rule 1 {
      action accept
      }
   }
}

```

### Troubleshooting
 * No spelling mistakes!
 * Please make sure that if you attempt to ping, you are not connected through SSH.
 * Make sure all firewall commands are execute in order, commit, and saved
 * If some connection isnt working, don't forget to set the zone policies with the firewalls... i.e.
   + `set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ`
   + `set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN` 

## Homework 7 - Tunneling and Port Forwarding
 * Set up port forwarding on FW01 to forward to WEB01. Port forwarding allows you to forward traffic to a destination of your choice from an alternate source.
### FW01
 * Create NAT destination rule on FW01
   + `# set nat destination rule 10...`
     - `... description "Port Forwarding HTTP from WAN to Web01`
     - `... destination port 80`
     - `... inbound-interface eth0`
     - `... protocol tcp`
     - `... translation address 172.16.50.3`
   + This will allow you to browse to the FW's WAN address and access the web01 machine's

### Other
 * To allow Chrome on host machine to connect to web01...
   + Open Internet Settings/Properties/Options > Connections > LAN settings > Proxy Server / Advanced > SOCKS: localhost:8080


### Field Extracting
 * On Splunk, go to 172.16.200.10:8000/en-US/app/search/field_extractor
 * select `sourcetype` : `linux_messages_syslog`, and find an entry that you want to filter, Next
 * Use Regex expressions
 * Highlight a field you want to parse on, give it a name, Add Extraction
   + At this point, make sure you see at least one other direction/firewall
 * Finish. Generate some new logs if you want ;)
 * new search, index="remote-syslog" process=kernel, and select "firewall_name" on the left pane, select Top Values
 * To compound multiple values (i.e. through proxy, sort by Source IP):
   + Extracted Field: (source IP)
   + Required: (squid-1)



# Week 5 - Firewall 2 and Proxies

## Lab 5 - Firewalls 2 and Web Proxies
 * Set up proxy to improve firewall functionality and efficiency
 * IMPORTANT: I don't know why this wasn't done already, but on FW-MGMT, make sure you have the following:
```Java
show LAN-to-MGMT
rule 15 {
   action accept
   destination {
      address 172.16.200.10
      port 8000 }
   protocol tcp
}
```

### FW01
 * Create syslog entry config to deny traffic user kern facility at debug level, and send logs to Log01
   + `set system syslog host 172.16.200.10 facility kern level debug`
 ```Java
# show system syslog host 172.16.200.10
show system syslog host 172.16.200.10
>> facility authpriv {
>>   level info }
>> facility kern {
>>   level debug }
```
 * Create temporary firewall rule to allow web connection from Proxy from DMZ-to-WAN
   + `action accept`, `destination port 80`, `protocol tcp`, `source address 172.16.50.4`
   + Also allow WAN-to-DMZ back (action accept, destination address 172.16.50.4, protocol tcp, source port 80, state established enable)
   + Go to Proxy, install squid, and do the squid configs
 * Create LAN-to-DMZ rule to allow connection to squid's port (3128/tcp)
   + `action accept`, `destination port 3128`, `destination address 172.16.50.4`, `protocol tcp`
 * Allow proxy to access WAN using tcp from any port
   + `delete firewall name DMZ-to-WAN rule 20 destination` and any source port from WAN-to-DMZ

**ONCE** the Proxy is set up and you can browse from WKS to the internet through the proxy...
 * Create new firewall rule for LAN-to-WAN to only allow established connections, and allow UDP/123 out to WAN
   + `set firewall name LAN-to-WAN rule 5 protocol udp` ; `destination port 123`
   + Delete "allow all" rule 1: `delete firewall name LAN-to-WAN rule 1`

### WEB01
 * Allow Web01 to connect out to WAN 123/udp to update its network time
```Java
show DMZ-to-WAN rule 10 {
   action accept 
   destination {
      port 123
   }
   protocol udp
}
show WAN-to-DMZ rule 15 {
   action accept
   description "Allow reply for system time"
   destination {
      address 172.16.50.3 
   }
   state {
      established enable
   }
}
```
**ONCE** proxy is up and firewall removes default connection LAN-to-WAN, 
 * Configure yum to use proxy for HTTP connections
   + vim /etc/yum.conf and add line at the top: `proxy=http://172.16.50.4:3128`
 * Reroute all the yum mirrors from /etc/yum.repos.d/CentOS-Base.repo
   + from that file, comment lines: 15, 23, 31, 39 (anything that says mirrorlist)
   + from that file, uncomment lines: 16, 24, 32, 40 (anything that says baseurl)
 * Test?
   + `yum clean all` ; `yum search wireshark`

### Proxy01
 * Create sudo user
 * Give him IP address 172.16.50.4/29 on DMZ with 172.16.50.2 Gateway/DNS; give him hostname
 * Send its syslog to log01
   + vim /etc/rsyslog.d/sec350.conf
   + `user.notice @172.16.200.10`
   + `authpriv.* @172.16.200.10` 
 * its not working. **MAKE SURE YOU CONFIGURE VCENTER CORRECTLY TO BE ON DMZ NETWORK!!!**
 * Temporarily connect to the internet with a rule 20
   + `action accept`, `destination port 80`, `protocol tcp`, `source address 172.16.50.4`
   + sudo yum install squid, proxy software
   + disable PermitRootLogin (no) from /etc/ssh/sshd_config
 * Configure Squid
   + make backup of /etc/squid/squid.conf (squid.conf.bak). Edit squid.conf to look like:
```Python
access_log syslog:local7.info
# Replace the beginning 13 lines of the file with the following: 
#<SEC350 ACL
acl dmz src 172.16.50.0/29
acl lan src 172.16.150.0/24
acl centos dstdomain .centos.org
acl uvm dstdomain .uvm.edu
#SEC350 ACL>

acl SSL_ports port 443  #SAME AS BEFORE
acl Safe_ports port 80  #SAME AS BEFORE
# Keep lines 14-38 

# Replace lines 52-53 (http_access allow localnet & ..localhost) with the following: 
#<SEC350 RULES
http_access deny uvm
http_access allow lan
http_access allow dmz centos
#SEC350 RULES>

http_access deny_all  #SAME AS BEFORE
http_port 3128        #SAME AS BEFORE

# Remove coredump_dir...
```
 * Squid Configs above...
   + Defined
     + A copy of the Squid access log will be written to syslog as local7.info
     + ACL for the dmz source addresses
     + ACL for the lan source addresses
     + ACL that shows the base domain for centos updates
     + ACL that defines the domain for our neighbor, UVM
     + Rule that first denies all traffic to UVM
     + Rule that allows the LAN to use http
     + Rule that allows the DMZ to only have http access to centos.org
   + Enable and Start squid
 * Enable Logging
   + in /etc/rsyslog.d/sec350.conf, make sure you have the lines:
     - `user.notice @172.16.200.10` </br> `authpriv.* @172.16.200.10` </br> `local7.info @172.16.200.10`
   + restart rsyslog
 * Open firewall to Squid service (optional port 3128/tcp ?)
   + `firewall-cmd --add-service=squid --zone=public --permanent`


### WKS01
 * After the Proxy server is up and set up to send logs to log01, configure wks01 to use Web Proxy in DMZ. On Chrome LAN settings, configure proxy settings. (Windows Search Internet Options/Properties > Connections > LAN Settings > *check* Use a proxy server > Advanced > Socks: **172.16.50.4 : 3128**) **NOTE: IP ADDR and PORT are subject to change?**

### LOG01
**ONCE** proxy is up and firewall removes default connection LAN-to-WAN, 
 * Configure yum to use proxy for HTTP connections
   + vim /etc/yum.conf and add line at the top: `proxy=http://172.16.50.4:3128`
 * Reroute all the yum mirrors from /etc/yum.repos.d/CentOS-Base.repo
   + from that file, comment lines: 15, 23, 31, 39 (anything that says mirrorlist)
   + from that file, uncomment lines: 16, 24, 32, 40 (anything that says baseurl)
 * Test?
   + `yum clean all` ; `yum search wireshark`


## Homework 8 - Windows Logging

### LOG01
 * Open port 514/tcp for listening to Windows Logs
   + `firewall-cmd --add-port=514/tcp --zone=public --permanent`

### Splunk
 * Settings > Data Inputs > TCP > New Local TCP:
   + port 514
   + Source Type : Structured > _json
   + Create New Index > Index Name: windows-json

### MGMT01
 * Configure it on the Proxy from Chrome settings (see above)
   + `Manual proxy setup`: Address (172.16.50.4:3128), Use proxy server except for addresses: 172.16.200.10; and Don't use the proxy server for local addresses
 * Download nxlog-ce from 10.0.17.3
 * Go to http://10.0.17.3/sec350 and install nxlog-ce-2.10.2150.msi
   + edit C:\Program Files (x86)\nxlog\conf\nxlog.conf, with the file from 10.017.3/sec350/nxlog.conf
```
...
</Extension>
#Sec350
<Extension _json>
  Module   xm_json
</Extension>
<Input in>
  Module   im_msvistalog
  Query <QueryList>\
        <Query ID="0">\
        <Select Path="Security">*</Select>\
        </Query>\
        </QueryList>
  Exec to_json();
</Input>
<Output out>
  Module    om_tcp
  Host      172.16.200.10
  Port      514
</Output>
<Route 1>
  Path
```
 * Start nxlog from Services

# Week 8 - Log Visualization
_Coming Soon..._
## Lab 6 - Log Visualizations

## SRV01
 * Open splunk on srv01
 * Clean up Splunk Index
   - Splunk Settings > Indexes
   - **FROM SYSLOG01, restart rsyslog**
   - Create new remote-syslog index (and eventually windows-json again)
 * Create datagen
   - SSH using Putty from SRV>Web01 using fake user and pass (5 times)
   - SSH using Putty from SRV>web01 using real user and fake pass
   - SSH using Putty from SRV>Web01 using real creds

# Splunk
 * Create new event type
   + use `index="remote-syslog" process=kernel -default-D`. Save > Event Type (give it name `vyos-drops`, color, priority 5)
 * Create new Field Extraction to segregate zones (left panel, Extract New Fields)
   + select some log
   + use Regex
   + highlight a portion you want to extract (ex. `DMZ-to-LAN`) and give it a name (ex. `firewall_name`)
 * Create visualization
   + press "Visualization" on the top panel
   + Pivot - All fields
   + Split rows -- host, firewall_name (field extraction)
   + Split columns -- DPT port
   + Save as > Dashboard Panel, name it (ex. `SEC350 SOC`)
     + Name the Dashboard, name the Panel (ex. `FW drops by Host and Firewall by DPT`)
   + Save Model Title same as the event type, (ex. `vyos-drop`)
 * Set dashboard to home as default
   + View the dashboard, press the "..." icon, select Set as Home Dashboard

## FW-MGMT
 * set hostname, set networking, create user
## MGMT
 * set hostname, networking

# Week 6 - Enterprise DNS
## Lab 7 - Enterprise DNS Lab

### MGMT01
 * Add DNS role to mgmt01
   + On Server Manager Dashboard, click "Add Roles and Features"
     - on "Select Installation Type" select "Role-based or feature-based installation" 
     - on "Select Destination Server" select "Select a server from the server pool"
     - on "Select Server Role" select "DNS Server"
     - "Add Features"
   
 * Configure sec350.local Forward Zones
   + On the SM Dashboard, go to Tools > DNS for DNS Manager to configure the domain and hosts
   + Right-click the "MGMT-ALEX" DNS server and select "Configure a DNS Server"
     - Create a forward lookup zone
     - Primary Server Location > "This server maintains the zone"
     - Zone Name: "sec250.local"; zone file select "Create new file with this name: sec250.local.dns' "
     - Do not allow dynamic updates
     - Yes, it should forward queries to DNS server with the following IP address:
       + 172.16.150.2 (IP of fw01/edge01 LAN)
   + Add new hosts to the zone
     - Click on sec350.local in the Forward Lookup Zone, right-click, and select "New Host (A or AAAA)", then add values for:
       + mgmt01-alexandra : 172.16.200.11
       + syslog01-alexandra : 172.16.200.10
       + btv01-alexandra : 172.16.150.50
       + edge01-alexandra : 172.16.150.2
       + srv01-alexandra : 172.16.150.5
       + fw-mgmt01-alexandra : 172.16.150.3
       + web01-alexandra : 172.16.50.5
 * Configure reverse zones
   + Select the Reverse Lookup Zone tab in DNS Manager
     - Select Primary Zone
     - Use IPv4 Reverse Lookup Zone configuration
     - on "Reverse Lookup Zone Name", configure it for the MGMT network (`Network ID: 172.16.200.`)
   + Add PTR pointers in the Reverse Lookup Zone
     - Open the Reverse Zone, right click, New Pointer PTR
     - Create entry for MGMT01 by entering Host IP: 11 (host addr), Hostname (FQDN of MGMT): mgmt01-alexandra.sec350.local 
     - Do the same for syslog and fw-mgmt
   + Create Reverse Zone for LAN and DMZ as well, and their hosts
 * Configure hosts to use local DNS Server (MGMT)
   + change configuration of mgmt01-alexandra to have DNS point to mgmt01

### EDGE01
 * Configure firewalls to forward DNS traffic to DNS server
   - `# set service dns forwarding domain sec350.local server 172.16.200.11`
   - create firewall DMZ-to-LAN rule 15 action accept, destination address 172.16.200.11, dest port 53, protocol udp
 * add the name server, `set system name-server 172.16.200.11`

### FW-MGMT
 * Configure firewalls to forward DNS traffic to DNS server
   - `# set service dns forwarding domain sec350.local server 172.16.200.11`
   - [**NOT NEEDED**] create firewall MGMT-to-LAN rule 10 action accept, protocol udp, source address 172.16.200.11, source port 53, state established enable
   - create firewall LAN-to-MGMT rule 15 action accept, destination address 172.16.200.11, dest port 53, protocol udp
 * add the name server, `set system name-server 172.16.200.11`

### BTV, Syslog, SRV, WEB
 * Change DNS to 172.16.200.11
   + Linux: edit `/etc/sysconfig/network-scripts/ifcfg-ens192`
   + Windows: edit network adapter configuration properties

### Troubleshooting
 * If reverse lookup (IP to hostname) isnt working, try deleting and re-creating PTR record, and restarting the network on the machine

# Week 10 - Enterprise PKI
## Lab 10 - Enterprise PKI Lab

### SETUP
 * Move SRV to the MGMT with IP address 172.16.200.5
 * MGMT
   * Update the forward and reverse pointers for SRV to be on MGMT network
   * Create forward and reverse pointers for CA01
 * Edge: update any rules that connect to SRV to the new address

### CA
 * Open up CA and put it on the MGMT network with IP 172.16.200.12/28 and other networking
 * Give it a hostname, sudo user, disable root remote login
 * After SRV, MGMT, EDGE, FW-MGMT are set up for CA and SRV, create certificate authority
   + go do `[root ~]# cd /etc/pki/tls/misc`
     - this directory should have CA, c_hash, c_info, c_issuer, and c_name
   + issue `./CA -newca`, then Enter for create new
     - `PEM pass phrase: ` = enter CA private key
     - `Country Name: ` = US
     - `State Name: ` = Vermont
     - `Locality Name: ` = Burlington
     - `Org Name: ` = Champlain College
     - `Org Unit Name: ` = SEC350
     - `Common Name: ` = ca01-alexandra
     - Email & Challenge Password don't put anything (enter)
     - Pass phrase for cakey.pem? **SAME AS CA PRIVATE KEY**
 * If you mess something up, use these commands:
   - `# cd /etc/pki/CA ; rm -rf * ; mkdir certs crl newcerts private`

### WEB
 * Create a private key
   + SSH from SRV to alex
   + Generate the key
     - `openssl genrsa -aes256 -out web01.secure.key` and give it a pass phrase
     - remove the pass phrase; `openssl rsa -in web01.secure.key -out web01.key`
   + Create Certificate Signing Request (CSR) to send to CA
     - `openssl req -new -key web01.key -out web01.csr`
     - `PEM pass phrase: ` = enter CA private key
     - `Country Name: ` = US
     - `State Name: ` = Vermont
     - `Locality Name: ` = Burlington
     - `Org Name: ` = Champlain College
     - `Org Unit Name: ` = SEC350
     - `Common Name: ` = web01-alexandra
   + Decode the CSR file
     - `openssl req -in web01.csr -noout -text`
 * Sign the CSR to CA
   + Install pscp (SCP for Windows) on [SRV](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) and copy the CSR file to SRV
     - `scp web01.csr alex@web01-alexandra.sec350.local/home/alex/web01.csr [TARGET_LOCATION]`
   + Copy the CSR file from SRV to CA
     - `scp web01.csr alex@ca01-alexandra.sec350.local:`

### CA (Part 2)
 * move web01.csr to /etc/pki/CA/newcerts, `mv /home/uname/web01.csr /etc/pki/CA/newcerts`
 * Sign the CSR certificate
   + `openssl ca -in web01.csr -out web01.cert`. It worked if you see "Signature OK"
   + type "y" to sign the certificate; then commit (y)
 * Copy the signed cert to Web01
   + Make a copy of the web01.cert to the user home directory, then remove everything before "BEGIN CERTIFICATE" to leave everything between "BEGIN.." and "END.."
 * do the same for the CA's public key
   + copy /etc/pki/CA/cacert.pem to CA/home/alex, remove all the lines before "BEGIN CERTIFICATE", and do the SRV steps below to copy it to SRV, then copy it to WEB
 
### SRV
 * Send the cert file to web01
   + Use pscp again to get the cert file on SRV
     - `scp alex@ca01-alexandra.sec350.local:/home/alex/web01.cert .`
   + Move cert from SRV to WEB using pscp
     - `scp web01.cert alex@web01-alexandra.sec350.local:`
 * Repeat these steps for the cacert.pem file, as mentioned above
 * For later, send the cert to mgmt:
   + `scp cacert.pem alex-adm@mgmt01-alexandra.sec350.local` and it will show up in C:\Users\alex-amd

### WEB
 * You can inspect the file that just got moved using
   + `openssl x509 -in cacert.pem -noout -text`
 * Install SSL (can be done from SSH on SRV)
   + `sudo yum install -y mod_ssl`
 * Configure WEB to use the signed cert
   + Create directory to store private key and public cert for CA and web server
     - `sudo mkdir /etc/httpd/ssl`
     - `sudo cp cacert.pem web01.cert web01.key /etc/httpd/ssl` - move the important files
     - `sudo chown -R root:apache /etc/httpd/ssl` - give ownership to root and apache group
     - `sudo chmod 640 /etc/httpd/ssl/*` - change permissions of the file
     - `sudo ls -l /etc/httpd/ssl/` - make sure it worked
   + Modify SSL config file to reference these certs and keys
     - `sudo vim /etc/httpd/conf.d/ssl.conf` 
       * Under Server Certificate (line ~100), comment `SSLCertificateFile .../localhost.crt` and add `SSLCertificateFile /etc/httpd/ssl/web01.cert`
       * Under Server Private Key (line ~103), comment the `SSLCertificateKeyFile .../localhost.key` file and add `SSLCertificateKeyFile /etc/httpd/ssl/web01.key`
       * Under Server Certificate Chain, add `SSLCertificateChainFile /etc/httpd/ssl/cacert.pem` and uncomment the other ChainFile line if applicable
     - Tell apache to read the new ssl folder we made
       * `sudo restorecon -R /etc/httpd`
     - restart httpd
 * Adjust web01's firewall to allow HTTPS through
   + check that 443/tcp is open on WEB
   + `sudo firewall-cmd --zone=public --add-service=http --permanent`
   + `sudo firewall-cmd --zone=public --add-service=https --permanent`
   + `sudo firewall-cmd --reload`
   + Adjust EDGE ??
     - Now when you browse to HTTPS version of the site, it will say its untrusted because its self-signed

### MGMT01
 * Trust the CA 
   + "Manage Computer Certificates" on Control Panel, click on Trusted Root Certification Authority > Certificates
   + Right-click, All Tasks > Import :  import cacert.pem from C:\Users\alex-adm into Trusted Root Certification Authorities Certificate Store. Verify results
     - Trusted Root Certification Authority/Certificates - `Issued to: ca01-alexandra, Issued By: ca01-alexandra, Expiration Date: 03/31/2024 (may change), Intended Purposes: <All>, Friendly Name: None`
   + Help match the IP to the hostname
     - Use Admin privs to edit C:\Windows\System32\drivers\etc\hosts to add the line
       * `172.16.50.5    web01-alexandra`   

### CA
 * Change SSH Server port on CA to 2022 to only allow SRV to SSH into non-root user
   + Disable SSH root login
     - `sudo vim /etc/ssh/sshd_config` - go to line 38 and uncomment `PermitRootLogin yes` and change it to `no`
   + Allow only SSH login to alex
     - still in sshd_config, add the line, `AllowUsers alex`
   + Change port to 2022
     - still in sshd_config, uncomment line 17 `Port 22` and change 22 to 2022 (or add a new line)
     - exit sshd, open firewall `sudo firewall-cmd --add-port=2022/tcp --permanent` and `sudo firewall-cmd --reload`
     - restart ssh , `sudo systemctl restart sshd`
     - See Troubleshooting
   + Only SRV should be able to SSH into it
     - `sudo vim /etc/hosts.allow` and add `sshd:  172.16.200.5, LOCAL`, to allow SRV
     - `sudo vim /etc/hosts.deny` and add `sshd: ALL` to deny all others

### Troubleshooting
 * If logs arent coming in from FW-MGMT on splunk but they are on syslog, then try changing/refreshing the time frame on Splunk
 * If you can't restart sshd on CA because sshd.service failed, tell SELinux to update
   - Install semanage : `sudo yum install -y policycoreutils-python`
   - `semanage port -a -t ssh_port_t -p tcp 2022` to add the new port
   - restart sshd

# Week 11 - VPN

### MGMT
 * Install Active Directory Users and Computers
   + Manage > New Roles and Features > Add Active Directory Domain Services
 * Promote it to DC
   + Create new Forest, alex.local
 * Open Tools > AD Users and Computers
   + Create an "alex" OU and add two users in it -- one should be a Domain admin

### CA
 * In root, create and sign a "Certificate Revocation List"
   + `[root] cd /etc/pki`
   + `echo 1000 > CA/crlnumber`
   + `openssl ca -gencrl` and enter the PEM passwd
 * Allow SSH from EDGE
   + `sudo vim /etc/hosts.allow` and add `sshd: 172.16.150.2, LOCAL`

### FW-MGMT
 * Add new firewall rule LAN-to-MGMT
   + action accept, destination address 172.16.200.12, destination port 2022, protocol tcp_udp
 * Add new firewall rule MGMT-to-LAN
   + status established enable

### EDGE
 * Enable SSH from LAN
   + `# set service ssh listen-address 172.16.150.2`
 * SSH into EDGE from MGMT. Create a CSR and private key
   + Enter sudo mode: `sudo -i`
   + Make cert directory `mkdir cert; cd cert`
   + `openssl req -new -newkey rsa:2048 -nodes -keyout edge01-alexandra.key -out edge01-alexandra.csr`
     - Enter `US; Vermont; Burlington; Champlain College; SEC350; edge01-alexandra; alex.cart@alex.local`
   + Copy this file from edge01 to ca01
     - `scp -P 2022 edge01-alexandra.csr alex@ca01-alexandra.sec350.local:`
     - **WITHIN CA**, move CSR to /etc/pki/CA/newcerts
       + `openssl ca -in edge01-alexandra.csr -out edge01-alexandra.cert`
   + Copy the PEM file and the cert back to EDGE
     - `scp -P2022 alex@172.16.200.12:/etc/pki/CA/newcerts/edge01-alexandra.cert .`
     - `scp -P2022 alex@172.16.200.12:/etc/pki/CA/cacert.pem .`
     - `mv edge01-alexandra.cert cacert.pem /root/cert`
 * Enable Crypto for OpenVPN
   + from edge, in /root/cert/ `openssl dhparam -out dh2048.pem 2048`
   + copy them to auth `cp cacert.pem dh2048.pem edge01-alexandra.cert edge01-alexandra.key /config/auth`
 * Create a interface for openvpn
   + `set interfaces openvpn vtun0`
   + `set interfaces openvpn vtun0 persistent-tunnel`
   + `set interfaces openvpn vtun0 protocol udp`
   + `set interfaces openvpn vtun0 server`
   + `set interfaces openvpn vtun0 server push-route 172.16.150.0/24`
   + `set interfaces openvpn vtun0 server subnet 172.16.99.0/24`
   + `set interfaces openvpn vtun0 tls`
   + `set interfaces openvpn vtun0 tls ca-cert-file /config/auth/cacert.pem
 * Create Zone and Firewall for interface
   + `set zone-policy zone VPN interface vtun0`
   + `set firewall name DMZ-to-VPN` , `set firewall name LAN-to-VPN` , `set firewall name VPN-to-DMZ` , `set firewall name VPN-to-LAN` 
 * Sign the CSR
   + `openssl ca -in rw01.csr -out rw01.cert`
   + Transfer it
     - `cd /etc/pki/CA/vpn/rw01` then `cp /etc/pki/CA/cacert.pem .`
     - go to the above directory, `cd ..` and `zip -er client_key.zip rw01` 
     - `scp client_keys.zip alexandra.cartwrigh@cyber@10.0.17.3:`
### CA
 * provisioning VPN clients
   + go to /etc/pki/CA, make a directory `mkdir -p vpn/rw01`, then cd into it
   + `openssl req -new -nodes -keyout re01.pem -out rw01.csr`
    
# Week 12 - Zeek
_Coming Soon..._

# Week 13 - Data Exfiltration
_Coming Soon..._
## Class Activity 1 - Simple Web Server
### 1/21/2019
* [Install CentOS WS](http://cyber-web/F19/Class%20ISOS/SEC-260/)
  + Disk Size: 10G, single file
  + Set Network Adapter to Bridged
  + Set Password
* Get and check IP address **May need to do this after each restart**
  + Run `dhclient` , then `ip addr` ; take note of the IP
* Install HTTPD
  + `yum -y install httpd`
* Allow HTTPD through firewall
  + `firewall-cmd --permanent --add-port=80/tcp`
  + `firewall-cmd --reload`
  + `firewall-cmd --query-port=80/tcp` ... should report "yes"
* Install VIM `sudo yum -y install vim`
* Start HTTPD service: **May need to do this after each restart**
  + `systemctl start httpd`
* You should be able to access the Apache Server from your host computer
  + You can change the splash page: `vim /var/www/html/index.html`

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

## HTTPD Change Port
### 1/28/2019
* Change the listening port on Apache server to 8008
  + Enter the config file: `vim /etc/httpd/conf/httpd.conf`
  + Find "Listen 80", and enter the line below: **Listen 8008**
* Restart httpd service : `systemctl restart httpd`
* Update firewall to accept port 8008: `sudo firewall-cmd --zone=public --permanent --add-port=8008/tcp `
  + Restart firewall: `systemctl restart firewalld`
* Update SELinux Policy to allow more ports
  +  Install "semanage" with: `yum -y install policycoreutils-python`
  + Typing the following will show you the default ports used for HTTP: `semanage port -l | grep http`
  + To add 8090 (non-default), use the following command: `semanage port -a -t http_port_t -p tcp 8090`
  + Restart firewall (`systemctl restart firewalld`)
* Re-edit the /etc/httpd/conf/httpd.conf file to add 8090
  + Restart HTTPD (`systemctl restart httpd`)


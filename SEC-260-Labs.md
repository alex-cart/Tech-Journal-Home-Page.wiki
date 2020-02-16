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

## How to install NMAP, netcat, Telnet, and PHP(7.1?)
### NMAP and netcat
* `sudo yum -y install nmap`
#### Sample Usage
* `nmap 192.168.7.0/24 -p80`
  + scans the 192.168.7.0/24 network for HTTP servers using port 80
* `nc -l -p 8080`
  + opens server/listener on port 8080
* `nc 192.168.7.104 8080`
  + opens a client connecting to server 192.16.87.104 over port 8080
### Telnet
* `sudo yum -y install telnet`
#### Sample Usage
* `telnet 192.168.7.80 80`
  + `GET / HTTP/1.1`
  + `Host: 192.168.7.80`
  + opens telnet connection to 192.168.7.80 over port 80 (HTTP) to find HTTP page info
  + gets the / directory file HTTP/1.1 web page data (can be replaced with `/index.html`, `/about/about.html`, etc)
  + specifies the host it is connecting to. One IP may have multiple hosts on it, so specify if needed
### PHP
* `sudo yum install yum-utils –y`
* `sudo yum install epel-release –y`
* `sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm`
* `sudo yum-config-manager ––enable remi–php72`
* `sudo yum install php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysql –y`

## PHP not working with GET/POST? Try some of these:
* `sudo yum install yum-utils -y`
* `sudo yum install epel-release -y`
* `sudo yum install htpp://rpms.remirepo.net/enterprise/remi-release-7.rpm`
* `sudo yum-config-manager --enable remi-php73`
* `sudo yum install mariadb-server mariadb`
* `sudo systemctl start mariadb`
* `sudo mysql_secure_installation`
* `sudo systemctl enable mariadb.service`
* `sudo yum install php php-mysql`
* `sudo systemctl restart httpd.service`
* `sudo direwall-cmd --permanent --zone=public --add-service=http`
* `sudo direwall-cmd --permanent --zone=public --add-service=https`
* `sudo firewall-cmd --reload`
* `sudo chmod -R 755 /var/www`
* `sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`
* `sudo yum install sssd-common-1.16.2-13.el7_6.8.x86_64`
* `sudo rpm -e --justdb sssd-client-1.16.2-13.el7_6.8.x86_64`
* `sudo rpm -e --justdb sssd-client-1.16.4-21.el7_7.1.x86_64`
* `yum install curl`
* `yum install php-curl`
* `vim /etc/yum.repos.d/city-fan.repo`
  + `[CityFan]`
  + `name=City Fan Repo`
  + `baseurl=http://www.city-fan.org/ftp/contrib/yum-repo/rhel$releasever/$basearch/`
  + `enabled=1`
  + `gpgcheck=0`
* `yum clean all`
* `yum install curl`
* `sudo yum install php-curl`
* `systemctl restart httpd`

### Start MariaDB for database
* `mysql -u root -p`, then enter your MariaDB pass (root/d**4*****@)
* `CREATE DATABASE specialsDB;` creates new database for specials page information
* `USE specialsDB;` tell SQL to use specialsDB
* `CREATE TABLE specials_input (
  + `id MEDIUMINT NOT NULL AUTO_INCREMENT PRIMARY KEY,`
  + `user_name CHAR(100),`
  + `ccnumber BIGINT,`
  + `secnum SMALLINT,`
  + `expdate CHAR(12)`
  + `);`
  + Creates a table to store data
* `GRANT ALL ON specialsDB.* to hacker@localhost IDENTIFIED BY 'hacker@ss';` give root privileges.
* `exit` the mySQL MariaDB
* Follow [this](https://www.ionos.com/community/hosting/php/use-php-to-insert-information-into-a-mysqlmariadb-database-from-an-html-form/) link to get the PHP script you've gotta use

## Certificate Authority
## 2/5/2020
We need to set up the Certificate Authority to secure our web server.
1. Create a new VM or clone for the Certificate Authority
2. Create a new user
  + `sudo useradd certificate_authority_username` (ex. certmother)
  + `sudo passwd certificate_authority_username` > enter password
3. Check that SSHD is running
4. Enable SSH SCP port: `firewall-cmd --permanent --add-port=22/tcp`

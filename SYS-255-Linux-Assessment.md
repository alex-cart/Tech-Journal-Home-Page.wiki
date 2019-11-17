Here are the approximate commands I used to run through the assessment:
* `sudo yum install httpd && yum install php`
  + install HTTPD and PHP for the purpose of being able to host the Wordpress domain.
* `firewall-cmd --zone=public --add-port=80/tcp --permanent && firewall-cmd --zone=public --add-port=443/tcp --permanent && firewall-cmd --reload`
  + Open port 80 (HTTP) and 443 (HTTPS) through the firewall.
* `sudo systemctl enable httpd && systemctl start httpd`
  + enable and start HTTPD
* `sudo yum install relmd samba samba-common oddjob oddjob-mkhomedir sssd`
  + I would get an error when trying to install sssd, along the lines that it was already installed but not the right version. And upgrading it would not fix it. We need the sssd package, "sssd-common-1.16.2-13.e17_6.8.x86_64"
* `sudo rpm -e --justdb sssd-client-1.16.2-13.el7_6.8.x86_64`
  + This package manager installed the package we needed, then upgraded it.
* `sudo yum upgrade realmd sssd`
* `shutdown -r now`
* `sudo yum upgrade realmd sssd && sudo yum install realmd sssd` (I ran this again for some reason, might be necessary)
* `sudo rpm -e --justdb sssd-client-1.16.2-13.el7_6.8.x86_64`(did this again again)
* `sudo yum install realmd sssd` (and again, I did this again)
* `sudo realm join --user=alex.cartwright-adm@alexandra.local alexandra.local`
* `ip addr show eth0 | grep inet | awk '{ print $2 }' |sed 's/\/.*//'`
* `curl http://icanhazip.com`
* `sudo yum install mariadb-server mariadb`
* `sudo systemctl start mariadb`
* `sudo mysql_secure_installation`
* `sudo systemctl enable maridb.service`
* `sudo yum install php php-mysql`
* `sudo systemctl restart httpd.service`
* `yum search php-`
* `sudo yum install php && yum update php`
* `wget -q http://rpms.remirepo.net/enterprise/remi-release-7.rpm`
* `wget -q https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`
* `sudo rpm -i remi-release-7.rpm epel-release-latest-7.noarch.rpm`
* `sudo yum-config-manager --enable remi-php72`
* `sudo yum install php`
* `sudo yum update php`
* `mysql -u root -p`
  + password is <b>Ch@mpl@1n!19</b>
  + `CREATE DATABASE wordpress;`
  + `CREATE USER alexandra@localhost IDENTIFIED BY 'alexWP';`
  + `GRANT ALL PRIVILEGES ON wordpress.* TO alexandra@localhost IDENTIFIED BY 'alexWP';`
  + `FLUSH PRIVILEGES;`
  + `exit`
* I did this all again for some reason
* `wget -q http://rpms.remirepo.net/enterprise/remi-release-7.rpm`
* `wget -q https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`
* `sudo rpm -i remi-release-7.rpm epel-release-latest-7.noarch.rpm`
* `sudo yum-config-manager --enable remi-php72`
* `sudo yum install php`
* `php --version`
* `sudo systemctl restart httpd`
* `sudo systemstl enable httpd`
* `sudo systemctl start httpd`
* `sudo systemctl restart php`


* `sudo yum install php-gd`
* `sudo service httpd restart`
* `cd ~ ; wget httpd://wordpress.org/latest.tar.gz`
* `sudo rsync -avP ~/wordpress/ /var/www/html`
* `cd ~`
* `wget http://wordpress.org/latest.tar.gz`
* `tar xzvf latest.tar.gz`
* `sudo rsync -avP ~/wordpress/ /var/www/html`
* `mkdir /var/www/html/wp-content/uploads`
* `sudo chown -R apache:apache /var/www/html/*`
* `cd /var/www/html`
* `cp wp-config-sample.php wp.config.php`
* `vim wp-config.php`
  + Change "/** The name of the database for WordPress */"
    + `define( 'DB_NAME', 'wordpress');`
  + Change "/** MySQL database username */"
    + `define( 'DB_NAME', 'alexandraWP');`
  + Change "/** MySQL database password */"
    + `define( 'DB_NAME', 'alexWP');`
* `rpm -i -remi-release-7.rpm epel-release-latest-7.noarch.rpm`
This is a fuckshit of commands that I am not certain are in the right order. Refer to this link:
[https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7)

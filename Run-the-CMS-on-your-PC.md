# Use VirtualBox OVA on Linux
1. Go to File > Host Network Manager. Create a new network named vboxnet0 with the IP address 192.168.56.1.
2. Download the appliance at https://download.integreat-app.de/development/integreat2018.ova
3. Set network in VM settings to _host only adapter_ in vboxnet0
4. User names

    1. Unix User: _integreat_, with password _integreat_ (sudo rights)
    2. MySQL user: _root_, with password _root_
    3. Wordpress user: _superadmin_, password _asdf_

5. Use the hosts file of your VM host to point the domain _integreat_ to the VM IP
6. The following commands on a Linux host allow the VM to connect to the internet

  `# echo 1 > /proc/sys/net/ipv4/ip_forward`

  `# iptables -A INPUT -i vboxnet0 -j ACCEPT`

  `# iptables -t nat -A POSTROUTING -o [HOST IFACE TO INET] -j MASQUERADE`

  `# iptables -A FORWARD -i vboxnet0 -j ACCEPT`

  `# iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT`

7. Make the VM reachable with the DNS name ```integreat```

  `# echo "192.168.56.100      integreat" >> /etc/hosts`

8. On the VM you need to manually add the default route and a DNS server:

  `# echo "nameserver 8.8.8.8" > /etc/resolv.conf`
  
  `# route add default gw 192.168.56.1`

# Use VirtualBox OVA on Windows

Warning: this setup exposes the VM to the local network!

1. Download the appliance at https://download.integreat-app.de/development/Integreat.ova
2. Set network in VM settings to _Bridged Adapter_
3. Start VM and check for ip address with ```ip a```.
4. On the Windows host, open ```notepad.exe``` as Administrator and open ```c:\Windows\System32\Drivers\etc\hosts```
5. Add a new line ```IP_ADDR integreat``` and replace IP_ADDR with the previously obtained IP, for example ```192.168.0.113 integreat```
6. Use Putty to connect to host ```integreat``` with user ```integreat``` and password ```integreat```. If the LAN uses a captive portal, use the command line browser ```w3m``` to log in.

# Set up a local Wordpress development environment

## Initial Installation
1. [Install LAMP](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04), on Windows use e.g. [XAMPP](www.apachefriends.org) (you don't need to install WordPress in this step, it will automatically be available by following the next steps)
2. Optional: install composer: https://getcomposer.org/download/. If you run Linux, see the Troubleshooting section regarding the `COMPOSER_HOME` variable
  1. For Linux users:
  2. run 
     `$ composer.phar install`
  3. Get PATH variable of Apache User 
      `$ sudo -u www-data printenv PATH`
  4. Add the following lines to /etc/apache2/envvars

      export COMPOSER_HOME=false

      export PATH=[Result of iii]:/path/to/your/wordpress
  5. restart apache2

3. Go to the web server root directory (i.e. C:\XAMPP\htdocs or /var/www/) and clone the repository into a folder called wordpress:
`git clone https://github.com/Integreat/cms.git wordpress`
4. Init the database
  1. Log in to your MySQL Server and create the database `wordpress`: `mysql -u root -p -e "CREATE DATABASE wordpress;"`
  2. Create a user `wordpress` for your database: `mysql -u root -p -e "CREATE USER wordpress@localhost IDENTIFIED BY 'dummy';" && mysql -u root -p -e "GRANT ALL PRIVILEGES ON wordpress.* TO wordpress@localhost;" && mysql -u root -p -e "FLUSH PRIVILEGES;"`
  3. Checkout the branch database in your wordpress folder (i.e. C:\XAMPP\htdocs\wordpress or /var/www/wordpress) `git checkout database`
  4. *Optional*: If you won't run wordpress on localhost, replace all occurrences of `localhost` in the database.sql with `your-domain.de`. Also modify the config.ini
  5. Import the file into your database: `mysql -u root -p wordpress < htdocs\wordpress\database.sql`
5. If you installed composer, go to `http://localhost/wordpress/deploy.php`. This will trigger final deployment scripts, such as dependency installation and WordPress plugin activation (note that this could take a few minutes). If composer is not installed, activate all needed Wordpress plugins manually in the wordpress backend.

Go to `http://localhost/wordpress/wp-admin` and use one of the logins below.

If you are experiencing any problems, check [Troubleshooting](https://github.com/Integreat/cms/wiki/Wordpress-local/#troubleshooting) section below

### Sites and Users
After initializing the database, several sites and users exist to work with.

Password for all users: `asdf`
* **Superuser**: superuser
* **Augsburg**: augsburgmanager, augsburgtrustedorga, augsburgorga
* **Bad Tölz**: badtoelzmanager, badtoelztrustedorga, badtoelzorga
* **Deutschland Template**: templatemanager

Database: user wordpress, pass dummy

Note: there might be inconsistencies in the database, please resolve them or create an issue if you find any.


### Troubleshooting
If you can't access `/wordpress` or you are being redirected to the production server, check the following:

1. The multisite-domain in the wp-config.php must point to localhost: `define('DOMAIN_CURRENT_SITE', 'localhost');`
2. The site url most point to localhost: `mysql -u root wordpress -e "select option_value from wp_options where option_name = 'home' or option_name = 'siteurl';"` should return 'http://localhost/wordpress'
3. The blog domains must point to localhost: `mysql -u root wordpress -e "select domain from wp_blogs where domain != 'localhost';"` should give no results
4. If you install Wordpress into a differently named folder, replace the path entries in the wp_blogs table with your folder name.
5. "AllowOverride" should be set to "All" for your Wordpress directory in your Apache configuration file.
6. Also, check `/var/log/apache/error.log` for any errors (if you are on linux)
7. Make sure that mod_rewrite is enabled in your apache.
The [Better Search Replace](https://wordpress.org/plugins/better-search-replace/) plugin might also come in handy.

#### The HOME or COMPOSER_HOME environment variable must be set for composer to run correctly
On Linux you'll have to set the `COMPOSER_HOME=false` for the apache-user www-data: add the following to `/etc/apache2/envvar`: 

    ##Disable composer home.
    ##This avoids errors where the COMPOSER_HOME and HOME are not set. Which does not work since www-data does not have a home directory.
    export COMPOSER_HOME=false
#### Composer Error: The openssl extension is missing
Make sure that you specified the right PHP executable (e.g. with XAMPP, the on in `../xampp/php` will be used) and that openssl is turned on in the `php.ini`.
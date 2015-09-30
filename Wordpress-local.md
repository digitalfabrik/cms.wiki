Set up a local Wordpress development environment

##On the server

1. Dump the database contents: `mysqldump -u root wordpress > wordpress.sql`

##Locally

1. Download the `wordpress.sql` dump via SFTP (we'll need that later)
2. Install [xampp](https://www.apachefriends.org/de/download.html) - select Apache, PHP and MySQL for the installation
3. Set up your database using the same database-name, user-name, user-password as on the server
  1. `create database wordpress;`
  2. `use wordpress;`
  3. `create user 'wordpress'@'localhost' identified by 'the-password';`
  4. `grant all privileges on wordpress.* to wordpress@localhost;`
4. Load the database contents: `mysql -u root wordpress < wordpress.sql`
5. Replace the site url: `mysql -u root wordpress -e "update wp_options set option_value = 'http://localhost/wordpress' where option_name = 'home' or option_name = 'siteurl';"`
6. Replace the blog domains: `mysql -u root wordpress -e "update wp_blogs set domain = 'localhost';`
7. Clone this repository into `/xampp/htdocs/wordpress`: `git clone https://github.com/Meash/refugee_assistance-cms.git wordpress`
8. In the wp-config.php, adjust the multisite domain: change `define('DOMAIN_CURRENT_SITE', 'vmkrcmar21.informatik.tu-muenchen.de');` to `define('DOMAIN_CURRENT_SITE', 'localhost');`

Finally, start Apache in your XAMPP control panel and open `localhost/wordpress` in your browser to view the site.

###Database Synchronization and Version Control
For continuous database updates from the server, check out the Wiki on [Database Synchronization and Version Control](https://github.com/Meash/refugee_assistance-cms/wiki/Database-synchronization-and-Version-Control)
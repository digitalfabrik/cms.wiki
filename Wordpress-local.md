#Set up a local Wordpress development environment

##On the server

1. `mysqldump -u root wordpress > wordpress.sql`

##Locally

1. Download the `wordpress.sql` dump via SFTP (we'll need that later)
2. Install [xampp](https://www.apachefriends.org/de/download.html) - select Apache, PHP and MySQL for the installation
3. Set up your database using the same database-name, user-name, user-password as on the server
  1. `create database wordpress;`
  2. `use wordpress;`
  3. `create user 'wordpress'@'localhost' identified by 'the-password';`
  4. `grant all privileges on wordpress.* to wordpress@localhost;`
4. Load the database contents: `mysql -u root wordpress < wordpress.sql`
5. Clone this repository into `/xampp/htdocs/refugee-assistance-cms`
6. Replace the contents of `/xampp/htdocs/index.php` with `<?php require_once(__DIR__ . '/refugee_assistance-cms/index.php');`

Finally, start Apache in your XAMPP control panel and open `localhost` in your browser to view the site.
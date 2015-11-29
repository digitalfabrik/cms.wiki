Set up a local Wordpress development environment

## Initial Installation
1. Install WordPress locally in a folder called `wordpress` below your web-root ([Ubuntu Tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-ubuntu-14-04), on Windows use e.g. [XAMPP](http://premium.wpmudev.org/blog/how-to-install-wordpress-locally-for-pcwindows-with-xampp/)) (don't worry about the settings, they will get overwritten anyway. You also don't need to setup multisite, the simplest installation is enough).
2. Init the database
  1. Open the `database.sql` file
  2. Replace all `vmkrcmar21.informatik.tu-muenchen.de` with `localhost` and `/var/www/html/wordpress` with `/your/path/to/wordpress`
  4. Run the file: `mysql wordpress < database.sql`
3. Pull the server files
  1. In your wordpress directory, execute `git init`
  2. `git remote add origin git@github.com:Meash/refugee_assistance-cms.git`
  3. `git fetch`
  4. `git reset --hard origin/master`
4. Adjust the database credentials: Open your `config.ini` file and change the database user/password to your local settings.

Go to http://localhost/wordpress/wp-admin and use your login from the livesystem.


### Troubleshooting
If you can't access `/wordpress` or you are being redirected to the production server, check the following:

1. The multisite-domain in the wp-config.php must point to localhost: `define('DOMAIN_CURRENT_SITE', 'localhost');`
2. The site url most point to localhost: `mysql -u root wordpress -e "select option_value from wp_options where option_name = 'home' or option_name = 'siteurl';"` should return 'http://localhost/wordpress'
3. The blog domains must point to localhost: `mysql -u root wordpress -e "select domain from wp_blogs where domain != 'localhost';"` should give no results
4. If you install Wordpress into a differently named folder, replace the path entries in the wp_blogs table with your folder name.
5. "AllowOverride" should be set to "All" for your Wordpress directory in your Apache configuration file.

The [Better Search Replace](https://wordpress.org/plugins/better-search-replace/) plugin might also come in handy.


### Syncing with the server
For synchronising the code, use `git pull` and `push`.
The server automatically pulls code pushed to the `master` branch.

Do NOT push your database to the server.
Generally, do all the configuration work on the server (i.e. plugin activiation, adding network sites, ...) and only develop code on your client.
For database updates from the server, check out the Wiki on [Database Synchronization](https://github.com/Meash/refugee_assistance-cms/wiki/Database-Synchronization)
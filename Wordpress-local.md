Set up a local Wordpress development environment

## Initial Installation
1. Install WordPress locally in a folder called `wordpress` below your web-root ([Ubuntu Tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-ubuntu-14-04), on Windows use e.g. [XAMPP](http://premium.wpmudev.org/blog/how-to-install-wordpress-locally-for-pcwindows-with-xampp/)) (don't worry about the settings, they will get overwritten anyway. You also don't need to setup multisite, the simplest installation is enough).
2. Install the plugin [wp-sync-db](https://github.com/wp-sync-db/wp-sync-db#installation)
  1. Download the latest [github-updater zip](https://github.com/afragen/github-updater/releases), extract it to the `wp-content/plugins` directory and activate it in your WordPress Plugins
  2. Do the same for the [wp-sync-db zip](https://github.com/wp-sync-db/wp-sync-db/releases)
3. Pull the server database
  1. Go to Tools > Migrate DB. Select `Pull` 
  2. Copy-Paste the server key `http://vmkrcmar21.informatik.tu-muenchen.de/wordpress
     3AZRH1ir7Nasr6r3Kv57NUuCnqyV8+0Z` (there should be a newline after the url)
  3. Add Row: `vmkrcmar21.informatik.tu-muenchen.de` -> `localhost`
  4. Press `Migrate DB`
4. Pull the server files
  1. In your wordpress directory, execute `git init`
  2. `git remote add origin git@github.com:Meash/refugee_assistance-cms.git`
  3. `git fetch`
  4. `git reset --hard origin/master`
5. Fix the multisite domain: Open your wp-config.php file, find the line that says `define('DOMAIN_CURRENT_SITE', 'vmkrcmar21.informatik.tu-muenchen.de');` and change it to `define('DOMAIN_CURRENT_SITE', 'localhost');`.

Go to http://localhost/wordpress/wp-admin and use your login from the livesystem.


### Troubleshooting
If you can't access `/wordpress` or you are being redirected to the production server, check the following:

1. The multisite-domain in the wp-config.php must point to localhost: `define('DOMAIN_CURRENT_SITE', 'localhost');`
2. The site url most point to localhost: `mysql -u root wordpress -e "select option_value from wp_options where option_name = 'home' or option_name = 'siteurl'; # should return 'http://localhost/wordpress'"`
3. The blog domains must point to localhost: `mysql -u root wordpress -e "select domain from wp_blogs where domain != 'localhost'; # should give no results"`

The [Better Search Replace](https://wordpress.org/plugins/better-search-replace/) plugin might also come in handy.


### Syncing with the server
For synchronising the code, use `git pull` and `push`.
The server automatically pulls code pushed to the `master` branch.

Do NOT push your database to the server.
Generally, do all the configuration work on the server (i.e. plugin activiation, adding network sites, ...) and only develop code on your client.
Altered database contents on the server should be `mysqldump`ed to the `database.sql` file. (Rationale: Find-Replace for the domains isn't perfect and error-prone. The server database must remain stable.)
For database updates from the server, check out the Wiki on [Database Synchronization](https://github.com/Meash/refugee_assistance-cms/wiki/Database-Synchronization)
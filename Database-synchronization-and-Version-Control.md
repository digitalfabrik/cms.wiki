Upload local database changes and put them into version control

## Prerequisites
1. Install the wp-sync-db plugin on the server
  1. `cd wp-content/plugins`
  2. `git clone https://github.com/afragen/github-updater.git`
  3. `git clone https://github.com/wp-sync-db/wp-sync-db.git`
  4. github-updater in den Plugin Einstellungen aktivieren
  5. wp-sync-db in den Plugin Einstellungen aktivieren
2. Allow pushing to the server: Go to Tools > Migrate DB > Settings and select the push option
3. Install the wp-sync-db plugin locally

## Syncing the database
1. On the server, go to Tools > Migrate DB and copy the link to push to the server
2. On the local client (network admin), go to Settings > Migrate DB, select Push and paste the link
3. Press Push

## Version Control
Since database values on the client might be different from the server, only commit from the server.
Thus, always sync the database first, then commit.

1. Go to the wordpress root: `cd /var/www/html/wordpress`
2. Create a database dump: `mysqldump -u root wordpress > database.sql`
3. Add and commit: `git add database.sql`, `git commit`

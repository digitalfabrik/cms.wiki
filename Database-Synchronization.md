Upload local database changes and put them into version control

## Prerequisites
1. Install the wp-sync-db plugin on the server
  1. `cd wp-content/plugins`
  2. `git clone https://github.com/afragen/github-updater.git`
  3. `git clone https://github.com/wp-sync-db/wp-sync-db.git`
  4. activate github-updater in the Plugin settings
  5. activate wp-sync-db in the Plugin settings
2. Allow pushing to and pulling from the server: Go to Settings > Migrate DB > Settings and select the push and pull options
3. Install the wp-sync-db plugin locally
4. Pull the database to your local machine: On the local client, go to Settings > Migrate DB, select Pull and copy-paste the server's connection info (found in Migrate DB > Settings). Finally click `Migrate DB`

## Syncing the database
1. On the server, go to Tools > Migrate DB and copy-paste the server's connection info (found in Migrate DB > Settings)
2. On the local client (network admin), go to Settings > Migrate DB, select Push and paste the link
3. Press `Migrate DB`

## Database Version Control
1. Go to the wordpress root: `cd /var/www/html/wordpress`
2. Create a database dump: `mysqldump -u root wordpress > database.sql`
3. Add and commit: `git add database.sql`, `git commit`

### Uploading the local database to the server
NOTE: Writing local database contents to the production server is potentially dangerous (test pages, different/faulty configuration).
Only do so if you really have to.

Since database values on the client might be different from the server, only commit from the server.
Thus, always sync the database first - replacing local phrases -, then commit.

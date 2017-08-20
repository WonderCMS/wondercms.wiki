## How to restore a backup in 3 steps

> NOTE: This step requires logging into your hosting control panel.

1. On your computer, unzip the backup you have downloaded through WonderCMS (Security -> Backup).
2. Log into your hosting providers **file manager** (through cPanel/FTP/DirectAdmin/admin panel, ...) with login information as provided by your hosting provider).
3. Upload and overwrite all files from the unzipped folder (on your computer) to your hosting provider.

#### If any errors occur after restoring a backup
  - set 755 permissions to all folders
  - set 644 permissions to all files
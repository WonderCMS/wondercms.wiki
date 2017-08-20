## How to restore a backup in 3 steps
Restoring a backup requires logging into your hosting administration panel/cPanel/file manager (with login information as provided by your hosting provider).

1. On your computer, unzip the backup you have downloaded through WonderCMS (Security -> Backup).
2. Log into your hosting providers file manager (FTP, SSH, ...).
3. Upload and overwrite all files from the unzipped folder (on your computer) to your hosting provider.

#### Errors after restoring backup
  - set 755 permissions to all folders
  - set 644 permissions to all files
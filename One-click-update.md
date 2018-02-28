### When there's a new version of WonderCMS available, an "Update" button appears above your settings panel.
 - Example of the Update button is shown [here](https://www.wondercms.com/WonderCMS-update-screenshot.png).

### Explanation of how it works
Once you're logged in your website, a **comparison between the version written the WonderCMS index.php file** and **the latest [version file](https://github.com/robiso/wondercms/blob/master/version)** on GitHub is made.

If those two versions are different, the update button appears as shown in the example above. Once the "Update" button is clicked, your old index.php file is overwritten with the new one we provide from GitHub.

### What gets updated/frequency
- index.php gets updated with each update
- htaccess gets rarely updated (but important updates DO happen)
  - **FUTURE NOTE: on January 1st 2019, an important WonderCMS update will be available and the htaccess file will be overwritten. To make the internet a safer place, WonderCMS powered websites will redirect to HTTPS:// by default.**

[Here's the .htaccess contents that will be included in the 2019 update](https://github.com/robiso/wondercms/wiki/Always-redirect-to-https-and-www#the-final-ultimate-htaccess-settings).


***
**NOTE 1: Always use the one click backup feature before updating. Delete backup files from server after downloading them.**

***
**NOTE 2: Backup your index.php if you've made changes to it. This prevents any changes made from being overwritten when updating.**

***
**NOTE 3: If you've made changes to index.php and want to turn off the update message (**STRONGLY DISCOURAGED DUE TO SECURITY UPDATES**), change the version number in your index.php to match with the latest [version number](https://github.com/robiso/wondercms/blob/master/version) and apply WonderCMS updates manually. This step would have to be repeated each time there is a new version of WonderCMS.**

***
**NOTE 4: Use [functions.php](https://github.com/robiso/wondercms/wiki/Optional%3A-functions.php-file) instead of editing index.php.**
# [Docs moved to new location](https://www.wondercms.com/docs/)

## Old WonderCMS documentation
    Use the quick links on your right to start reading up on WonderCMS.
    Start with some simple do's and don'ts listed below.

### ✓ DO
1. Change the default password and login URL immediately after setting up WonderCMS.
2. Always [backup](https://github.com/robiso/wondercms/wiki/Backup-all-files) before updating.
3. Install themes and plugins only from sources you trust.
4. [Check how to turn on "better security mode"](https://github.com/robiso/wondercms/wiki/Always-redirect-to-https-and-www#the-final-ultimate-htaccess-settings) - for Apache and NGINX users.
5. Create [functions.php](https://github.com/robiso/wondercms/wiki/Optional%3A-functions.php-file) instead of editing index.php.
6. If you are running WonderCMS on a local machine, install a certificate to avoid [the persistent "Update" message error](https://github.com/robiso/wondercms/wiki/Persistent-%22New-WonderCMS-update-available%22-message).


### ✗ DON'T
1. **Don't edit index.php**.
    - Important because the built in **[one click updater](https://github.com/robiso/wondercms/wiki/One-click-update) overwrites index.php**. Any changes  made to index.php **WILL BE LOST** after clicking "Update".
2. WonderCMS supports running JavaScript anywhere. Be careful not to paste random/malicious JavaScript code.
3. Do not install custom modules from sources you do not trust.
4. Don't upload random SVG files.
    - WonderCMS supports uploading SVG's which could also contain JavaScript code.
    - Don't get tricked into uploading malicious SVG's. If in doubt, avoid uploading any SVG file extension.
***

## Common questions / help
* [[List of common errors]] and fixes
* How to [[backup all files]]
* How to find or [[recover login URL]]
* How to [[reset password]] to admin
* How to [[change default login URL]]
* How to [[change default password]]
* How to [[restore backup]]
* How to [[update]]
* What does the [[default database.js]] look like
* What are blocks and how to [[create new editable areas or editable blocks]]
* What is the WonderCMS [[5 file structure]]

### Theme help
* How to [[add favicon]]
* How to [[create theme in 8 easy steps]]
* List of all available [[theme tags]]


***
Need support? Check out the [WonderCMS community](https://www.wondercms.com/forum).
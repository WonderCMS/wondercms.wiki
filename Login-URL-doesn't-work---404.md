## How to fix "Sorry, page not found" when visiting login URL and some other URLs
There are 5 files when you unzip WonderCMS and one of them is a file called **.htaccess** (notice the dot in the name).

On some systems, **files that start their name with a dot are hidden** and can't be copied. To make WonderCMS work, you  have two options. Either (1) enable the visibility of hidden files on your computer OR (2) manually create a **.htaccess** file on your server.

## Fix 1: enable visibility of hidden files on your computer
   - [How to show hidden files on Windows 7/8/10](https://www.technipages.com/show-hidden-files-windows)
   - [How to show hidden files on macOS Sierra](https://ianlunn.co.uk/articles/quickly-showhide-hidden-files-mac-os-x-mavericks)
   - [How to show hidden files on earlier macOS versions](https://ianlunn.co.uk/articles/quickly-showhide-hidden-files-mac-os-x-mavericks/#show-hide-hidden-files-using-terminal)
   - [How to show hidden files on Ubuntu](https://help.ubuntu.com/stable/ubuntu-help/files-hidden.html)
 - Once you see the **.htaccess** file, upload it to your hosting provider along with the other files where you want WonderCMS installed.

## OR Fix 2: Manually create a **.htaccess** file on your server (or edit an existing one) with the content below
```
Options -Indexes
ServerSignature Off
RewriteEngine on
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.+)$ index.php?page=$1 [QSA,L]
RewriteRule database.js - [F]
RewriteRule cache.json - [F]
```

After applying either of these fixes, all URLs should be working properly.

## Why is .htaccess necessary?
.htaccess is a server file that servers multiple purposes:
1. Prevents access to database.js.
2. Creates clean URLS.
   - _example.com/index.php?page=home_ **becomes** _example.com/home_
3. Disables server signature.
4. Disables directory and files listing.
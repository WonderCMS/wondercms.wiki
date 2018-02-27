**IMPORTANT: Always create a backup prior to editing anything.**

## Apache
Below are some additional configurations for the _.htaccess_ file.
Paste these lines at the bottom of your _.htaccess_ file
```
Header always edit Set-Cookie (.*) "$1; HTTPOnly"
Header always set X-XSS-Protection "1; mode=block"
Header always set X-Content-Type-Options: nosniff
Header always append X-Frame-Options SAMEORIGIN
Header set Referrer-Policy: strict-origin-when-cross-origin
```
These changes bring:
- a stricter cookie policy,
- additional XSS protection for when the user has it turned off by default (server side),
- MIME type sniffing prevention,
- iframes to be allowed only from the same origin and a
- stricter referrer policy

Your final .htaccess file with the above changes should look like
```
Options -Indexes
ServerSignature Off

RewriteEngine on
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.+)$ index.php?page=$1 [QSA,L]
RewriteRule database.js - [F]

Header always edit Set-Cookie (.*) "$1; HTTPOnly"
Header always set X-XSS-Protection "1; mode=block"
Header always set X-Content-Type-Options: nosniff
Header always append X-Frame-Options SAMEORIGIN
Header set Referrer-Policy: strict-origin-when-cross-origin
```

## In addition to the above, consider ALWAYS redirecting to https:// - [check the ULTIMATE htaccess settings](https://github.com/robiso/wondercms/wiki/Always-redirect-to-https-and-www#the-final-ultimate-htaccess-settings)

## Also check how to add SRI tags to your custom theme
- https://github.com/robiso/wondercms/wiki/Add-SRI-tags-to-your-theme-libraries
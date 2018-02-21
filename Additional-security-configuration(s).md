## Apache
Paste these lines at the bottom of your _.htaccess_ file
```
Header always edit Set-Cookie (.*) "$1; HTTPOnly"
Header always set X-XSS-Protection "1; mode=block"
Header always set X-Content-Type-Options: nosniff
Header always append X-Frame-Options SAMEORIGIN
Header set Referrer-Policy: strict-origin-when-cross-origin
```
This brings
- a stricter cookie policy
- additional XSS protection for when the user has is turned off by default (server side)
- MIME type sniffing prevention
- iframes to be allowed only from the same origin
- stricter referrer policy

## Also check how to add SRI tags to your custom theme
- https://github.com/robiso/wondercms/wiki/Add-SRI-tags-to-your-theme-libraries
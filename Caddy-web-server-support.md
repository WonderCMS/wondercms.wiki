```
example.com {
  root * /var/www/wondercms
  file_server

  respond /cache.json 403
  respond /database.js 403

  try_files {path} {path}/ /index.php?page={http.request.orig_uri.path.file}&{query}

  php_fastcgi unix//var/run/php/php7.4-fpm.sock
  }
```
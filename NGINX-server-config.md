Paste the below code into your NGINX server config file - **nginx.conf**

```
location ~ database.js {
	return 403;
}

autoindex off;

location / {
	if (!-e $request_filename) {
		rewrite ^/(.+)$ /index.php?page=$1 last;
	}
}
```

The code above replicates Apache's htaccess functionality with the power of your NGINX server config. Since NGINX doesn't have the "traditional" htaccess file, this is necessary to make WonderCMS work properly.

***
**NOTE: The code above is required to deny access to database.js and make clean URL's which are SEO friendly.**
***
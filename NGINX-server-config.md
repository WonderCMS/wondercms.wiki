Paste the below code into your NGINX server config.

`location ~ database.js {`
	`return 403;`
`}`

`autoindex off;`

`location / {`
	`if (!-e $request_filename) {`
		`rewrite ^(.+)$ /index.php?page= break;`
	`}`
`}`

The code above replicates Apache's htaccess functionality with your server config (since NGINX doesn't have the "traditional" htaccess file, this is necessary).

***
**NOTE: The code above is required to deny access to database.js and make clean URL's which are SEO friendly.**
***
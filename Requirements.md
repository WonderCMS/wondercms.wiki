- PHP 7.1 or greater
  - cURL extension (for local servers, install a certificate to avoid the [persistent "Update" message error](https://github.com/robiso/wondercms/wiki/Persistent-%22New-WonderCMS-update-available%22-message#why-does-the-update-message-appear))
  - mbstring extension
  - ZIP extension
- mod_rewrite module on Apache (for NGINX and IIS, check the links below)
- any type of hosting/server (Apache, NGINX or IIS)

To run WonderCMS on NGINX - [1 step editing of server config is required as shown here](https://github.com/robiso/wondercms/wiki/NGINX-server-config).

To run WonderCMS on IIS - [1 step editing of web.config is required as shown here](https://github.com/robiso/wondercms/wiki/IIS-server-config).

_WonderCMS will also run on lower PHP versions (5.5+), but it's highly inadvisable, as it's unsupported._
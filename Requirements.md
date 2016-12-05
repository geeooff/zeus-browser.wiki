# Server requirements
1. Linux (because of hard-coded things)
2. [NGINX](https://nginx.org/en/)
    * [secure_link](http://nginx.org/en/docs/http/ngx_http_secure_link_module.html) module, for direct authentication feature
3. [PHP](http://www.php.net)
    * [Intl](http://php.net/manual/en/intl.installation.php) extension, because of i18n rules
    * [XML_Serializer](https://pear.php.net/package/XML_Serializer/) PEAR Package, only used for debug purposes (will be surely removed in future)
4. [MediaInfo](https://sourceforge.net/projects/mediainfo)
5. Media files

Under Linux Debian 8.6 _jessie_, these packages will do the job: `nginx-extras`, `php5-fpm`, `php5-intl`, `php-xml-serializer` and `mediainfo`.

# Development requirements
1. Node.js
2. Text editor
3. A brain
4. One or two eyes
5. Several fingers
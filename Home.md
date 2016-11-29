# Requirements
1. Linux (because of hard-coded things)
1. [NGINX](https://nginx.org/en/) with [secure link](http://nginx.org/en/docs/http/ngx_http_secure_link_module.html) module
2. [PHP](http://www.php.net)
3. [MediaInfo](https://sourceforge.net/projects/mediainfo)

Under Linux Debian 8.6 _jessie_, these packages will do the job: `nginx-extras`, `php5-fpm` and `mediainfo`.

# Installation
Actually, you have to reserve root paths to serve files. It basically _works_, but needs **improvements**.

* `/dl` : index.php and configuration files (basic auth enabled)
* `/dl-res`: Web assets (images, css, fonts...) (basic auth enabled)
* `/dl-guest`: Web download root for guest user (basic auth enabled)
* `/dl-admin`: Web download root for administrator (basic auth enabled)
* `/dl-guest-link`: Direct download root for guest user using secure links (basic auth disabled)
* `/dl-admin-link`: Direct download root for administrator using secure links (basic auth disabled)

## NGINX
```
server {
	...
	
	location /dl {
		auth_basic                  "Zeus Browser Authentication";
		auth_basic_user_file        /etc/nginx/passwd/zeusbrowser-guests;

		if ( $request_method !~ ^(GET|HEAD)$ ) {
			return 444;
		}

		add_header                  Cache-Control "no-cache";

		include                     /etc/nginx/fastcgi_params;
		fastcgi_index               index.php;
		fastcgi_param               SCRIPT_FILENAME $document_root/dl/index.php;
		fastcgi_pass                unix:/run/php/php7.0-fpm.sock;
	}

	location /dl-res {
		auth_basic                  "Zeus Browser Authentication";
		auth_basic_user_file        /etc/nginx/passwd/zeusbrowser-guests;

		location ~* \.(?:inc\.php|inc|[p]?htm[l]?)$ {
			deny all;
		}
	}

	location /dl-admin {
		auth_basic                  "Zeus Browser Authentication";
		auth_basic_user_file        /etc/nginx/passwd/zeusbrowser-admins;

		autoindex                   on;
		autoindex_exact_size        off;
		autoindex_localtime         on;

		add_header                  Cache-Control "private, max-age=86400";
	}

	location /dl-guest {
		auth_basic                  "Bitches Authentication";
		auth_basic_user_file        /etc/nginx/passwd/zeus.smartgeek.net-guests;

		autoindex                   on;
		autoindex_exact_size        off;
		autoindex_localtime         on;

		add_header                  Cache-Control "private, max-age=86400";
	}

	location /dl-admin-link {

		auth_basic                  off;

		secure_link                 $arg_md5,$arg_expires;
		secure_link_md5             "$uri$secure_link_expires myprivatekey";

		if ($secure_link = "") {
			return 403;
		}

		if ($secure_link = "0") {
			return 410;
		}

		add_header                  Cache-Control "private, max-age=86400";
	}

	location /dl-guest-link {

		auth_basic                  off;

		secure_link                 $arg_md5,$arg_expires;
		secure_link_md5             "$uri$secure_link_expires myprivatekey";

		if ($secure_link = "") {
			return 403;
		}

		if ($secure_link = "0") {
			return 410;
		}

		add_header                  Cache-Control "private, max-age=86400";
	}
}
```

# TODO
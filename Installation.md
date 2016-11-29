Actually, you have to reserve root paths to serve files. It basically _works_, but needs **improvements**.

* `/dl` : index.php and configuration files (basic auth enabled)
* `/dl-res`: Web assets (images, css, fonts...) (basic auth enabled)
* `/dl-guest`: Web download root for guest user (basic auth enabled)
* `/dl-admin`: Web download root for administrator (basic auth enabled)
* `/dl-guest-link`: Direct download root for guest user using secure links (basic auth disabled)
* `/dl-admin-link`: Direct download root for administrator using secure links (basic auth disabled)
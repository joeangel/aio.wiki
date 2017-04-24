# Welcome to the aio wiki!

## pull/push from multiple remote locations
http://stackoverflow.com/a/849960

## Nginx on Mac
Docroot is: `/usr/local/var/www`

The default port has been set in `/usr/local/etc/nginx/nginx.conf` to `8080` so that nginx can run without sudo.

nginx will load all files in /usr/local/etc/nginx/servers/.

if you don't want/need a background service you can just run:
```
sudo nginx  
```

if you need stop:
```
sudo nginx -s stop
```

WARNING: brew services will fail when run under tmux.
The [ccswim_viz](https://github.com/nickmatthews713/ccswim_viz) and [ccswims-api](https://github.com/nickmatthews713/ccswims-api) applications are hosted on a virtual machine on Digital Ocean. 

## VM Overview

- **VM Name**: ccswimviz-2vcpu-2gb
- **Image**: Ubuntu 22.04 (LTS) x64
- **Specs**: 2vcpu/2gb ram/60gb disk
- **Public IP**: 68.183.121.61

### Domain -> ccswimviz.com
the domain is registered through Namecheap under Nicks's account (nickd.mf7@gmail.com). The Domain Name Servers have been set to redirect to Digital Ocean (ns1.digitalocean.com, ns2.digitalocean.com, ns3.digitalocean.com). SSL is registered alongside the domain in Namecheap and was verified via CNAME.

## Nginx

### CCSwimViz
The CCSwimviz web application is run in nginx.  
static web files location...
```sh
/var/www/ccswimviz.com/html/[flutter web folder]
```

Nginx configuration files...
```sh
/etc/nginx
```
This folder contains 2 directories (sites-enabled) and (sites-available). Raw file configurations are created in the sites-available folder. Create symlinks to these raw files within the sites-enabled folder. Nginx will look in sites-enabled when starting the server.

Check Nginx configuration
```sh
nginx -t
```

Create a symlink in sites-enabled
```sh
ln -s {sites-available/existing_file_name} {sites-enabled/same_file_name}
```

Reloading, Starting, and Stopping Nginx
```sh
# Reload (execute after changing conf files)
systemctl reload nginx.service

# Start
systemctl start nginx.service

# Stop
systemctl stop nginx.service
```

#### SSL Certs
```sh
/etc/ssl/certs/www_ccswimviz_com.crt
/etc/ssl/certs/www_ccswimviz_com.crt
```

## CCSwims-API
The ccswims-api is a WSGI server run as a system service with the Python package Gunicorn.
```sh
/etc/systemd/system/ccswims-api.service
```

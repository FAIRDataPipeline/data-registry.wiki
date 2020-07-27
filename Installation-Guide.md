## Setting up the database

## Installing the server

To install the server you will need Python3 with the virtual environment python package.

```
git checkout git@github.com:ScottishCovidResponse/data-registry.git
cd data-registry
python -m virtualenv venv
. venv/bin/activate
pip3 install -r requirements.txt
```

## Running the server with gunicorn and nginx

### Setting up the gunicorn service

As root, create the file /etc/systemd/system/gunicorn.socket containing:

```shell
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock

[Install]
WantedBy=sockets.target
```

and create the file `/etc/systemd/system/gunicorn.service` containing:

```
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
User=ubuntu
Group=ubuntu
WorkingDirectory=/home/ubuntu/scrc
ExecStart=/home/ubuntu/scrc/dataregistry_env/bin/gunicorn \
          --access-logfile - \
          --workers 3 \
          --bind unix:/run/gunicorn.sock \
          dataregistry.wsgi:application

[Install]
WantedBy=multi-user.target
```

As root, start the gunicorn socket service. The gunicorn service will automatically be started as necessary.

```
systemctl start gunicorn.socket
systemctl enable gunicorn.socket
```

### Setting up nginx

Create a server block for your domain in `/etc/nginx/sites-available`, for example `/etc/nginx/sites-available/test.scrc.uk`.

Example contents:

```
server {
    server_name data.scrc.uk;

    listen 80 default_server;
    listen [::]:80 default_server;

    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root /home/ubuntu/data-registry;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/run/gunicorn.sock;
    }
}
```

Create a symbolic link to enable this site in nginx:

```
ln -s /etc/nginx/sites-available/data.scrc.uk /etc/nginx/sites-enabled/
```

and start nginx:

```
systemctl start nginx
```

Obtain a certificate from Let's Encrypt, e.g.

```
certbot --nginx -d test.scrc.uk
```

where the DNS name will have to be adjusted as appropriate. This will update the nginx site config file so it should now look something like:

```
server {
    server_name data.scrc.uk; # managed by Certbot

    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root /home/ubuntu/data-registry;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/run/gunicorn.sock;
    }

    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/data.scrc.uk/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/data.scrc.uk/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}

server {
    if ($host = data.scrc.uk) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    server_name data.scrc.uk;

    listen 80 ;
    listen [::]:80 ;
    return 404; # managed by Certbot
}
```
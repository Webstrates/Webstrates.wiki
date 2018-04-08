## Clone Webstrates Git Repository and Build Project

Remote login to your server using SSH. Navigate to `/opt/` directory and clone Webstrates repository
from GitHub. Eventually, admin (sudo) privileges are required.

```
$> cd /opt/
$> sudo git clone https://github.com/Webstrates/Webstrates.git
$> cd Webstrates/
$> sudo npm install --production
$> sudo npm run build
```

More information on how to install node version >= 8 can be found at [https://nodejs.org/en/download/package-manager/](https://nodejs.org/en/download/package-manager/)

Test the Webstrates server by running `npm start`. It should produce the following output.

```
> webstrate@1.0.0 start /opt/Webstrates
> node webstrates.js

Basic auth enabled
Listening on http://localhost:7007/
```

## Create System User Account

Webstrates will run as a service using the dedicated system user account webstrates. Execute the 
following command to add the system user account and a group with the same name. This user/group
will be used later to start/stop Webstrates systemd service.

```
$> sudo adduser --system --no-create-home --group webstrates
```

Change permissions to `webstrates:webstrates` system user and group.

```
$> cd /opt/
$> sudo chown -R webstrates:webstrates Webstrates/
```

## Configure systemd to Run Webstrates as a Service

Create `webstrates.service` in `/lib/systemd/system/` folder, which holds the systemd configuration.

```
$> sudo nano /lib/systemd/system/webstrates.service
```

Then add the following contents to the `webstrates.service` file.

```
[Unit]
Description=Webstrates server

[Service]
User=webstrates
WorkingDirectory=/opt/Webstrates
ExecStart=/usr/bin/node webstrates.js
Restart=always

[Install]
WantedBy=multi-user.target
```

Save and close this file. Next, enable the Webstrates service, reload the daemon, and finally
start the service.

```
$> sudo systemctl enable webstrates.service
$> sudo systemctl daemon-reload
$> sudo systemctl restart webstrates
```

The service can be checked by executing `sudo systemctl status webstrates`. When everyting runs as
inteded, you should be able to access the Webstrates server at `http://webstrates.example.com:7007/`.
Make sure the firewall allows connections on port 7007.

## Webstrate behind Nginx Proxy

The following sections show how to configure Nginx proxy to run the Webstrates server on port 80. Install
`nginx` if not already installed.

```
$> sudo apt-get install nginx
```

Then create an Nginx configuration at `/etc/nginx/sites-available/`.

```
$> sudo nano /etc/nginx/sites-available/webstrates
```

Copy and paste the following configuration to the `webstrates` file.

```
server {
    listen 80;
    listen [::]:80;

    server_name webstrates.example.com;

    gzip on;
    gzip_types text/plain text/html text/css application/json application/javascript text/xml application/xml text/javascript;

    location / {
        proxy_buffer_size 128k;
        proxy_buffers 8 256k;
        proxy_busy_buffers_size 256k;

        proxy_pass http://127.0.0.1:7007/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        client_max_body_size 102M;
    }
}
```

Soft-link webstrates configuration to nginx' sites-enabled configuration folder.

```
$> sudo ln -s /etc/nginx/sites-available/webstrates /etc/nginx/sites-enabled/
```

Restart `nginx` service to apply changes.

```
$> sudo service nginx restart
```

## Enable SSL using Nginx

### SSL Certificate

Create self-signed certificate or request a valid certificate from letsencrypt service. For the latter
the `letsencrypt` command needs to be installed.

```
$> sudo apt-get install letsencrypt
```

Make sure no service runs on port 80 before you execute the following command. The `letsencrypt`
command runs a standalone server to provide access to files required by letsencrypt service.

Stop nginx service, which was started earlier.

```
$> sudo service nginx stop
```

Let's request a valid certificate using `letsencrypt`. Change the command to reflect your domain
accordingly.

```
$> sudo letsencrypt certonly --standalone -d webstrates.example.com
```

The `letsencrypt` command eventually requires additional user input such as the server admin's email
address. Once the certificate request process is completed, change the previous Nginx configuration at
`/etc/nginx/sites-available/webstrates` to the following. Please replace `webstrates.example.com`
in the configuration with your respective domain.

```
server {
    listen 80;
    listen [::]:80;

    server_name webstrates.example.com;

    # enforce https
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name webstrates.example.com;

    ssl_certificate /etc/letsencrypt/live/webstrates.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/webstrates.example.com/privkey.pem;

    gzip on;
    gzip_types text/plain text/html text/css application/json application/javascript text/xml application/xml text/javascript;

    location / {
        proxy_buffer_size 128k;
        proxy_buffers 8 256k;
        proxy_busy_buffers_size 256k;

        proxy_pass http://127.0.0.1:7007;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header X-Forwarded-For $remote_addr;
        client_max_body_size 102M;
    }
}

```

Soft-link webstrates configuration to nginx' sites-enabled configuration folder if not
already done in a previous step. 

```
$> sudo ln -s /etc/nginx/sites-available/webstrates /etc/nginx/sites-enabled/
```

Restart `nginx` service to apply changes.

```
$> sudo service nginx restart
```

Now you should be all set and Webstrates should run at `https://webstrates.example.com`.


## Install Nginx ##

On Ubuntu, Debian, Linux Mint, etc. install nginx with `sudo apt-get install nginx`.

## Configure Nginx ##

We assume that you want to serve the ctpwdgen-sync-server as a separate virtual host.

Create a new file in `/etc/nginx/sites-available/` with the name of your vhost. Copy the following configuration into your file:

    server{
        listen 80;
        server_name passwordsync.localhost;
        rewrite        ^ https://$server_name$request_uri? permanent;
    }
    
    server{
        listen 443 ssl;

        server_name passwordsync.localhost;
        access_log /var/log/nginx/passwordsync_access.log;
        error_log /var/log/nginx/passwordsync_error.log;

        ssl_certificate /etc/ssl/certs/myOwnCA/chain.pem;
        ssl_certificate_key /etc/ssl/certs/myOwnCA/server.key;

        ssl_prefer_server_ciphers on;
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-RC4-SHA:ECDHE-RSA-AES256-SHA:ECDHE-RSA-AES128-SHA:RC4-SHA;

        root /var/www/vhost/passwordsync;

        location / {
                try_files $uri $uri/ /index.php?$args;
        }

        location ~ \.php$ {
                fastcgi_pass unix:/var/run/php5-fpm.sock;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                include fastcgi_params;
        }
    }

This config will redirect all http traffic to https. HTTPS will be introduced with TLS 1.0 to TLS 1.2 with perfect forward secrecy using Diffie-Hellmann key exchange.

Please adjust the `server_name` and the names of the logfiles. If you place the certificate and key at another directory you have to adjust that too.

## Install php ##

`sudo apt-get install php5-fpm` This will pull in all the dependencies for php5.

## Generate Keys ##

Create the certificate chain like described [here](certificates)

Place the chain and the key of the server certificate at the position as specified in the nginx configuration.

Please make sure that the certificate key can only be read by root and that both files are owned by root:

    ~$ sudo chown root:root /etc/ssl/certs/myOwnCA/server.key
    ~$ sudo chmod 600 /etc/ssl/certs/myOwnCA/server.key
    ~$ sudo chown root:root /etc/ssl/certs/myOwnCA/chain.pem 
    ~$ ls -la /etc/ssl/certs/myOwnCA/
    -rw------- 1 root root 1679 Mai 29 14:11 /etc/ssl/certs/myOwnCA/server.key
    -rw-rw-r-- 1 root root 1363 Mai 29 14:14 /etc/ssl/certs/myOwnCA/chain.pem

## Activate Vhost ##

After configuration you have to activate the vhost. To do that place a symlink to the configuration in `/etc/nginx/sites-enabled/`.

    sudo ln -s /etc/nginx/sites-available/passwordsync /etc/nginx/sites-enabled/passwordsync

After that restart nginx: `sudo service nginx restart`
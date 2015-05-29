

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

        ssl_certificate /etc/ssl/certs/passwordsync.pem;
        ssl_certificate_key /etc/ssl/certs/passwordsync.key;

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

We will generate self-signed keys because for them you do not have to pay. You can use keys signed by a CA which are generated very similar. Of course the certificate signing process will be different but your CA will give you instructions  how to do that.

First generate a key in ascii format: `openssl genrsa -des3 -out passwordsync.key 2048`

    Generating RSA private key, 2048 bit long modulus
    ........................................................................................+++
    .............................+++
    e is 65537 (0x10001)
    Enter pass phrase for passwordsync.key:
    Verifying - Enter pass phrase for passwordsync.key:

This command asks for a password for the key. This is the case because the key is encrypted with the -des3 option. We will remove this encryption and the password in a later step so it doesn't matter which password you use. We used `123456` which is a very insecure password but fast to type.

After that create a certificate signing request: `openssl req -new -key passwordsync.key -out passwordsync.csr`

    Enter pass phrase for passwordsync.key:
    You are about to be asked to enter information that will be incorporated
    into your certificate request.
    What you are about to enter is what is called a Distinguished Name or a DN.
    There are quite a few fields but you can leave some blank
    For some fields there will be a default value,
    If you enter '.', the field will be left blank.
    -----
    Country Name (2 letter code) [AU]:de
    State or Province Name (full name) [Some-State]:Niedersachsen
    Locality Name (eg, city) []:Hannover
    Organization Name (eg, company) [Internet Widgits Pty Ltd]:c't
    Organizational Unit Name (eg, section) []:Systemtechnik Ressort
    Common Name (e.g. server FQDN or YOUR name) []:passwordsync.localhost
    Email Address []:jme@ct.de
    
    Please enter the following 'extra' attributes
    to be sent with your certificate request
    A challenge password []:
    An optional company name []:

In the first line you will be asked for the insecure password you just entered. After that some information is asked which will get displayed alongside the certificate. The only thing that really matters is the `Common Name`. Enter your virtual host exactly like you specified in the webserver configuration. If the common name differs from the domain in the url all clients will reject to use the certificate.

As an optional next step we remove the password. You can keep the password which might offer some extra security in some special scenarios. Be aware that if you keep the password you will have to enter it each time the webserver starts or restarts.

    ~$ mv passwordsync.key passwordsync.key.orig
    ~$ openssl rsa -in passwordsync.key.orig -out passwordsync.key
    Enter pass phrase for passwordsync.key.orig:
    writing RSA key

This is the last time you have to enter the insecure password.

The next step is to self sign the certificate. If you pay a CA they do this step for you using their key.

This command signs the certificate with its own key: `openssl x509 -req -days 2492 -in passwordsync.csr -signkey passwordsync.key -out passwordsync.pem`

Place the certificate and the key at the position as specified in the nginx configuration.

Please make sure that the certificate key can only be read by root and that both files are owned by root:

    ~$ sudo chown root:root /etc/ssl/certs/passwordsync.key
    ~$ sudo chmod 600 /etc/ssl/certs/passwordsync.key
    ~$ sudo chown root:root /etc/ssl/certs/passwordsync.pem 
    ~$ ls -la /etc/ssl/certs/passwordsync.*
    -rw------- 1 root root 1679 Mai 29 14:11 /etc/ssl/certs/passwordsync.key
    -rw-rw-r-- 1 root root 1363 Mai 29 14:14 /etc/ssl/certs/passwordsync.pem

## Activate Vhost ##

After configuration you have to activate the vhost. To do that place a symlink to the configuration in `/etc/nginx/sites-enabled/`.

    sudo ln -s /etc/nginx/sites-available/passwordsync /etc/nginx/sites-enabled/passwordsync

After that restart nginx: `sudo service nginx restart`
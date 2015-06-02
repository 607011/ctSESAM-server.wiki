# Generating a certificate chain with a new CA #

We will generate self-signed keys because you do not have to pay for them. You can use keys signed by a CA which are generated similarly. Of course the certificate signing process will be different but your CA will give you instructions on how to do that.

First generate a key for the CA in ASCII format:

    ~$ openssl genrsa -aes256 -out CA.key 2048

    Generating RSA private key, 2048 bit long modulus
    ..........................................+++
    ...................................................................................................+++
    e is 65537 (0x10001)
    Enter pass phrase for CA.key:
    Verifying - Enter pass phrase for CA.key:

This command asks for a password for the key. Use a secure password for this one. You only need this key to sign the intermediate certificate so the password can be quite long.

Next we can create a certificate for the CA:

    ~$ openssl req -x509 -new -nodes -extensions v3_ca -key CA.key -days 2492 -out CA.pem -sha512

    Enter pass phrase for CA.key:
    You are about to be asked to enter information that will be incorporated
    into your certificate request.
    What you are about to enter is what is called a Distinguished Name or a DN.
    There are quite a few fields but you can leave some blank
    For some fields there will be a default value,
    If you enter '.', the field will be left blank.
    -----
    Country Name (2 letter code) [AU]:DE
    State or Province Name (full name) [Some-State]:Niedersachsen
    Locality Name (eg, city) []:Hannover
    Organization Name (eg, company) [Internet Widgits Pty Ltd]:c't
    Organizational Unit Name (eg, section) []:Systemtechnik
    Common Name (e.g. server FQDN or YOUR name) []:My Own CA
    Email Address []:jme@ct.de

After that we can create a key for the indtermediate certificate. This is basically the same command with a different Filename.

    ~$ openssl genrsa -aes256 -out intermediate.key 2048

    Generating RSA private key, 2048 bit long modulus
    ....................................+++
    ................................+++
    e is 65537 (0x10001)
    Enter pass phrase for intermediate.key:
    Verifying - Enter pass phrase for intermediate.key:

Now the Signature for the intermediate certificate can be requested:

    ~$ openssl req -sha256 -new -key intermediate.key -out intermediate.csr

    Enter pass phrase for intermediate.key:
    You are about to be asked to enter information that will be incorporated
    into your certificate request.
    What you are about to enter is what is called a Distinguished Name or a DN.
    There are quite a few fields but you can leave some blank
    For some fields there will be a default value,
    If you enter '.', the field will be left blank.
    -----
    Country Name (2 letter code) [AU]:DE
    State or Province Name (full name) [Some-State]:Niedersachsen
    Locality Name (eg, city) []:Hannover
    Organization Name (eg, company) [Internet Widgits Pty Ltd]:c't  
    Organizational Unit Name (eg, section) []:Systemtechnik
    Common Name (e.g. server FQDN or YOUR name) []:My Own CA      
    Email Address []:jme@ct.de
    
    Please enter the following 'extra' attributes
    to be sent with your certificate request
    A challenge password []:
    An optional company name []:

You might have to create some directory structure for the certificate generation. On Ubuntu the default subdirectory for settings is `demoCA`. You may halso have to initialize some variables:

    ~$ mkdir demoCA
    ~$ mkdir demoCA/newcerts
    ~$ touch demoCA/index.txt
    ~$ echo 1000 > demoCA/serial

After that the following command should succeed:

    ~$ openssl ca -keyfile CA.key -cert CA.pem -extensions v3_ca -notext -md sha256 -in intermediate.csr -out intermediate.pem

    Using configuration from /usr/lib/ssl/openssl.cnf
    Enter pass phrase for CA.key:
    Check that the request matches the signature
    Signature ok
    Certificate Details:
            Serial Number: 4096 (0x1000)
            Validity
                Not Before: Jun  1 15:28:38 2015 GMT
                Not After : May 31 15:28:38 2016 GMT
            Subject:
                countryName               = DE
                stateOrProvinceName       = Niedersachsen
                organizationName          = c't
                organizationalUnitName    = Systemtechnik
                commonName                = My Own CA
                emailAddress              = jme@ct.de
            X509v3 extensions:
                X509v3 Subject Key Identifier: 
                    2C:B5:72:FC:FA:38:09:A6:2C:99:4C:40:47:13:98:6F:22:21:81:D4
                X509v3 Authority Key Identifier: 
                    keyid:2C:D3:C7:7C:74:1C:2D:46:5E:0C:1B:6B:58:A4:60:91:16:70:68:01

                X509v3 Basic Constraints: 
                    CA:TRUE
    Certificate is to be certified until May 31 15:28:38 2016 GMT (365 days)
    Sign the certificate? [y/n]:y
    
    1 out of 1 certificate requests certified, commit? [y/n]y
    Write out database with 1 new entries
    Data Base Updated

Check if the generated certificate is successfully created:

    ~$ openssl verify -CAfile CA.pem intermediate.pem 

The next step is to create the server's certificate. As always a key needs to be generated:

    ~$ openssl genrsa -aes256 -out server.key 2048

    Generating RSA private key, 2048 bit long modulus
    ..........................................................+++
    .......+++
    e is 65537 (0x10001)
    Enter pass phrase for server.key:
    Verifying - Enter pass phrase for server.key:

As always the key is encrypted with the `-aes256` option. We will remove this encryption and the password in a later step so it doesn't matter which password you use. We used `123456` which is a very insecure password but fast to type.

After that create a certificate signing request:

    ~$ openssl req -new -key server.key -out server.csr

    Enter pass phrase for server.key:
    You are about to be asked to enter information that will be incorporated
    into your certificate request.
    What you are about to enter is what is called a Distinguished Name or a DN.
    There are quite a few fields but you can leave some blank
    For some fields there will be a default value,
    If you enter '.', the field will be left blank.
    -----
    Country Name (2 letter code) [AU]:DE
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

    ~$ mv server.key server.key.orig
    ~$ openssl rsa -in server.key.orig -out server.key

    Enter pass phrase for server.key.orig:
    writing RSA key

This is the last time you have to enter the insecure password.

The next step is to self sign the certificate. If you pay a CA they do this step for you using their key.

This command signs the certificate:

    ~$ openssl ca -days 2492 -in server.csr -keyfile intermediate.key -out server.pem -cert intermediate.pem`

Now you can chain your certificates up:

    ~$ cat server.pem intermediate.pem myNewCA.pem > chain.pem

The server certificate has to be the first one after that the intermediate and the last one has to be the CA certificate.
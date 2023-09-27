# Deployment Guide

This guide will walk you through deploying QueryBooster on your server. Follow the steps below to set up and run QueryBooster.



## Running QueryBooster

#### Clone the project

Enter server and clone the project

```bash
ssh username@hostname
git clone https://github.com/ISG-ICS/QueryBooster.git
```



#### Requirements

Navigate to the QueryBooster directory and set up a Python virtual environment, activate it, and install the required packages.

```bash
cd QueryBooster
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```



#### Compile and Deploy QueryBooster Client

To compile and deploy the QueryBooster client, go to the client directory and run the following commands:

```bash
cd client/
npm i
npm run build
```



#### Run QueryBooster server locally

Now, navigate to the server directory and start the QueryBooster server using Gunicorn:

```bash
cd ../server
gunicorn -w 4 -b 0.0.0.0:8000 'wsgi:app'
```



You can access QueryBooster locally at `http://ip:8000`.



## Opening Firewall

To enable HTTP and HTTPS traffic, make sure ports 80 and 443 are accessible by modifying your firewall rules. For CentOS, use the following commands:

```bash
sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
sudo firewall-cmd --zone=public --add-port=443/tcp --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-all
```



## Implementing querybooster.service controlled by `systemctl` as system process

To ensure that QueryBooster starts automatically after server reboots or crashes, create a systemd service unit file.

```bash
sudo vi /etc/systemd/system/querybooster.service
```



Add the following content to the `querybooster.service` file:

```ini
[Unit]
Description=Gunicorn instance to serve Flask app
After=network.target

[Service]
User=waans11
Group=waans11
WorkingDirectory=/home/waans11/QueryBooster/server
Environment="PATH=/home/waans11/QueryBooster/venv/bin"
ExecStart=/bin/bash -c 'source /home/waans11/QueryBooster/venv/bin/activate; gunicorn -w 4 --bind 127.0.0.1:8000 wsgi:app'

[Install]
WantedBy=multi-user.target
```



Reload the systemd manager configuration and start the QueryBooster service:

```bash
systemctl daemon-reload
sudo systemctl start querybooster
sudo systemctl enable querybooster
sudo systemctl status querybooster
```

The `sudo systemctl enable querybooster` command ensures that QueryBooster starts automatically on system boot.

The command `sudo systemctl status querybooster` will show if querybooster is active:

![img](https://i.postimg.cc/cLKyYYrg/Screenshot-2023-09-27-at-1-35-04-PM.png)



 ## Enable HTTPS

### Generate Key and CSR Files

Generate a key file (`server.key`) and a Certificate Signing Request (CSR) file (`server.csr`). Make sure to set a password for the key file.

*** Note: we will be needing the password when we set up Nginx so do NOT forget the password***

* Generate key file:

```bash
openssl genrsa -des3 -out server.key 2048
```

* Generate CSR file:

```bash
openssl req -new -key server.key -out server.csr
```


***

Here's the information that you'll need to create the CSR.

* Country Name (2 letter code) [XX]:US
* State or Province Name (full name) []:California
* Locality Name (eg, city) [Default City]:Irvine
* Organization Name (eg, company) [Default Company Ltd]:University of California, Irvine
* Organizational Unit Name (eg, section) []:Donald Bren School of Information and Computer Sciences
* Common Name (eg, your name or your server's hostname) []: <=== ENTER THE DOMAIN NAME OF THE SERVER (e.g., cloudberry.ics.uci.edu)
* Email Address []:[helpdesk@ics.uci.edu](mailto:helpdesk@ics.uci.edu)

Please enter the following 'extra' attributes to be sent with your certificate request

* A challenge password []:     <=== LEAVE BLANK
* An optional company name []: <=== LEAVE BLANK

***

### 2. Get a signed certificate from a CA (Certificate Authority).

Send `server.csr` to UCI HelpDesk([helpdesk@ics.uci.edu](mailto:helpdesk@ics.uci.edu)), `server.key` is not needed to be sent. They will generate a signed certificate file. There are multiple formats for that certificate file, please use PEM format (if multiple files are available, use the first link in the download email for the following example), and here we name it `server.crt`.

### 3. Put all certs-related files under nginx. ( `/etc/ssl/certs` ).

***Note 1: So far there are three files: `server.key`, `server.csr`, `server.crt`. Please note for the difference. You only need `server.csr` to obtain `server.crt`, and no longer needed it for following steps. For all following steps, you should be using `server.crt`***

**Note 2: if the files are located under `/etc/nginx/ssl/` there might be problems with `File access: permission denied` due to system security policy.**



## Setting up Nginx

Install Nginx based on your OS. For CentOS, use the following commands:

```  bash
sudo yum install epel-release
sudo yum update
sudo yum install nginx
```

for more information: https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/



### Create password file for server.key

If you have created a password for `server.key`. You need to create a file named `querybooster.pass` inside `/etc/ssl/certs/ `so that nginx can access the `server.py` file.

Use the command below and write down the password:

```bash
sudo vi /etc/ssl/certs/querybooster.pass
```



### Setting up Nginx configurations

The files we modify inside nginx are `/etc/nginx/nginx.conf` and `/etc/nginx/conf.d/query_booster.conf`

Modify `nginx.conf` to the following:

```nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

# Load dynamic modules. See /usr/share/doc/nginx/README.dynamic.
include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile            on;
    tcp_nopush          on;
    tcp_nodelay         on;
    keepalive_timeout   65;
    types_hash_max_size 4096;

    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;

    # Load modular configuration files from the /etc/nginx/conf.d directory.
    # See http://nginx.org/en/docs/ngx_core_module.html#include
    # for more information.
    include /etc/nginx/conf.d/*;

}
```



Create file `query_booster.conf`:

```bash
sudo vi /etc/nginx/conf.d/query_booster.conf
```

Add the following content to the `query_booster.conf` file:

```nginx
server {
    listen 80;
    listen 443 ssl;
    server_name querybooster.ics.uci.edu;

    ssl_certificate /etc/ssl/certs/querybooster_ics_uci_edu.pem;
    ssl_certificate_key /etc/ssl/certs/server.key;
    ssl_password_file /etc/ssl/certs/querybooster.pass;

    location / {
        proxy_pass http://127.0.0.1:8000/;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Prefix /;
    }
}
```



### Test Nginx

Test the Nginx configuration file for syntax errors:

```bash
sudo nginx -t
```

The output should look similar to this:

![img](https://i.postimg.cc/RFpnCRTF/Screenshot-2023-09-27-at-1-47-45-PM.png)

Otherwise, check `nginx.conf` and `query_booster.conf` for syntax errors.



### Reload and start Nginx

```bash
sudo nginx -s reload
sudo systemctl start nginx # or sudo systemctl restart nginx
```



Now, you can access QueryBooster through the domain `querybooster.ics.uci.edu` from the web server.
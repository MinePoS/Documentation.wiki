# SSL
The first thing we'll need to do is get an SSL cert. This is where Letsencrypt comes in, they provide free unlimited SSL certificates for all your domains, even wildcard certificates. We'll just be making a certificate for your MinePoS domain. Run these commands to generate the certificate:
```sh
systemctl stop nginx
letsencrypt certonly -d <domain>
systemctl stop nginx
```
Replace \<domain\> with your MinePoS domain. On the second command, if it's your first time using letsencrypt, you'll get prompted, asking for your email. This is so letsencrypt can notify you when you need to renew your ssl. You can renew all your letsencrypt certificates via:
```sh
letsencrypt renew
```

# Nginx
Once you've created the SSL certificates, setting up nginx is fairly straight forward. If you're on ubuntu, you'll want to place this file in /etc/nginx/sites-available (might be /etc/nginx/conf.d depending on setup), then symlink it to /etc/nginx/sites-enabled. If on centos, you only have to put the file in /etc/nginx/conf.d. You'll want to navigate to one of these folders (`cd <directory path>`), then run
```sh
nano minepos.conf
```
This will create a new file, in that file you'll want to paste (shift + insert) this
```nginx
server {
    listen <ip>:80;
    server_name <domain>;
    return 301 https://$server_name$request_uri;
}

server {
    listen <ip>:443 ssl http2;
    server_name <domain>;

    root /var/www/minepos/public;
    index index.php;

    access_log /var/log/nginx/minepos.app-access.log;
    error_log  /var/log/nginx/minepos.app-error.log error;

    # allow larger file uploads and longer script runtimes
    client_max_body_size 100m;
    client_body_timeout 120s;

    sendfile off;

    # SSL Configuration
    ssl_certificate       /etc/letsencrypt/live/<domain>/fullchain.pem;
    ssl_certificate_key   /etc/letsencrypt/live/<domain>/privkey.pem;
    ssl_session_cache shared:SSL:10m;
    ssl_protocols TLSv1.2;
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256';
    ssl_prefer_server_ciphers on;

    # See https://hstspreload.org/ before uncommenting the line below.
    # add_header Strict-Transport-Security "max-age=15768000; preload;";
    add_header X-Content-Type-Options nosniff;
    add_header X-Robots-Tag none;
    add_header Content-Security-Policy "frame-ancestors 'self'";
    add_header X-Frame-Options DENY;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        # the fastcgi_pass path needs to be changed accordingly when using CentOS
        fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param PHP_VALUE "upload_max_filesize = 100M \n post_max_size=100M";
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param HTTP_PROXY "";
        fastcgi_intercept_errors off;
        fastcgi_buffer_size 16k;
        fastcgi_buffers 4 16k;
        fastcgi_connect_timeout 300;
        fastcgi_send_timeout 300;
        fastcgi_read_timeout 300;
        include /etc/nginx/fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```
You'll want to replace any occurrence of \<domain\>, with your MinePoS domain, and replace \<ip\> with your server's ip. If you're unsure of your server's ip, run `dig +short myip.opendns.com @resolver1.opendns.com` and it'll echo your ip.

<details>
  <summary>If you put your file in /etc/nginx/sites-available, run this command</summary>
<pre>
<code.class="language-sh">ln -s /etc/nginx/sites-available/minepos.conf /etc/nginx/sites-enabled/minepos.conf</code>
</pre>
</details><br/>

Finally, you can restart nginx to load your nginx config.
```sh
service nginx restart
```

Once you've restarted nginx, you're done! MinePoS is installed, and you can login at https://\<domain\>/admin, with email: `admin@minepos.net`, and password: `password`. We suggest you change the password as soon as you login.
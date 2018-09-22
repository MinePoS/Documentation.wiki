# Dependencies
In order for MinePoS to function correctly, and to actually install the software, there are requirements you'll need to meet first. You'll need:
* MySQL/MariaDB
* PHP (cli, gd, mysql, pdo, mbstring, tokenizer, bcmath, xml, fpn, curl, zip)
* Nginx
* Curl
* Unzip
* Letsencrypt
* Composer

# Installing
To install the dependencies above, you'll first want to make sure you're logged in as root, or as a user with sudo permissions. Once you're in the server (refer to [our guide](https://github.com/MinePoS/Documentation/wiki/SSH) if you're unsure how to login), run these commands below.
```
apt -y install software-properties-common
add-apt-repository -y ppa:ondrej/php
apt update
apt -y install letsencrypt php7.2 php7.2-cli php7.2-gd php7.2-mysql php7.2-pdo php7.2-mbstring php7.2-tokenizer php7.2-bcmath php7.2-xml php7.2-fpm php7.2-curl php7.2-zip unzip nginx curl
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```

Once the dependencies are installed, you can move onto [installing the files](https://github.com/MinePoS/Documentation/wiki/installing-files).
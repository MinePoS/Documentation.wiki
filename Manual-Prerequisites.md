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
To install the dependencies above, you'll first want to make sure you're logged in as root. Once you're in the server (refer to [our guide](https://github.com/MinePoS/Documentation/wiki/SSH) if you're unsure how to login), run these commands below.
<details>
  <summary>Ubuntu Commands</summary>
  <pre>
<code.class="language-sh">apt -y install software-properties-common curl
LC_ALL=C.UTF-8 add-apt-repository -y ppa:ondrej/php
curl -sS https://downloads.mariadb.com/MariaDB/mariadb_repo_setup | sudo bash
apt update
apt -y install letsencrypt nginx php7.2 php7.2-cli php7.2-gd php7.2-mysql php7.2-pdo php7.2-mbstring php7.2-tokenizer php7.2-bcmath php7.2-xml php7.2-fpm php7.2-curl php7.2-zip unzip git mariadb-server
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer</code>
  </pre>
</details>
<details>
  <summary>CentOS Commands</summary>
  <pre>
<code.class="language-sh">yum -y install curl epel-release http://rpms.remirepo.net/enterprise/remi-release-7.rpm yum-utils
yum-config-manager --enable remi-php72
curl -sS https://downloads.mariadb.com/MariaDB/mariadb_repo_setup | sudo bash
yum -y update
yum -y install letsencrypt nginx php php-cli php-gd php-mysql php-pdo php-mbstring php-tokenizer php-bcmath php-xml php-fpm php-curl php-zip unzip git mariadb-server
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer</code>
  </pre>
</details><br/>

Once the dependencies are installed, you can move onto [installing the files](https://github.com/MinePoS/Documentation/wiki/installing-files).
# Downloading
First we'll create a directory and download the latest MinePoS files, which can be done by entering the below commands:
```bash
mkdir -p /var/www/minepos && cd /var/www/minepos
wget https://github.com/MinePoS/Backend/archive/v0.0.6.zip
```
You'll then want to unzip the files via:
```bash
unzip v0.0.6.zip && rm v0.0.6.zip
mv Backend-0.0.6/* . && rm -r Backend-0.0.6
```

# Configuring
Since you decided to install MinePoS manually, you'll also need to setup the configuration file manually. To do this, you'll first want to copy the default config:
```bash
cp example.env .env
```
Now for the fun part, configuring. If you're new to linux, I suggest you to use the nano editor, otherwise you can use whatever editor you're familiar with. The following commands will cater to nano however.
First, open up the config via:
```bash
nano .env
```
You use your arrow keys to navigate, and type like a normal text editor. To save, you press `control + o`, to exit, use `control + x`. In the config, you'll want to fill out **DB_HOST**, **DB_PORT**, **DB_DATABASE**, **DB_USERNAME**, and **DB_PASSWORD**. Then change **APP_URL** to the domain you wish to use for MinePoS, also make sure to use https.

# Installing
MinePoS will need to do some additional things before we can continue onto setting up nginx. We need to generate an app key, install composer dependencies, and populate the database. To do this, run these commands:
```bash
composer install
php artisan key:generate --force
php artisan migrate --seed
```
We'll then need to change some file permissions, which is done via this command:
```bash
chmod -R 755 storage/* bootstrap/cache public/*
```

We can then continue onto the [nginx setup](https://github.com/MinePoS/Documentation/wiki/Nginx-Setup).
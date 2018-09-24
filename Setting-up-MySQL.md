# Restarting MySQL
> **WARNING:** Only necessary if MySQL is freshly installed

In order to login, you'll first need to restart MySQL, otherwise you'll get socket errors. This can be done via the below command:
```sh
systemctl restart mysql
```

# Logging in
The first thing you'll want to do is login to the MySQL root account. On CentOS, by default there will be no password set for this account, so when you get prompted, don't enter anything and just press enter. On Ubuntu, you would of been prompted when installing MySQL to set a root password, enter this when prompted.

```sh
mysql -u root -p
```

> Remember, characters will not show up when typing a password, but they are being typed.

If the root password isn't set, and you wish to set it, you can do so via this command:
```sh
mysqladmin -u root password <new password>
```

# Creating DB & User
In order for MinePoS to use MySQL, you'll need to create a user and a database for it.
```sql
USE mysql;
CREATE USER 'minepos'@'127.0.0.1' IDENTIFIED BY 'password1234';
CREATE DATABASE minepos;
GRANT ALL PRIVILEGES ON minepos.* TO 'minepos'@'127.0.0.1' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```
> Remember to change the password on the second command to something secure!

These commands will create a user only accessible via localhost, with a password of your choice. Then will create a database, and grant all permissions to that database to the user you made. Make sure to save your password somewhere safe, along with this information:
```
host: 127.0.0.1
db: minepos
user: minepos
```

You can then move on to [installing the files](https://github.com/MinePoS/Documentation/wiki/installing-files).
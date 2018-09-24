# Running
Running the installer is simple, as installers should be. First make sure that you're logged in as root and that you have your MySQL host, db, username and password on hand, then run these commands:
```
wget https://gist.githubusercontent.com/PiggyPiglet/5ea463bd03b8f858b45e4ae74ecb0479/raw/5381e6a77844dab09e5c6fdb4df2966c738a8c91/minepos-installer.sh
bash minepos-installer.sh
```
> If on CentOS, replace `wget` with `curl -O`.

# Info
The installer has been tested on a clean CentOS 7 minimal install, and Ubuntu Server 16.04 install. It will install and setup MariaDB, LetsEncrypt, Nginx, and of course MinePoS.
# Setup
Before you're able to run the installer, you'll need to create a MySQL DB and User. If you're not sure how to do this, please consult our [guide]().

# Running
Running the installer is simple, as installers should be. First make sure that you're logged in as root and that you have your MySQL host, db, username and password on hand, then run these commands:
```
wget https://gist.githubusercontent.com/PiggyPiglet/5ea463bd03b8f858b45e4ae74ecb0479/raw/923d081ddbf5d03d3eef7a322454a4242f10fa79/minepos-ubuntu.sh
bash minepos-ubuntu.sh
```

# Info
The installer will install PHP 7.2 & setup nginx. It'll generate SSL certificates via letsencrypt, which are located at `/etc/letsencrypt/live/<domain>`.
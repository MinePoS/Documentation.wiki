# Setup
Before you're able to run the installer, you'll need to create a MySQL DB and User. If you're not sure how to do this, please consult our [guide]().

# Running
Running the installer is simple, as installers should be. First make sure that you're logged in as root, or using a user with sudo permissions.

For this installer to work, you'll need to install curl, which is super simple, simply run this command: `apt update && apt -y install curl`
After curl is installed, the installer is ready to use. Make sure you have your MySQL host, db, username and password on hand, then run this command:
```
curl -s https://gist.githubusercontent.com/PiggyPiglet/5ea463bd03b8f858b45e4ae74ecb0479/raw/923d081ddbf5d03d3eef7a322454a4242f10fa79/minepos-ubuntu.sh | bash
```

# Info
The installer will install PHP 7.2 & setup nginx. It'll generate SSL certificates via letsencrypt, which are located at `/etc/letsencrypt/live/<domain>`.
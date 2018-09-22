# Downloading
First we'll create a directory and download the latest MinePoS files, which can be done by entering the below commands:
```
mkdir -p /var/www/minepos && cd /var/www/minepos
wget https://github.com/MinePoS/Backend/archive/v0.0.6.zip
```
You'll then want to unzip the files via:
```
unzip v0.0.6.zip && rm v0.0.6.zip
mv Backend-0.0.6/* . && rm -r Backend-0.0.6
```

# Configuring
Since you decided to install MinePoS manually, you'll also need to setup the configuration file manually. To do this, you'll first want to 

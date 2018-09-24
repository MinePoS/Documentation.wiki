# SSH Tutorial
Secure Socket Shell, or SSH for short, is a protocol many use to interact with their servers remotely. SSH is needed to install MinePoS, since most web panels available cannot provide/setup the features MinePoS needs to run.

Before going ahead with any of the following, you'll need to retrieve your servers SSH login information. This could be in two places. First check the email you used to signup on the host you purchased your server from, this is where most hosts will send the login information. If it's not there, check your host's control panel. If you can't find the login in either of those places, contact your host's support. Once you've got the login, write it down somewhere safe.

If using linux/macOS, I suggest you skip to Other. You won't need to install powershell or git bash though. Use the terminal app on your computer.

### Client
If you choose to use a client, I personally suggest Bitvise, but there are other options such as PuTTY.

Bitvise is fairly straightfoward, you'll want to download the installer, and install the program like any other. Once installed, you'll be greeted with an interface similar to this one:
![Bitvise interface](https://i.imgur.com/jN7aknU.png "Bitvise interface")<br/>
The first thing you'll want to do is create a new profile. Upon clicking the button to create a new profile (located on the left sidebar of Bitvise), an explorer window will open, you'll then want to navigate to the folder you want your profile to save in.

After creating your profile, you'll need to fill out your host (ip), username, and port with the login you got earlier on. Once filled out, press the login button at the bottom of Bitvise. If the connection to the server was successful, it'll prompt you with a password box. You'll want to enter the password you wrote down earlier. After logging in, a command prompt should open. This is your server's CLI (Command-line interface), if you are unfamiliar with linux, we strongly suggest you do not enter anything unless we tell you to.

### Other
If you chose not to use a client, then you'll need to use either git bash, powershell, or any other command prompt with ssh support. This guide will be descriptive for git bash.

First you'll want to install [git bash](https://gitforwindows.org/) like any other program (if using powershell, it should already be installed on your computer). Once installed, open it and run `ssh user@ip -p port`, replacing user with the username you wrote down, ip with the ip you wrote down, and port with the port you wrote down. If your host didn't supply a port, use 22. You can then press enter, and you'll be asked to type in a password. After typing it out, press enter once more, and you'll be in.

### Extra
After you've logged into ssh for the first time, we suggest you secure your server. We provide an [extremely basic guide](https://github.com/MinePoS/Documentation/wiki/secure-server) that includes setting up ssh keys and disabling password authentication, but this is not enough to rely on. You'll want to do your own research.

**NOTE:** Some hosts will force you to change your password on first login, please note however, when typing your password out, no characters will appear on the screen, but you are typing.


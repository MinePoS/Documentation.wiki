# Info
Securing your server is something vital that should be done before any software is installed on the machine, and this guide will cover the most basic parts, which is setting up SSH keys and disabling password authentication. This guide will not include setting up firewalls, fail2ban, or anything similar. This guide is in no way a full security guide, and we strongly advise you to do your own research.

# Generating SSH Keys
### SSH Client
Most SSH Clients have a built in SSH key generator, this guide will cover Bitvise's SSH key generator.

First open Bitvise and open the profile we made in the previous guide, then click `Client key manager`, which is located under the *Authentication* box. Then click `Generate New` in the bottom right corner of the new window that opens. When clicking `Generate New`, another window will open. At

![SSH Key Window](https://i.imgur.com/UwFWd6s.png)

You can set a passphrase if you want, but I'm personally not a fan of them. Once you're happy with the settings there, click generate. As soon as you click generate, move your mouse around lots to ensure *random* generation of the key. This is the same with any windows SSH implementation, but may differ on other OS's.

![SSH Key Generator](https://i.imgur.com/PsZ7E1Q.png)

Once generated, click the ssh key in the Client Key Manager, then click export. Select `Export public key` and set the format to OpenSSH. Save it somewhere safe.
### Unix/Git Bash/Powershell
Generating SSH keys is extremely simple in a terminal, run this command to generate a key pair in your current directory, replacing filename with the key name:
```sh
ssh-keygen -t ecdsa -b 521 -f filename
```
This will generate two files, `filename` and `filename.pub`, make sure to save these files somewhere safe, as they'll be the only way of getting into your server soon.

# Server Setup
Now it's time to setup SSH keys on the server. First login to the server via SSH, then run
```sh
cd ~/.ssh/
nano authorized_keys2
```
You'll then need to retrieve the public key, which will be a file ending in .pub. You either exported it from your SSH client, or saved it somewhere when generating your SSH key via ssh-keygen. Open this file with a text editor and copy it's contents. If there are already keys in the authorized_keys2 file, paste your public key onto a new line. Once pasted, press `control + x`, press `y`, then enter.

This will allow you to login to the server with your private key, but we're not quite done yet. While you can now use your SSH key, we still need to enforce it, by disabling password authentication. To do this, run
```sh
nano /etc/ssh/sshd_config
```
Use the arrow keys to scroll downwards, and locate the the `PasswordAuthentication` option. If it's commented (has a `#` infront of it), uncomment it by removing the `#`. Then disable it by setting it's value to no, end result should look like this:
```
PasswordAuthentication no
```
You can then exit out of the file by pressing `control + x`, typing `y`, then hitting enter. You'll then want to restart the ssh/sshd service:
```sh
sytemctl restart ssh
sytemctl restart sshd
```

# Logging in
Now that you've disabled password authentication and setup your SSH keys, you're probably wanting to know how to actually use it. On Bitvise, when clicking login, instead of prompting, it'll ask you to pick an SSH key from a dropdown. Pick the SSH key that you made earlier. For cli however, use
```sh
ssh user@ip -i <private key path>
```
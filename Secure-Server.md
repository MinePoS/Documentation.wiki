# Info
Securing your server is something vital that should be done before any software is installed on the machine, and this guide will cover the most basic parts, which is setting up SSH keys and disabling password authentication. This guide will not include setting up firewalls, fail2ban, or anything similar. This guide is in no way a full security guide, and we strongly advise you to do your own research.

# Generating SSH Keys
### SSH Client
Most SSH Clients have a built in SSH key generator, this guide will cover Bitvise's SSH key generator.

First open Bitvise and open the profile we made in the previous guide, then click `Client key manager`, which is located under the *Authentication* box.

![SSH Key Window](https://i.imgur.com/UwFWd6s.png)


### Unix/Git Bash/Powershell
Generating SSH keys is extremely simple in a terminal, run this command to generate a key pair in your current directory, replacing filename with the key name:
```sh
ssh-keygen -t ecdsa -b 521 -f filename
```
This will generate two files, `filename` and `filename.pub`, make sure to save these files somewhere safe, as they'll be the only way of getting into your server soon.

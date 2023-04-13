## Digital Ocean
* Configured as DNS
### SSH
* ssh keys for each user are located in ~/.ssh/authorized_keys
* Digital Ocean can add ssh keys when Droplet is created, but after creation they need to be added manually
> sudo nano ~/.ssh/authorized_keys

* To generate ssh keys on OSX:
> ssh-keygen

   * enter .ssh/cert_name when prompted for cert name- stored in user root if not specify .ssh folder (zsh on Big Sur)
* may need to add cert
> sh-add ~/.ssh/cert_name

* to get public key:
> cat ~/.ssh/cert_name
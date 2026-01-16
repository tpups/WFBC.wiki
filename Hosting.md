# Digital Ocean
* Configured as DNS
## SSH
* `ssh josh@64.227.100.84`
### Windows Keys
* Location: C:\Users\Josh\\.ssh
* Generate key pair: `ssh-keygen`
   * Hit enter to use default key location (C:\Users\Josh\\.ssh\id_rsa)
   * Use passphrase stored in LastPass (optional).
   * Copy public key from id_rsa.pub.
### OSX Keys
* To generate ssh keys on OSX:
   * `ssh-keygen`
   * enter `.ssh/cert_name` when prompted for cert name- stored in user root if not specify .ssh folder (zsh on Big Sur)
* may need to add cert
   * 'sh-add ~/.ssh/cert_name'
* to get public key:
   * 'cat ~/.ssh/cert_name'
### ubuntu Droplet
* 2GB memory 25GB disk
* ssh keys for each user are located in ~/.ssh/authorized_keys
* Digital Ocean can add ssh keys when Droplet is created, but after creation they need to be added manually
* `sudo nano ~/.ssh/authorized_keys`
   * Paste public key from id_rsa.pub.
* If trying to use a password, `PasswordAuthentication` must be enabled in /etc/ssh/sshd_config
   * `sudo nano /etc/ssh/sshd_config`
   * `sudo service ssh restart`
   * Password will be user pw stored in LastPass, not passphrase entered during ssh gen.
* 2GB swap file enabled
   * swappiness=10
   * Show RAM and Swap usage: 'free -h'

## Environment Variables
* stored in josh user root /wfbc
* stored in .env file
   * hidden but opens with `sudo nano .env`
* replaces variables in docker-compose.yml, then in turn appsettings.json in solution

## Docker
* View images: `docker images`
   * `docker image prune`: clean up old images
* `docker ps`: shows running containers
   * `docker ps -a`: shows all containers
### Update image
* `docker stop wfbc_web_1`
* `docker rm wfbc_web_1`
* `docker pull tpups/wfbc-page-api:latest`
* in /wfbc -> `docker compose up -d`
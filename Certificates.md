### Generate certificate for Okta
* Can use certbot on Digital Ocean server via ssh.
* Generate for "login.wfbc.page wfbc.page"
> sudo certbot certonly --manual --preferred-challenges dns
* CERT: sudo nano /etc/letsencrypt/live/login.wfbc.page/fullchain.pem (top part)
* KEY: sudo nano /etc/letsencrypt/live/login.wfbc.page/privkey.pem
* CHAIN: sudo nano /etc/letsencrypt/live/login.wfbc.page/chain.pem

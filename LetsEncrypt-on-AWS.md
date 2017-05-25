*###* Open AWS -> Givers window

sudo yum install python27-devel git  
sudo git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt

*#* Run letsEncrypt installer  
/opt/letsencrypt/letsencrypt-auto --debug

*#* Create config file with key & email details  
sudo echo "rsa-key-size = 4096" >> /etc/letsencrypt/config.ini  
sudo echo "email = venusiimc@gmail.com" >> /etc/letsencrypt/config.ini

*#* Generate certificate! (DOESN'T WORK)  
*#*/opt/letsencrypt/letsencrypt-auto certonly --webroot -w /var/app/current/app -d giversapp.org -d www.giversapp.org --config #/etc/letsencrypt/config.ini --agree-tos

*###* use Certbot (**WORKS, needs code changes**)  
/opt/letsencrypt/certbot-auto certonly --manual  
---> https://github.com/venusCh/best-of-life/commit/5448d2ede48dc794ad6710dad636e62f1f71fc87

*#* Renew command for Crontab (DOESN'T WORK)
*#* /opt/letsencrypt/letsencrypt-auto renew --config /etc/letsencrypt/config.ini --agree-tos && apachectl graceful
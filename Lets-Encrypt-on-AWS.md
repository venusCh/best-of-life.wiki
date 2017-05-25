*###* Open AWS -> Givers window

sudo yum install python27-devel git  
sudo git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt

*#* Run letsEncrypt installer  
/opt/letsencrypt/letsencrypt-auto --debug

*#* Create config file with key & email details  
sudo echo "rsa-key-size = 4096" >> /etc/letsencrypt/config.ini  
sudo echo "email = venusiimc@gmail.com" >> /etc/letsencrypt/config.ini

*#* Generate certificate!  
/opt/letsencrypt/letsencrypt-auto certonly --webroot -w /var/app/current/app -d giversapp.org -d www.giversapp.org --config /etc/letsencrypt/config.ini --agree-tos
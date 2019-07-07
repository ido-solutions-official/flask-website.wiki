Linux system
```
sudo apt-get update
sudo apt-get upgrade
```

install uWSGI

`sudo apt-get install uwsgi uwsgi-plugin-python`

create socket
```
cd /tmp/
touch mysite.sock
sudo chown www-data mysite.sock
```
write ngnix config
cd /etc/nginx/sites-available
sudo rm default
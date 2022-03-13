This installation guide is made with Debian 11 in mind, this is the only supported distribution and version currently. This guide assumes you are using a bare bones instance of Debian 11 (no packages selected during installation, not even standard system utilities).

```bash
# Add "add-apt-repository" command
apt install -y software-properties-common curl apt-transport-https ca-certificates gnupg

# Add repository for PHP
curl https://packages.sury.org/php/apt.gpg -o /etc/apt/trusted.gpg.d/php.gpg
echo "deb https://packages.sury.org/php/ bullseye main" | tee /etc/apt/sources.list.d/php.list

# Update repositories list
apt update

# Install Dependencies
apt install -y php8.1 php8.1-{mysql,mbstring,dom,fpm} mariadb-server nginx git redis-server

# Clone repository
cd /var/www
git clone -b dev https://github.com/JordanPlayz158/PTD1-Server

# Setup MySQL database and user
sudo mysql -u root -p # Just hit enter at password prompt (leave password empty)
USE mysql;
CREATE DATABASE ptd1;
CREATE USER 'ptd1'@'127.0.0.1' IDENTIFIED BY 'putYourPasswordHere';
GRANT ALL PRIVILEGES ON ptd1.* TO 'ptd1'@'127.0.0.1';
FLUSH PRIVILEGES;
exit

# Configure config.php
# Fill in all relevant information
# For timezone, refer to https://www.php.net/manual/en/timezones.php
# Pass can be whatever you want, I recommend a randomly generated 64 character password (This is used for accessing logging and admin interface (Once it's made))

# MySQL
#   hostname is 127.0.0.1
#   username is ptd1
#   password is {thePasswordYouSet}
#   db is ptd1

# Redis is fine although it is advisable to make redis password protected (if you do decide to do that then enter the password in the pass field under redis.

# Mail (this is not important on a private instance but definitely recommend on a public instance)
# All information for Mail will be given to you by your mail provider you choose to use.
nano PTD1-Server/config.php

# Copy nginx config and modify as needed
curl https://raw.githubusercontent.com/JordanPlayz158/PTD1-Server/dev/nginx.conf -o /etc/nginx/sites-available/default

# Restart nginx
systemctl restart nginx

# Enable all services used by PTD1 to be started now and will auto-start at boot
systemctl enable --now php8.1-fpm mariadb nginx redis-server
```
(Thanks to Pterodactyl Install documentation for most of the start of the instructions)

You now should be able to see your server at your local ip (`127.0.0.1`, `localhost`, or your private ip).
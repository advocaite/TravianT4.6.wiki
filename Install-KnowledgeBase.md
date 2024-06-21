# 1. Installation Inructruction

ubuntu 22.04

1. make new user in root
`adduser travian`
2. add a new configuration file to the /etc/sudoers.d/ folder. Create a new file located here:

`/etc/sudoers.d/travian-user`

3. Add the following content:

`{username} ALL=(ALL) NOPASSWD:ALL`

To test that the settings have been applied, connect to your server via SSH using the passwordless sudo user and run the following command:

`sudo -i`

If the settings are correct, you should be switched to the root user without having to provide a password.

# install nginx mysql server LEMP stack 
`google this sucure mysql as well while your at it.`

# Installing php 7.3

the script uses php we will need to install older version of php in latest ubuntu its not in repo so u have to add new one like this
Install a few dependencies required by this tutorial with the below-mentioned command:
`sudo apt install software-properties-common ca-certificates lsb-release apt-transport-https `

Add the Ondrej PPA to your system, which contains all versions of PHP packages for Ubuntu systems.
`LC_ALL=C.UTF-8 sudo add-apt-repository ppa:ondrej/php `

Now, update the Apt package manager cache.
`sudo apt update `

then install php
`sudo apt install php7.3 `

install some extenstions for php
`sudo apt install php7.3-mysql php7.3-mbstring php7.3-xml php7.3-curl php7.3-zip php7.3-gd php7.3-dev `

## Instal redis server and php extention

Server:
`https://www.cherryservers.com/blog/install-redis-ubuntu`

php extention
`sudo apt install php7.3-redis`

## install geoip-beta extention
`sudo apt-get -y install gcc make autoconf libc-dev pkg-config`

`sudo apt-get -y install libgeoip-dev`

`sudo pecl install geoip-beta.`

you will have to make sure to include exstention to php.ini
`"extension=geoip.so"`

## installing git and your first pull

git is already installed in ubuntu 22.04
this is how i did it.

`sudo mkdir travian`

`cd travian`

`sudo git init .`

`sudo git remote add -t \* -f origin https://github.com/advocaite/TravianT4.6.git`

`sudo git pull origin main`

`cd /`

`chown -R travian.travian travian`

We may copy or move directories later and edit files if need just be aware or how changes can affect git if you update files from main origin.

## mysql setup
you will need to decide on phpmyadmin but make sure you use php7.3
or you can do it via commands

create a new user and grant them all privleges this will be main user for script you update global config with information you recive.

import main.sql into table called main this file is very important for setting up servers in db.
you can do this for example: 

`mysql -u username -p database_name < /travian/main.sql`

# TODO NEED HELP 

seting up nginx to work correctly and point to correct sections
for instance, api,gpack,payment,voting. Almost finished.

The script uses ssl so you will need to set that up cloudflare, certbot,what ever. 
If u want to selfsign check this out
`https://gist.github.com/lon-io/443bbc7b1caa0b7c48bd3cfd0b89532a`

it also uses cloudflareSDK to setup subdomains for you when you install servers

setup a development server add pre setup file location and installed into db ;).
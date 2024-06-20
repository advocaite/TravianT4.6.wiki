# 1. Installation Inructruction

ubuntu 22.04

1. make new user in root
`adduser travian`
2. add a new configuration file to the /etc/sudoers.d/ folder. Create a new file located here:

`/etc/sudoers.d/{username}-user`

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
`sudo apt install php7.3-mysql php7.3-mbstring php7.3-xml php7.3-curl `

## Instal redis server and php extention

Server:
`https://www.cherryservers.com/blog/install-redis-ubuntu`

php extention
`sudo apt install php7.3-redis`

## install geoip-beta extention
`compelicated need to google more eassy way.`

git is already installed in ubuntu 22.04
make a fork and pull repo to anywhere you like remeber the paths for later to point to right section<subdomain>

import main.sql into table called main this file is very important for setting up servers in db.

# TODO NEED HELP 

seting up nginx to work correctly and point to correct sections
for instance, api,gpack,payment,voting.

The script uses ssl so you will need to set that up cloudflare, certbot,what ever. 
If u want to selfsign check this out
`[https://gist.github.com/lon-io/443bbc7b1caa0b7c48bd3cfd0b89532a](https://gist.github.com/lon-io/443bbc7b1caa0b7c48bd3cfd0b89532a)`

it also uses cloudflareSDK to setup subdomains for you when you install servers

setup a development server add pre setup file location and installed into db ;).
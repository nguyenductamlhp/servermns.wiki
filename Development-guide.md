# Requirements (proposal)
- OS: Ubuntu 18.04+
- PostgreSQL 11+

# Installation
## env
```
USER=$(whoami)

sudo apt-get update
sudo apt-get upgrade
sudo apt install python3 python3-pip python3-dev git
sudo apt-get install -y git postgresql nano virtualenv gcc libxml2-dev libxslt1-dev libevent-dev libsasl2-dev libldap2-dev libpq-dev libpng-dev libjpeg-dev node-less node-clean-css xfonts-75dpi xfonts-base wget xz-utils nodejs npm

cd ~
wget https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.4/wkhtmltox-0.12.4_linux-generic-amd64.tar.xz
tar xvf wkhtmltox-0.12.4_linux-generic-amd64.tar.xz
sudo mv wkhtmltox/bin/wkhtmlto* /usr/bin/
sudo ln -nfs /usr/bin/wkhtmltopdf /usr/local/bin/wkhtmltopdf

wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" |sudo tee  /etc/apt/sources.list.d/pgdg.list
sudo apt update
sudo apt -y install postgresql-12 postgresql-client-12

sudo su - postgres -c "createuser -s $USER" 2> /dev/null || true

```

## Clone code
Go to working directory
Ex:
```
cd ~/code/opensource
```
Clone code
```
git clone 
```
Go to code directory
```
cd servermns
```
Install `requirements.txt`
```
sudo pip3 install -r requirements.txt
```
Start odoo instance
```
python3 odoo/odoo-bin -c config/dev.conf -d db_name
```
Upgrade module

```
python3 odoo/odoo-bin -c config/dev.conf -d db_name -u module_name
```


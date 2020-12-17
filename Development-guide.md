# Requirements (proposal)
- OS: Ubuntu 18.04+
- PostgreSQL 11+

# Installation
## Libs
```
sudo apt install python3 python3-pip python3-dev vim
sudo apt install pew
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


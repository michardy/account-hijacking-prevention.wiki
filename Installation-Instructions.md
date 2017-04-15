# Installing the Required Packages

## Debian and Ubuntu
Simply run setup.sh

`bash setup.sh`

## Other Linux Distributions
1. Install python-virtualenv, mongodb, and nginx with your package manager (e.g. pacman or yum)
2. Setup virtualenv:
``` bash
virtualenv venv -p python3
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

# Configuring

## Nginx
TODO
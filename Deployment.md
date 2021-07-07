# Deploying Parature Ticket Search to a server

This details how to deploy the Parature Ticket Search app to a fresh Ubuntu 16.04 64-bit server instance. It assumes that you've already set up an AWS RDS PostgreSQL database instance and loaded data to it using the steps in [[Extract Transform Load Parature Data]], and that you have the following values saved from the database server setup:

1. `DB_HOST` - Hostname for the database server.
2. `DB_NAME` - Name of the database within the PostgreSQL server.
3. `DB_USER` - PostgreSQL username with read/write access to this database.
4. `DB_PASS` - Password to the above PostgreSQL user account.

For more details on how to set up the AWS RDS and EC2 instances, look at [[AWS Server Creation]].

## Install Prerequisites

Using the Ubuntu 16.04 64-bit AMI for the EC2 instance, it comes with the following packages (as of January 2, 2018):

* git (1:2.7.4-0ubuntu1.3)
* tmux (2.1-3build1)
* python3 (3.5.1-3)
* python3-dev (3.5.1-3)

We still need `pip` for Python 3, `virtualenv`, and `nginx` web server.

```bash
sudo apt-get update
sudo apt-get install python3-pip libpq-dev nginx
sudo -H pip3 install --upgrade pip
sudo -H pip3 install virtualenv
```

## Download app code and set up virtualenv

```bash
cd ~
git clone https://github.com/lovingawareness/parature-search.git parature_search
cd parature_search
virtualenv -p python3 venv && source venv/bin/activate
pip install -r requirements.txt
```

## Configure

### Set up database for use with Django

This `DB_HOST` should match the Endpoint name of the RDS instance created previously:

```bash
export DB_NAME=
export DB_USER=
export DB_PASS=
# This is the RDS Endpoint address
export DB_HOST=
# Run the Django database migrations
python manage.py migrate
# Create a superuser to access the Django admin site
python manage.py createsuperuser
```

Superuser details:

* Username: _Your name_
* Password: _Generate a strong password_
* Email address: _Your e-mail address_

### Create a secrets file containing PostgreSQL DB connection values

This `DB_HOST` should match the Endpoint name of the RDS instance created previously. Fill out these values before running these commands:

```bash
cat <<EOT > /home/ubuntu/parature_search/.secrets
DB_NAME=
DB_USER=
DB_PASS=
DB_HOST=
EOT
chmod 0600 /home/ubuntu/parature_search/.secrets
```

### Set up gunicorn to run this Python app, run as system service

```bash
sudo su - 
cat <<EOT > /etc/systemd/system/gunicorn.service
[Unit]
Description=gunicorn daemon for Parature Ticket Search Django app
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/home/ubuntu/parature_search
EnvironmentFile=/home/ubuntu/parature_search/.secrets
ExecStart=/home/ubuntu/parature_search/venv/bin/gunicorn --access-logfile - --workers 3 --bind unix:/home/ubuntu/parature_search/parature_search.sock mysite.wsgi:application

[Install]
WantedBy=multi-user.target
EOT
exit
# Start the service and make it run at system startup
sudo systemctl start gunicorn
sudo systemctl enable gunicorn
```

### Configure nginx to serve this application

```bash
sudo su -
cat <<EOT > /etc/nginx/sites-available/default
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        location = /favicon.ico { access_log off; log_not_found off; }

        location /static/ {
            root /home/ubuntu/parature_search/;
        }

        location / {
            include proxy_params;
            proxy_pass http://unix:/home/ubuntu/parature_search/parature_search.sock;
        }
}
EOT
exit
# Restart the nginx service
sudo systemctl restart nginx 
```

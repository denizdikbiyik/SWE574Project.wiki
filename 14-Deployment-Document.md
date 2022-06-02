After dockerization is done, a free tier server is created on AWS with Http and Https request allowing. The key file should be downloaded while creating the server. Then, the steps below should be followed:
* `chmod 400 <path_to_KeyPair_file>`
* `ssh -i <path_to_KeyPair_file> ec2-user@<public_IP_from_dashboard>`
* `yes`
* `sudo su`
* `yum update -y`
* `yum install httpd -y`
* `yum install git -y`
* `cd /var/www/html`
* `ssh-keygen -t rsa -C "your-email@gmail.com"`
* Enter
* Here create passphrase by typing it 2 times
* `ssh -i <path_to_KeyPair_file> ec2-user@<public_IP_from_dashboard>`
* `yes`
* `sudo su`
* `cat ~/.ssh/id_rsa.pub`
* Take the long key from here and add to your [Github Keys](https://github.com/settings/keys)
* `git clone [git@github.com](mailto:git@github.com):<your_git_user_name>/<repo_name>.git`
* `yes`
* Enter passphrase
* `yum install docker`
* `y`
* `service docker start`
* `sudo curl -L https://github.com/docker/compose/releases/download/1.29.2/docker-compose-`uname -s`-`uname -m` | sudo tee /usr/local/bin/docker-compose > /dev/null`
* `sudo chmod +x /usr/local/bin/docker-compose`
* `sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose`
* Go to the directory of docker-compose.yml file by `cd` command
* Then, go to the directory of settings.py file which is project folder CommUnitySocial by `cd` command
* `vi .env `
* i key down
* Change related lines as below:
* > Write server's public ip to the DJANGO_ALLOWED_HOSTS
* > Write db name to DB_NAME as communitysocial
* > Write DB_HOST as db
* > CORS_ALLOWED_ORIGINS=http://<publicip>/
* esc key down
* `:wq`
* Enter
* `cd ..`
* `docker-compose up -d --build`
* `docker-compose start db`
* `docker exec -it core_db bash`
* `psql -U postgres`
* `CREATE DATABASE communitysocial;`
* `\l`
* `\q`
* `exit`
* `docker-compose up -d --build`
* `docker-compose run web python manage.py migrate`
* `docker-compose run web python manage.py createsuperuser`
* `docker-compose up`
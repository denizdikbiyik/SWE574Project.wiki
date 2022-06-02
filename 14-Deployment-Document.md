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
* 

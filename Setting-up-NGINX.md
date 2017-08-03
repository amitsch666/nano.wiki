#### Install NGINX
`$ sudo apt-get update && sudo apt-get upgrade -y`
`$ sudo apt-get install nginx -y`

#### Check Status and Start NGINX
`$ sudo systemctl status nginx    # To check the status of nginx`
`$ sudo systemctl start nginx     # To start nginx`

#### Make Sure NGINX Will Run on Reboot
`$ sudo systemctl enable nginx`

#### Remove and Add default File to sites-available
`$ sudo rm /etc/nginx/sites-available/default`
`$ sudo vi /etc/nginx/sites-available/default`

#### Press " I" To Enter Edit Mode

#### Enter Following Block to the Newly-created default File
`server {`
  `listen 80;`
  `server_name your_domain.com;`
  `location / {`
    `proxy_pass http://private_ip_address:3000;`
    `proxy_hide_header X-Powered-By;`
    `add_header X-Powered-By Nano-1.0.0;`
    `charset UTF-8;`
    `proxy_http_version 1.1;`
    `proxy_set_header Upgrade $http_upgrade;`
    `proxy_set_header Connection 'upgrade';`
    `proxy_set_header Host $host;`
    `proxy_cache_bypass $http_upgrade;`
   `}`
`}`

#### Replace " your_domain.com" With AWS EC2 Domain Name

#### Replace " private_ip_address" With the Private IP of the EC2 Instance

#### Press Esc to Exit Edit Mode

#### Enter ":wq" To Save and Exit

#### Test NGINX Config
`$ sudo nginx -t`

#### Reload NGINX If Everything OK
`sudo /etc/init.d/nginx reload`
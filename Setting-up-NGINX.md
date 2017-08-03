## INSTALL NGINX
`$ sudo apt-get update && sudo apt-get upgrade -y`
`$ sudo apt-get install nginx -y`

## CHECK STATUS AND START NGINX
`$ sudo systemctl status nginx    # To check the status of nginx`
`$ sudo systemctl start nginx     # To start nginx`

## MAKE SURE NGINX WILL RUN ON REBOOT
`$ sudo systemctl enable nginx`

## REMOVE AND ADD DEFAULT FILE TO SITES-AVAILABLE
`$ sudo rm /etc/nginx/sites-available/default`
`$ sudo vi /etc/nginx/sites-available/default`

## PRESS "I" TO ENTER EDIT MODE

## ENTER FOLLOWING BLOCK TO THE NEWLY-CREATED DEFAULT FILE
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

## REPLACE "your_domain.com" WITH AWS EC2 DOMAIN NAME

## REPLACE "private_ip_address" WITH THE PRIVATE IP OF THE EC2 INSTANCE

## PRESS ESC TO EXIT EDIT MODE

## ENTER ":wq" TO SAVE AND EXIT

## TEST NGINX CONFIG
`$ sudo nginx -t`

## RELOAD NGINX IF EVERYTHING OK
`sudo /etc/init.d/nginx reload`
**1. Install NGINX**

`$ sudo apt-get update && sudo apt-get upgrade -y`

`$ sudo apt-get install nginx -y`

**2. Check status and start NGINX**

`$ sudo systemctl status nginx    # To check the status of nginx`

`$ sudo systemctl start nginx     # To start nginx`

**3. Enable NGINX to automatically run on startup**

`$ sudo systemctl enable nginx`

**4. Remove and add default file to sites-available**

`$ sudo rm /etc/nginx/sites-available/default`

`$ sudo vi /etc/nginx/sites-available/default`

**5. Press `i` to enter edit mode**

**6. Enter following block to the newly-created default file:**
```
server {
    listen 80;
    server_name your_domain.com;
    location / {
        proxy_pass http://private_ip_address:3000;
        proxy_hide_header X-Powered-By;
        add_header X-Powered-By "Project Nano 1.0.0";
        charset UTF-8;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
     }
     location ~* \.(?:ico|svg|woff|woff2|ttf|otf|css|js|gif|jpe?g|png)$ {
        proxy_pass http://172.31.67.40:3000;
        expires 30d;
        add_header Pragma public;
        add_header Cache-Control "public";
     }
}
```

**7. Replace `your_domain.com` with the AWS EC2 domain name**

**8. Replace `private_ip_address` with the private IP of the EC2 instance**

**9. Press `Esc` to exit edit mode**

**10. Enter `:wq` to save and exit**

**11. Test NGINX config**

`$ sudo nginx -t`

**12. Reload NGINX if everything is OK**

`sudo /etc/init.d/nginx reload`
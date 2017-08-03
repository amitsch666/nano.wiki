**1. Install PM2 Globally**

`$ npm install pm2 -g`

**2. Start a NextJS App in Production**

`$ cd ~/your_project_directory && pm2 start npm --name "next" -- start`

where `your_project_directory` is name of the NextJS app directory.
***
### Other Useful PM2 Commands

**List All PM2 Processes**

`$ pm2 ls`

**Stop a Process From the PM2 List**

`$ pm2 stop app_name_or_id`

where `app_name_or_id` is the name or ID of the process as shown in the PM2 list; can also use `all` instead if all processes need to be stopped.

**Delete a Process From the PM2 List**

`$ pm2 delete app_name_or_id`

where `app_name_or_id` is the name or ID of the process as shown in the PM2 list; can also use `all` instead if all processes need to be deleted.
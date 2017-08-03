**1. Install PM2 globally**

`$ npm install pm2 -g`

**2. Start a NextJS app in production**

`$ cd ~/your_project_directory && pm2 start npm --name "next" -- start`

where `your_project_directory` is name of the NextJS app directory.
***
### Other Useful PM2 Commands

**List all PM2 processes**

`$ pm2 ls`

**Stop a process from the PM2 list**

`$ pm2 stop app_name_or_id`

where `app_name_or_id` is the name or ID of the process as shown in the PM2 list; can also use `all` instead if all processes need to be stopped.

**Delete a process from the PM2 list**

`$ pm2 delete app_name_or_id`

where `app_name_or_id` is the name or ID of the process as shown in the PM2 list; can also use `all` instead if all processes need to be deleted.
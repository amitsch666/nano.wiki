### Creating a Custom Shell Script

**1. Locate the `.bashrc` file and open it for editing**

`$ sudo vim ~/.bashrc`

**2. Press `i` to enter edit mode**

**3. Scroll down to the bottom**

**4. Enter the script**

**5. Press `Esc` to exit edit mode**

**5. Enter `:wq` to save and exit**

**6. Make the command shell recognize the script**

`$ source ~/.bashrc`
***
### Custom Scripts

**1. Custom git script**

*(Series of steps to commit and push project changes to a remote git repo)*
```
#Git script
function cgit(){
  clear
  cd ~/$1
  git add .
  git commit -m "$2"
  git push origin master
}
```
Run as `$ cgit $1 "$2"`, where `$1` is name of the project folder and `$2` is commit message.

**2. Custom Mongo daemon script**

*(Single-word command to fire up the MongoDB daemon)*
```
#Mongo daemon script

function cmongo(){
  clear
  sudo mongod --config /etc/mongod.conf
}
```

Run as `$ cmongo`.

**3. Custom build-and-deploy script**

*(Series of steps to build the project and start a PM2 instance on it)*
```
#PM2 script
function cdep(){
  pm2 delete $1
  clear
  cd ~/$1
  node hashify
  yarn build
  pm2 start npm --name "$1" -- start
}
```

Run as `$ cdep $1`, where `$1` is name of the project folder.

**4. Custom build-and-deploy script for Nano (dev mode)**

*(Series of steps to build the project and start a PM2 instance on it in dev mode)*
```
#start Nano in dev mode
function devstart(){
  pm2 delete all
  pm2 kill
  pm2 flush
  redis-server --daemonize yes
  cd ~/nano
  clear
  node hashify
  yarn build
  pm2 start npm --name "nano" -- start
}
```

Run as `$ devstart`.

**4. Custom stop script for Nano (dev mode)**

*(Series of steps to stop the above script)*
```
#stop Nano in dev mode
function devstop(){
  sudo /etc/init.d/redis-server stop
  pm2 delete all
  pm2 kill
  pm2 flush
  cd ~/nano
  clear
}
```

Run as `$ devstop`.
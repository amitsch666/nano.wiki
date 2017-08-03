### Creating a Custom Shell Script

**1. Locate the `.bashrc` file and open it for editing**

`$ sudo vim ~/.bashrc`

**2. Press `i` To Enter Edit Mode**

**3. Scroll Down to the Bottom**

**4. Enter the Script**

**5. Press `Esc` to Exit Edit Mode**

**5. Enter `:wq` To Save and Exit**

**6. Make the Command Shell Recognize the Script**

`$ source ~/.bashrc`
***
### Custom Scripts

**1. Custom Git Script**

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

**2. Custom Mongo Daemon Script**

*(Single-word command to fire up the MongoDB daemon)*
```
#Mongo daemon script

function cmongo(){
  clear
  sudo mongod --config /etc/mongod.conf
}
```

Run as `$ cmongo`.

**3. Custom Build-and-Deploy Script**

*(Series of steps to build the project and start a PM2 instance on it)*
```
#PM2 script
function cdep(){
  clear
  sed -i.bak "s/^\(CSS=\).*/CSS=$(date +%s | md5sum | cut -d' ' -f 1)/" ~/nano/.env
  cd ~/$1
  yarn build
  pm2 start npm --name "$1" -- start
}
```

Run as `$ cdep $1`, where `$1` is name of the project folder.
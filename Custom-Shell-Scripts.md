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

```
#Git script
function cgit(){
  cd ~/$1
  yarn build
  git add .
  git commit -m "$2"
  git push origin master
}
```

Run as `$ cgit $1 "$2"`, where `$1` is project folder name and `$2` is commit message.

**2. Custom Mongo Daemon Script**

```
#Mongo daemon script
function cmongo(){
  sudo mongod --config /etc/mongod.conf
}
```

Run as `$ cmongo`.

**3. Custom Build-and-Deploy Script**

```
#PM2 script
function cdep(){
  cd ~/$1
  yarn build
  pm2 start npm --name "$1" -- start
}
```

Run as `$ cdep $1`, where `$1` is the project folder name.
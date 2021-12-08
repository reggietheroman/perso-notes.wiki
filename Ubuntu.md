# Ubuntu

Ubuntu stuff

### Installing Deb packages
1. `sudo apt-get update` (just to be sure)
2. `sudo apt-get install /path/to/file -f`

### Installing tarball
1. extract the contents `tar xvzf PACKAGENAME.tar.gz`  
*x: extract, v: verbose, z: gzip, f:use file archive*  
2. cd into new dir
3. run the ff in the dir
```
$ ./configure
$ make
$ sudo make install
```

### Scripts
[Read](https://superuser.com/a/185185)

1. create a bin folder `mkdir $HOME/bin`
2. put your script in `$HOME/bin`
3. add the following line under `$HOME/.bashrc`
```
export PATH="$HOME/bin:$PATH"
```
**Sample script to start tmux with multiple windows**
```
#!/bin/sh
cd ~/your/projects/directory;
tmux new-session -d; #create a new session and detach any clients attached to the session
tmux split-pane -v; #split the pane vertically (ctrl+b ")
tmux split-pane -h; #split the pane horizontally (ctrl+b %)
tmux new-window; #new window (ctrl+b c)
tmux -2 attach-session -d; #attach to the session you just created and detach any clients attached to the session
```

### Dual booting Ubuntu
1. install the bootloader in the default disk
2. create partitions for root (/), swap and for home?

### Turning on fractional scaling on ubuntu 19
**Without dconf editor**
1. For X-org  
`gsettings set org.gnome.mutter experimental-features "['x11-randr-fractional-scaling']"`
2. For Wayland  
`gsettings set org.gnome.mutter experimental-features "['scale-monitor-framebuffer']"`

*After running these commands if you do not notice any changes, restart your machine*

*If you want to remove fractional scaling, use `gsettings reset org.gnome.mutter experimental-features`*

**With dconf editor**
1. Launch dconf editor and navigate to `org -> gnome -> mutter`
2. Turn off ‘Use default value‘
3. Set Custom value to `['x11-randr-fractional-scaling']` for Xorg
4. For wayland, set the value to `['scale-monitor-framebuffer]`

### Installing Nodejs and NPM
_Just install nvm instead_  
~~1. Add the PPA~~  
~~`curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -`~~  
~~2. Install~~  
~~```sudo apt-get install -y nodejs```~~  

~~*If you get errors using `npm install -g ... ` try to solve it using `sudo chown -R $(whoami) ~/.npm`*~~

### Add scroll for logitech marble mouse in ubuntu
([source](https://help.ubuntu.com/community/Logitech_Marblemouse_USB))
1. Locate the existing xorg.conf.d directory:  locate xorg.conf.d | grep d$ 
2. In Ubuntu 18.04, it is located in /usr/share/X11/
3. Edit 40-libinput.conf in that directory. (Note: Do not create your own xorg.conf.d directory as it can disable your keyboard and freeze X.)
4. Add a new InputClass section of 40-libinput.conf using one of the example configurations below.
5. Logout and restart X, or reboot.
6. If editing 40-libinput.conf does not work, edit /etc/X11/xorg.conf instead. The remainder of this section refers to this as the X Configuration File.
7. Tip: Upgrading from 18.10 to 19.04 the modified 40-libinput.conf was overwritten back to the distribution version. A solution is to create a new 39-libinput.conf with only the contents of this section. An extra precaution is to create a new directory /opt/etc and put the file there, then symlink it to the original. For my system, that was sudo ln -s /etc/x11/39-libinput.conf /usr/share/X11/xorg.conf.d/39-libinput.conf

```
Section "InputClass"  
        Identifier  "Marble Mouse"  
        MatchProduct "Logitech USB Trackball"  
        Driver "libinput"  
        Option "ScrollMethod" "button"  
        Option "ScrollButton" "9"  
EndSection
```

### DU for disk usage
```
sudo du -h -d 1 | sort -h # -h human readable, -d max depth = 1, -h sort by human readable
```

```
sudo du -h -s * | sort -h # -s summarize
```

### SSH
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
_copy key_
```
xclip -sel clip < ~/.ssh/id_rsa.pub
```
or
```
ssh-copy-id username@remote_host
```

### Rabbitmq and erlang installation
[erlang](https://computingforgeeks.com/how-to-install-latest-erlang-on-ubuntu-linux/) 
  
[rabbitmq](https://computingforgeeks.com/how-to-install-latest-rabbitmq-server-on-ubuntu-linux/)

### SCP from local to server

scp -i ~/.ssh/id_rsa.pub FILENAME USER@SERVER:/home/USER/FILENAME


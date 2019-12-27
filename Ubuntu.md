# Ubuntu

Ubuntu stuff

### Installing Deb packages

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
1. Add the PPA  
`curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -`
2. Install  
```sudo apt-get install -y nodejs```

*If you get errors using `npm install -g ... ` try to solve it using `sudo chown -R $(whoami) ~/.npm`*
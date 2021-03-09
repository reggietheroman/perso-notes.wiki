# PHP
**Check Version**  
`php --version`

### 7.3
**PPA**
PHP7.3 can be found at `ondrej/php`. This ppa can be added via
```
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
```

or on Ubuntu 18.04 these can be added to your system resources
```
deb http://ppa.launchpad.net/ondrej/php/ubuntu bionic main
deb-src http://ppa.launchpad.net/ondrej/php/ubuntu bionic main
```

**PHP extensions I needed when installing PHP7.3**
* php7.3-cli
* php7.3-fpm
* php7.3-gd
* php7.3-mbstring
* php7.3-curl
* php7.3-xml
* php7.3-zip

```
sudo apt-get install php7.3-cli php7.3-fpm php7.3-gd php7.3-mbstring php7.3curl php7.3-curl php7.3xml php7.3zip
```

**Other common PHP extensions**
* php7.3-pdo
* php7.3-mysql
* php7.3-bcmath
* php7.3-json

**Changes to 7.3/fpm/php.ini file**
```
upload_max_filesize = 32M // was 2M
post_max_size = 48M //was 8M
memory_limit = 256M //was -1 (unlimited)
max_execution_time = 600 //was 30
max_input_vars = 3000 //was 1000 and was also commented out
max_input_time = 1000 //was commented out
```
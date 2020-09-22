
## docker file
-------


```

version: "3.1"
services:

    mailhog:
      image: mailhog/mailhog:latest
      container_name: env-mailhog
      ports:
        - "8025:8025"

    redis:
      image: redis:alpine
      container_name: env-redis

    mysql:
      image: mysql:8.0
      container_name: env-mysql
      working_dir: /application
      volumes:
        - .:/application
        - /vm_data/jobeet-data:/var/lib/mysql
      environment:
        - MYSQL_ROOT_PASSWORD=root
        - MYSQL_DATABASE=test
        - MYSQL_USER=user
        - MYSQL_PASSWORD=user
      ports:
        - "3306:3306"

    webserver:
      image: nginx:alpine
      container_name: env-webserver
      working_dir: /application
      volumes:
          - .:/application
          - ./phpdocker/nginx/nginx.conf:/etc/nginx/conf.d/default.conf
      ports:
       - "8000:80"

    php-fpm:
      build: phpdocker/php-fpm
      container_name: env-php-fpm
      working_dir: /application
      volumes:
     
   - .:/application
        - ./phpdocker/php-fpm/php-ini-overrides.ini:/etc/php/7.4/fpm/conf.d/99-overrides.ini

    node:
      image: node:10.13.0
      container_name: env-node
      working_dir: /application
      volumes:
        - .:/application

```


##  php-fpm docker 環境

---------

>其中有xdebug的相关设定，<br>

> **xdebug.remote_host=192.168.44.1**

>[192.168.44.1]是Host(mac)地址，通过xdebug.remote_port=9003端口，获得xdebug信息


```
FROM phpdockerio/php74-fpm:latest
WORKDIR "/application"

# Fix debconf warnings upon build
ARG DEBIAN_FRONTEND=noninteractive

# Install selected extensions and other stuff
RUN apt-get update \
    && apt-get -y --no-install-recommends install  php-memcached php7.4-mysql php-redis php-xdebug php7.4-ldap php7.4-soap php-yaml php-zmq \
    && apt-get clean; rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/doc/*

#RUN touch /usr/local/etc/php/conf.d/xdebug.ini; \

RUN echo xdebug.remote_enable=1 >> /etc/php/7.4/fpm/conf.d/20-xdebug.ini; \
    echo xdebug.remote_autostart=1 >> /etc/php/7.4/fpm/conf.d/20-xdebug.ini; \
    echo xdebug.remote_connect_back=1 >> /etc/php/7.4/fpm/conf.d/20-xdebug.ini; \
    echo xdebug.remote_host=192.168.44.1 >> /etc/php/7.4/fpm/conf.d/20-xdebug.ini; \
    echo xdebug.remote_port=9003 >> /etc/php/7.4/fpm/conf.d/20-xdebug.ini; \
    echo xdebug.remote_log=/tmp/php5-xdebug.log >> /etc/php/7.4/fpm/conf.d/20-xdebug.ini;


# Install git
RUN apt-get update \
    && apt-get -y install git vim \
    && apt-get clean; rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/doc/*


#Install composer

RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
RUN php composer-setup.php --install-dir=/usr/local/bin --filename=composer;
RUN php -r "unlink('composer-setup.php');"



RUN echo alias ls=\'ls -F --color=never\' >>~/.bashrc; \
    echo alias ll=\'ls -alF --color=never\'  >>~/.bashrc; \
    echo alias la=\'ls -AF --color=never\' >>~/.bashrc; \
    echo alias l=\'ls -F --color=never\' >>~/.bashrc;

```
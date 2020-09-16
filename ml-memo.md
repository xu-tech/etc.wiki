
## notebook 


```
docker run -it --net=host --env="DISPLAY" --volume="$HOME/.Xauthority:/root/.Xauthority:rw" -v /opt/notebooks:/opt/notebooks  ml-alpha /bin/bash


docker run -it -p 8888:8888 -v /opt/notebooks:/opt/notebooks  ml-env /bin/bash
jupyter notebook --notebook-dir=/opt/notebooks --ip='0.0.0.0' --no-browser --allow-root
```


with gui

```
docker run -it -e DISPLAY=192.168.0.3:0  -v /Users/xu/local-docker/mini-data-set:/opt/notebooks   -v /tmp/.X11-unix:/tmp/.X11-unix ml-bash /bin/bash
```

## nginx

```
$ ssh ml
$ cd /home/vagrant/nginx
$ docker-compose up -d
```



## sphinx

shpinx direcory:
 /home/vagrant/sphinx





shpinx docker:
````
docker-compose run --rm sphinx sphinx-quickstart
docker-compose run --rm sphinx make html
````

ml machine:
sphinx-quickstart -q  -a xu -l zh_CN --sep -p ml-libs

`source/conf.py`

下記を追記

```python
extensions = [
    'nbsphinx',
    'sphinx.ext.mathjax',
]
exclude_patterns = ['_build', '**.ipynb_checkpoints']
```



## mercurial

docker:

````
 docker run -d -p 2022:22 -v /opt/repos:/var/lib/mercurial-server/repos eg_mercruial:sphinx
````

hg:

	$ hg log
	$ hg status
	$ hg add
	$ hg commit -m "comment"
	$ hg pull
	$ hg phsu
	$ hg summary --remote



## vm machine

	$ docker ps
	CONTAINER ID        IMAGE                 COMMAND                  CREATED             STATUS              PORTS                    NAMES
	6631cde6cb5a        eg_mercruial:sphinx   "/usr/sbin/sshd -D"      5 seconds ago       Up 4 seconds        0.0.0.0:2022->22/tcp     stoic_lalande
	d1e89ebf3e37        dev-env               "/bin/bash"              19 minutes ago      Up 19 minutes       0.0.0.0:8888->8888/tcp   cranky_pike
	16d1d3f4ddc9        nginx                 "/docker-entrypoint.…"   2 days ago          Up 17 minutes       0.0.0.0:8383->80/tcp     nginx_web_1



## browse

http://192.168.66.66:8383

http://192.168.66.66:8888



# 在Docke中运行GUI程序

整理一下要点

  - 在host上安装xwindow系统
  - 在virtualbox以及docker启动时匹配display及unix-socket信息

## 在host上安装xwindow系统（mac）

```
 $ brew cask install xquartz
 $ open -a Xquartz
 # 可能需要 ？
 $ xhost +
```

## 在virtualbox以及docker启动时匹配display及unix-socket信息

  都是确保X11通信相关的设定

  ### VM相关设定

* vagrant的Vagrantfile
   
   1.  允许ssh中转送X11

          config.ssh.forward_x11 = true

   2.   vm设定为gui模式
          在 【config.vm.provider "virtualbox" do |vb|】 中设定：
          vb.gui = true


*  在vm上安装XServer

       `sudo apt-get -y install xserver-xorg`

### docker启动时，配置相关环境

    `docker run -it --net=host --env="DISPLAY" --volume="$HOME/.Xauthority:/root/.Xauthority:rw" ... `


### 使用ssh时

   ssh -Y 或者 ssh -X 

>  -X   Enables X11 forwarding <br>
>  -Y  Enables trusted X11 forwarding

    


  




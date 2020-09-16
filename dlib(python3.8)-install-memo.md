
各种行不通，做个memo


```
 # python --version
    Python 3.8.2

 conda install dlib
 conda install dlib -c conda-forge
 conda install dlib -c menpo
 pip install dlib
 
 #以上各种无法install，由source安装

 
 #低版本cmake也无法使用（3.14？），删除
 apt-get remove cmake cmake-data
 
 pip install dlib
 
 #cmake依存库
 apt install openssl openssl-dev
 apt install mesa-common-dev libglu1-mesa-dev

 
 #download source
 wget https://github.com/Kitware/CMake/releases/download/v3.18.2/cmake-3.18.2.tar.gz 
 tar -xzvf cmake-3.18.2.tar.gz 

 cd cmake-3.18.2

 #install cmake
 ./bootstrap
 make -j$(nproc)
 make install

 #install dlib
 pip install dlib
 
 rm cmake-3.18.2.tar.gz 
 rm -rf cmake-3.18.2/

```

无聊的环境


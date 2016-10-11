以下离线环境目标机器为A，联线环境协助配置机器为B。

* B: 下载docker二进制程序安装包

  `curl -fsSLO https://get.daocloud.io/docker/builds/Linux/x86_64/docker-1.12.1.tgz`


* A: 安装docker
  
  `sudo tar --strip-components=1 -xvzf docker-1.12.1.tgz -C /usr/local/bin`


* B: 从服务器下载 dotnet 镜像
 
  `docker run -it microsoft/dotnet:latest`


* B: 将 dotnet 镜像另存为文件
  
  `docker save microsoft/dotnet > /dotnet.tar`


* A: 加载 dotnet 镜像文件
  
  `sudo docker load < dotnet.tar`


* A: 运行 dotnet 镜像，并加载本地保存Miner程序目录到镜像中

  `sudo docker run -it -v /home/onchain/Miner:/Miner microsoft/dotnet:latest`


* A: 通过 dotnet 开启记账结点，并开启 rpc 服务

  `dotnet Miner/Miner.dll /rpc`

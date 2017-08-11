# 教程：如何把网页版钱包备份导入到客户端

前小蚁网络钱包[app.antshares.org](app.antshares.org)将停止维护，除备份和收款外的其他功能将停止。此教程详解如何将已有网络钱包的私钥导出并导入客户端。

*注1：也有新的网络钱包供选择：https://neowallet.cn/。转用此钱包教程[见这里]()。*

*注2：此教程亦适用于导出https://neowallet.cn/的钱包*

------

1. ### 备份[app.antshares.org](app.antshares.org) 钱包的私钥

      (1) 打开谷歌Chrome/Windows Edge浏览器，登入你的[app.antshares.org](app.antshares.org)钱包。点击左边栏里的`收款`

      ![4](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/4.png)

      (2) 点击*收款地址*下面的`查看私钥`

      ![5](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/5.png)

      (3) 复制弹出的私钥。将其妥善存储。**注意任何拥有你私钥的人都可以登入你的钱包并交易。**

      ![6](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/6.png)

      *私钥备份完成后见 [2](#将你的私钥导入客户端)*

   ---

2. ### 将你的私钥导入客户端

   ### 2.1 安装PC客户端

   (1) [下载](https://github.com/neo-project/neo-gui/releases) NEO GUI(客户端). 

   (2) 解压文件，运行根目录里的`neo-gui.exe`

   (3) 等待同步完成([关于同步](http://docs.neo.org/zh-cn/node/gui.html))。用区块链浏览器可以查看最新的区块高度。可以[下载加速]()文件以加速同步。

   ![GUI1](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/GUI1.png)

   ### 2.2 创建钱包数据库

   使用客户端需要创建一个钱包数据库。

   (1) 点击 `钱包`，`创建钱包数据库...`。弹出`新钱包`窗口

   ![GUI2](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/GUI2.png)

   (2) 点击`浏览`，选择钱包文件的存储位置，然后点击`保存`

   ![GUI3](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/GUI3.png)

   ![GUI3](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/GUI4.png)

   (3)输入`密码`，`重复密码`，然后确认

   ![GUI5](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/GUI5.png)

   (4)数据库就创建成功了。创建过程会自动生成一个钱包地址。

   ![GUI3](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/GUI6.png)

   ### 2.3 导入私钥

   (1)在`账户`窗口里右键

   (2)选择`导入`,`导入WIF`. 弹出`导入私钥`窗口

   ![GUI7](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/GUI7.png)

   (3) 输入之前备份的私钥，点击`确定`。

   ![GUI8](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/GUI8.png)

   (4) 数据库里会多出一个地址，此地址应和原本的网页钱包地址相同。

   ![GUI9](https://raw.githubusercontent.com/merlin217/NEO/master/Asset_CN/GUI9.png)

   钱包已成功导入客户端数据库。下次运行客户端时，点击`钱包`, `打开钱包数据库`以恢复此数据库。







---

*Guide by [T.Mo](https://github.com/merlin217)*

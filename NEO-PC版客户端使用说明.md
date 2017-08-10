# 1概述
## 1.1简介
该版本客户端的适应系统有： win7 sp1 / win8 / win10，且使用前需先安装 .NET Framework 4.6.2 Runtime 。客户端无需安装，直接点击AntSharesUI.exe打开即可使用。
使用过程中，如遇到任何问题导致客户端无法正常使用，请保留好客户端目录下的error文件，并与我们技术人员联系来解决问题。谢谢配合。

## 1.2同步
客户端需同步完才可以使用，即客户端界面左下角两边数值相同且保持相近速度稳步增加。如下图所示:![a](http://onchainwiki.azurewebsites.net/images/7/70/A.png)

## 1.3名词解释
### 1.3.1钱包
用来存储NEO账户及账户中资产信息的文件，也就是客户端的钱包数据库文件，一般以.db3作为后缀名称。该文件非常重要，需要安全备份。
### 1.3.2账户
用户用于存储NEO区块链内资产的载体。  
账户信息包括：地址、私钥、公钥、类型。  
(1)地址：相当于银行账户或银行卡号，用于交易时接收资产。  
(2)类型：Antshares.Wallets.SignatureContract表示该地址由一个公钥组成，是一个1-of-1多重签名地址。  Antshares.Wallets.MultiSigContract表示该地址由多个公钥组成，是一个m-of-n的多重签名地址，该地址被用于智能合约当中。   
(3)私钥：一个256位的随机数，由用户保管且不对外公开，是用户账户使用权以及账户内资产所有权的证明。   
(4)公钥：每一个私钥都有一个与之相匹配的公钥（注：公钥、私钥信息右击地址，点击查看私钥可查看）
### 1.3.3资产
该账户所拥有的资产信息，资产信息包括：资产（NEO、NEO GAS、用户所创设的资产）、类型、余额、发行者。
### 1.3.4交易记录
与该账户有关的全部交易信息的记录。
### 1.3.5转账
向对方进行资产转移，若资产类型为Share，需双方签名确认，其他类型资产转账无需确认。
### 1.3.6交易
与对方进行资产交易，是一种线上的以物换物，需双方确认。
### 1.3.7签名
对信息进行签名，是对信息的一种确认。
用于交易、股权类资产分配及转账等需各方确认的场景。
### 1.3.8注册资产
在NEO区块链中创设一种新的用户发行资产。用户可以自己定义资产的类型、名称、总量等，并指定资产的管理员账户。创设资产需要消耗一定数量的NEO作为附加服务费，目前为10000 NEO（测试网手续费为主网的百分之一）。
### 1.3.9分发资产
在资产创设所设定的总量上限范围内，向发行人指定的地址中发放该资产。分发资产需要消耗一定数量的NEO GAS作为附加服务费，目前为500 NEO GAS（测试网手续费为主网的百分之一）。
### 1.3.10选举
想要成为NEO记账人的用户，需通过选举进行登记。通过抵押一定量的NEO GAS，获得候选记账人资格。目前记账人功能暂未开放，请等候通知。
### 1.3.11投票
NEO持有者对候选记账人进行投票，根据投票结果，确定记账人。目前记账人功能暂未开放，请等候通知。
### 1.3.12广播
将签名后的交易信息发送到全网，由各节点进行确认，完成交易。目前这一功能只出现在签名里。
### 1.3.13监视地址
导入对方的地址作为监视地址后，便可以看到该地址上的资产情况。

# 2钱包
## 2.1创建钱包数据库
(1)点击“钱包”->“创建钱包数据库”,弹出“新建钱包”页面，如下图所示：   
![b](http://onchainwiki.azurewebsites.net/images/5/57/B.png)   
(2)点击“浏览”，选定钱包文件存储位置，并设置好文件名称，然后点击保存。如下图所示：      
![c](http://onchainwiki.azurewebsites.net/images/e/ee/C.png)    
(3)输入“密码”与“重复密码”，并保存好自己的密码。如下图所示：    
![d](http://onchainwiki.azurewebsites.net/images/5/54/D.png)    
(4)点击“确定”后，钱包创建成功，此时钱包里会默认带有一个标准账户。需要注意的是，因找零机制的作用，转账后的剩余部分资产会默认转到第一个地址里，所以需备份好相应私钥与钱包。   

## 2.2打开钱包数据库
(1)每次重新打开客户端时，都需要点击“打开钱包数据库”来选择要打开的钱包。如图所示:       
![e](http://onchainwiki.azurewebsites.net/images/f/fa/E.png)        
(2)点击“浏览”选择钱包（一般会默认为上一次打开的钱包），输入密码，点击确定后进入钱包。    
需要注意的是，当钱包报错时，可以尝试选择在“修复模式”下打开钱包。

## 2.3修改密码
可用来修改钱包密码。如下图所示：      
![f](http://onchainwiki.azurewebsites.net/images/3/3d/F.png)     
修改密码后请记得重新备份钱包，因为之前备份的钱包密码未变。

## 2.4重建钱包索引
该选项用于恢复出现异常时客户端内有误的数据。目前高度较高，故重建钱包索引需要的时间较长，请耐心等待。

## 2.5还原账户
该选项用于还原该钱包文件内被不小心删掉的地址及其上的资产。需要注意的是，一般不建议在客户端内进行删除操作，以免资产丢失。

# 3交易
## 3.1转账
### 3.1.1代币类资产转账
(1)点击“交易”->“转账”->“+”,输入转账信息，如图所示:     
![g](http://onchainwiki.azurewebsites.net/images/f/f7/G.png)    
(2)点击确定，如图所示:     
![h](http://onchainwiki.azurewebsites.net/images/a/a2/H.png)       
(3)点击确定，如图所示:    
![i](http://onchainwiki.azurewebsites.net/images/6/69/I.png)      
### 3.1.2股权类资产转账
(1)点击“交易”->“交易”->“+”,输入转账信息，如图所示：     
![j](http://onchainwiki.azurewebsites.net/images/5/51/J.png)    
(2)点击确定，如图所示：     
![k](http://onchainwiki.azurewebsites.net/images/9/99/K.png)     
(3)点击确定，如图所示显示需要更多签名：     
![l](http://onchainwiki.azurewebsites.net/images/f/fe/L.png)      
(4)签名功能具体见3.3签名。   
### 3.1.3批量转账
该功能用于简化对同一资产向不同地址转账的操作，也可直接复制粘贴excel中的数据。如下图所示：      
![m](http://onchainwiki.azurewebsites.net/images/a/a3/M.png)     
数据格式为“地址+空格+转账金额”，如下图所示：     
![n](http://onchainwiki.azurewebsites.net/images/9/9e/N.png)     
需要注意的是，数据格式应严格按照上述标准，多余空格很可能导致转账失败。     
### 3.1.4备注
该功能用于将此次交易的备注信息记录到NEO区块链上，目前在[NEO区块链浏览器](https://www.antchain.xyz/)可以查到相应的备注信息。如下图所示：   
![o](http://onchainwiki.azurewebsites.net/images/0/09/O.png)     
备注信息格式目前无要求，如下图所示：      
![p](http://onchainwiki.azurewebsites.net/images/3/36/P.png)        
在浏览器上可以查到的备注如下图所示：       
![oo](http://onchainwiki.azurewebsites.net/images/9/9d/Oo.png)    

## 3.2交易
### 3.2.1发起交易
(1)交易需对方各自发起交易请求，确定将要发送给对方的资产详情。如下图所示：    
![q](http://onchainwiki.azurewebsites.net/images/d/d3/Q.png)     
(2)点击确定，生成交易请求。我们可以根据交易请求得知对方的发送详情，如下图所示：       
![r](http://onchainwiki.azurewebsites.net/images/f/f7/R.png)    
### 3.2.2合并交易
(1)关闭发起的交易请求窗口后，就会跳转到合并交易请求界面，如下图所示：     
![s](http://onchainwiki.azurewebsites.net/images/8/82/S.png)       
(2)将对方发过来的交易请求粘贴上去，点击验证，验证对方请求是否合法，若合法，可选择接收或拒绝。如下图所示：
![t](http://onchainwiki.azurewebsites.net/images/0/02/T.png)     
(3)若点击接受，则之后需要双方签名并广播。具体操作见3.3签名。

## 3.3签名
(1)将对方发来的需要签名的交易信息粘贴在输入框内，点击“签名”，生成输出数据，同时“广播”按钮显示出来，如下图所示：       
![u](http://onchainwiki.azurewebsites.net/images/0/02/U.png)      
(2)点击“广播”后，交易成功发送，等待确认后便可完成该笔交易。如下图所示：      
![v](http://onchainwiki.azurewebsites.net/images/8/83/V.png)     

# 4高级
## 4.1提取NEO GAS
NEO GAS伴随着每个新区块的生成而产生，会按照NEO的持股比例，记录在NEO地址上（资产余额中的括号里的数目即为待认领的GAS数目）。NEO持有人可以在任意时间进行发起一笔认领交易，将这些GAS认领到NEO的地址上。目前只有PC版客户端拥有提取GAS的功能。    
具体操作步骤为：    
(1)对地址内的所有NEO进行一次转账操作（可以直接转到目前地址），待认领的GAS才会结算一次，变得可提取（具体原理见白皮书）。      
(2)点击“高级”->“提取NEO GAS”->“全部提取”，提取完成。如下图所示：
![w](http://onchainwiki.azurewebsites.net/images/2/25/W.png)   

## 4.2申请证书
注意，该功能只可以生成一个证书申请文件，用户仍需去相关数字证书颁发机构申请证书。
点击“高级”->“申请证书”，然后填写证书申请向导。如下图所示：
![x](http://onchainwiki.azurewebsites.net/images/a/a5/X.png)         
最终会生成一个如下图所示的文件：  
![y](http://onchainwiki.azurewebsites.net/images/8/8a/Y.png)       
  
## 4.3注册资产
资产类型有两种，Token和Share。此处以Token为例，填写如下：
![z](http://onchainwiki.azurewebsites.net/images/f/fc/Z.png)     
需要注意的是，注册资产需花费大量手续费（主网10000 GAS，测试网100 GAS），请谨慎操作。
## 4.4分发资产
![a1](http://onchainwiki.azurewebsites.net/images/a/a8/A1.png)    
需要注意的是，分发资产需花费大量手续费（主网500 GAS，测试网5 GAS），请谨慎操作，可以选择一次性分发完毕。
## 4.5Deploy Contract
待补充

## 4.6Invoke Contract
待补充

## 4.7选举
该功能用于报名成为NEO区块链记账人候选人，如下图所示：
![b1](http://onchainwiki.azurewebsites.net/images/2/2b/B1.png)     
需要注意的是，选举需花费大量手续费（主网1000 GAS，测试网10 GAS），请谨慎操作。目前记账人权限暂未开放，请等候通知。  
## 4.8选项
暂无内容。

# 5帮助
## 5.1查看帮助
暂无内容。

## 5.2官网
点击后将会跳转到NEO官网。

## 5.3开发人员工具
待补充

## 5.4关于Antshares
NEO客户端的版本号。

#Antshares Blockchain Private Chain Deployment

A private Antshares Blockchain requires at least 4 servers to deploy with the same aforementioned system requirements. Each server corresponds to one bookkeeping node. The configuration is as the following:

+ server:
192.168.1.1  
192.168.1.2  
192.168.1.3  
192.168.1.4

+  Generate 4 wallets corresponding to 4 servers with the Antshares Client:

| Server  | Wallet File  |
| ------  | ---- |
| 192.168.1.1 | 1.db1 |
| 192.168.1.2 | 2.db1 |
| 192.168.1.3 | 3.db1 |
| 192.168.1.4 | 4.db1 |

Detailed Info. as follows:  

| 1.db3    |     |
| ------   |:----|
| **Address** | ATZrEyk9GohKinGVbpRAZoSK1ckKWYTQNV |
| **Private Key** | L2Rw1BvoGEDbzAkzVeq289Fkzccnm8YTKtVmts7SywAcxdZnwqZC |
| **Public Key** | 02e0a3e4d9b70af8b96e0ad6b43189bf1c191309e4c15b7ce6b0c7f35650c36ed2 |
  
| 2.db3    |     |
| ------   |:----|
| **Address** | AbW7LLZ5uzBjDUPC1Ef5EpQ3aHJRvdFrEf |
| **Private Key** | Kz4MNpnM5kA3BUr8ddvDb3YNy7qLeKzK1RxwdHJkJnteAn8fztn1 |
| **Public Key** | 02a0f6540a8a97332ba39d03abcc7f331f6959ee132172fe673ff57a2a83db7a1c |
  
| 3.db3    |     |
| ------   |:----|
| **Address** | AQED2Gsz47CFzKjgS9ZS6xcY5dZ3bDmjAV |
| **Private Key** | L21MTE9opL21aqjyspQdEp7xTuSf7djfugTJysNxL5or6WmS5vBP |
| **Public Key** | 025657e6dc48f99bc79125a14ca9218f3bc4ada8a83611ecde3ba2d77a2a4b9ba3 |  

| 4.db3    |     |
| ------   |:----|
| **Address** | ANbTZqQd1Harod4nsKtNb8ZWErqgPV1of1 |
| **Private Key** | L2bqrxNQeWzXjC83ALZU6ipsAAtwDUvD5MHGRJwwHfKtVpLmfJBR |
| **Public Key** | 03dc1d4b35a0d7a72b167cc650bc0c61ecbbf7a83595a956dd88369853cf8cd415 |

结构如下：
![image](https://www.antapp.tech/static/OnchainDNA_PrivateChain.jpg)

在 Windows Server或Linux 中部署小蚁私有链  

1. 将节点文件及钱包文件拷贝至4台服务器中，解压节点文件，找到配置文件protocol.json(...\AntSharesCore\AntSharesDaemon\protocol.json)
2. 更改magic值(Magic)
3. 更改后备记账人(StandbyMiners)
4. 更改种子节点IP信息(SeedList)
如下图：
![image](https://www.antapp.tech/static/protocol.jpg)
5. 运行命令开启节点（同时开启rpc服务）
`dotnet AntSharesDaemon.dll /rpc`
6. 在四台服务器中分别打开钱包  
 
| 服务器    |   命令  |
| ------    |:----|
| 192.168.1.1 | open wallet /home/antshares/wallets/1.db3 |
| 192.168.1.2 | open wallet /home/antshares/wallets/2.db3 |
| 192.168.1.3 | open wallet /home/antshares/wallets/3.db3 |
| 192.168.1.4 | open wallet /home/antshares/wallets/4.db3 |  

7.开启共识  
打开钱包后开启共识 `start consensus`

如果上述操作成功，那么此时4个节点便会开始共识过程，即开始挖矿，如下图：   
![image](https://www.antapp.tech/static/consensus.jpg)  

8.RPC服务测试  
如果私链搭建成功，那么区块高度会增加，可以通过RPC调用请求来得到当前区块链的高度信息，如图所示：
![image](https://www.antapp.tech/static/OnchainDNA_rpc.jpg)

示例
----

RPC调用请求当前私有链高度：

```
{"jsonrpc": "2.0", "method": "getblockcount", "params": [], "id": 5}
```

发送请求后，将会得到如下的响应：

```
{"jsonrpc": "2.0", "id": 5, "result": 490490}
```
说明私有链RPC服务正常。

###控制台使用方法
1. 控制台指令  
   `version` 显示当前软件的版本  
   `help` 帮助菜单  
   `clear` 清除屏幕  
   `exit` 退出程序
2. 钱包操作  
   `create wallet <path>` 创建钱包文件  
   `open wallet <path>` 打开钱包文件  
   `rebuild index` 重建钱包索引
   `list account` 列出钱包中的所有账户  
   `list address` 列出钱包中的所有合约地址
   `list asset` 列出钱包中的所有资产
3. 查看节点信息  
   `show state` 显示当前区块链同步状态
   `show node` 显示当前已连接的节点地址和端口  
   `show pool` 显示未处理交易
4. 高级指令
   `start consensus` 启动共识
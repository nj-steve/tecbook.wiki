
### 导入环境变量
* export FULLNODE_API_INFO=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJBbGxvdyI6WyJyZWFkIiwid3JpdGUiLCJzaWduIiwiYWRtaW4iXX0:/ip4/10.0.7.91/tcp/1234/http

* export MINER_API_INFO=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJBbGxvdyI6WyJyZWFkIiwid3JpdGUiLCJzaWduIiwiYWRtaW4iXX0:/ip4/10.0.7.71/tcp/2345/http

* export MARKETS_API_INFO=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJBbGxvdyI6WyJyZWFkIiwid3JpdGUiLCJzaWduIiwiYWRtaW4iXX0:/ip4/10.0.7.71/tcp/8787/http


## ### The mining/sealing/proving 节点配置

### step 1. 停止mining/sealing/proving节点
* 配置环境变量,这里我们使用备份目录为/backup
* lotus-miner stop
* export LOTUS_BACKUP_BASE_PATH=/backup


### step 2. subsystem区域主要把EnableMarkets改为false
* [Subsystems]
*   EnableMining = true
*   EnableSealing = true
*   EnableSectorStorage = true
*   EnableMarkets = false

### step 3. 注释掉  
* #[Libp2p]  
* #Endpoint for libp2p requests (public)  
* #ListenAddresses = ["/ip4/0.0.0.0/tcp/24001", "/ip6/::/tcp/24001"]

### step 4. 启动lotus-miner 并执行备份
* nohup lotus-miner run &
* lotus-miner backup /backup/backup.cbor
* cp ~/.lotusminer/dagstore /backup/ #If you have initialized the dagstore already built up   
* cp ~/.lotusminer/config.toml /backup/  

### step 5. 输出变量值，以供market节点使用
* echo APISEALER=`lotus-miner auth api-info --perm=admin`  
* echo APISECTORINDEX=`lotus-miner auth api-info --perm=admin`  
* lotus-miner auth api-info --perm=admin

### step 6. 将/backup文件夹拷贝至markets node 根目录下


## ### The market 节点配置

### step 1. 编辑 /backup/config.toml
*  [Subsystems]
* EnableMining = false  
* EnableSealing = false 
* EnableSectorStorage = false  
* EnableMarkets = true 
* SealerApiInfo = "eyXXXXXXXX:/ip4/192.168.0.XXX/tcp/2345/http"
* SectorIndexApiInfo = "eyXXXXXXXX:/ip4/192.168.0.XXX/tcp/2345/http"

### step 2. 导入环境变量
* 环境变量主要为APISEALER，APISECTORINDEX,MINER_API_INFO(这三个环境变量在1.step5中导出)
* 另外一个是FULLNODE_API_INFO，这个你可以在你的lotus daemon节点中执行这个命令来获取

* lotus auth api-info --perm admin  
* APISEALER，APISECTORINDEX用于markets节点接受到订单后，发送封装信息至lotus-miner.　1.11.2版本以后，可以在配置文件中配置这两项，保险起见，建议还是配置这两个环境变量
* MINER_API_INFO用于lotus-miner客户端与mining/sealing/proving交互
* FULLNODE_API_INFO用于链上交互
* 这是我的例子

* export FULLNODE_API_INFO=xxx:/ip4/192.168.0.105/tcp/1234/http
* export APISECTORINDEX=MINER_API_INFO=XXXX:/ip4/192.168.0.105/tcp/2345/http  
* export APISEALER=MINER_API_INFO=xxxx:/ip4/192.168.0.105/tcp/2345/http  
* export MINER_API_INFO=XXXX:/ip4/192.168.0.105/tcp/2345/http  

### step3. 初始化节点和修改配置
1. 执行初始化命令
lotus-miner --markets-repo=~/.lotusmarkets init service --type=markets \
                                                        --api-sealer=$APISEALER \
                                                        --api-sector-index=$APISECTORINDEX \
                                                        --config=/backup/config.toml \
                                                        /backup/backup.cbor
这一步骤主要是初始化markets节点，并不会直接运行　　

2. 恢复dag存储文件（可选项，如果你初始化了dagstore）
cp /backup/dagstore ~/.lotusmarkets/ #If you have initialized the dagstore

3. 编辑配置文件和导出环境变量
把对应的地址部分改为你当前主机的地址
*  ListenAddresses = ["/ip4/0.0.0.0/tcp/0", "/ip6/::/tcp/0"]  
*  AnnounceAddresses = []  
导出环境变量：
* export LOTUS_MINER_PATH=~/.lotusmarkets


### step 4.　启动节点
nohup lotus-miner run &

### step 5. 如何确认分离成功
执行以下两个命令

* lotus-miner info  
* lotus-miner storage-deals list  
如果没有任何报错，基本上可以确定是成功的 最后建议大家给自己的markets节点发起一笔存储订单测试，以确保分离后的各项功能是正常的


### step 6 导出环境变量和其它配置
如果你最终更改了你的接受订单的外网地址，请执行以下命令更新

* lotus-miner actor set-addrs <NEW_MULTIADDR>
获取markets节点的API连接信息

* lotus-miner --call-on-markets  auth api-info --perm admin
输出结果类似：

* MARKETS_API_INFO=eyJhXXX:/ip4/192.168.0.105/tcp/2345/http

请把这个变量导入到你的mining/sealing/proving节点中，不然你在执行lotus-miner info的命令时会遇到如下报错

ERROR: could not get API info for Markets: could not get api endpoint: API not running (no endpoint)

提示信息
当前部分配置项，需要子系统全部配置才能生效，为了保证配置的统一，在修改Miner配置的时侯，请确保所有子系统的配置是相同的，例：

[Addresses]  
    PreCommitControl = ["f00XX1"]  
    CommitControl = ["f00XX2"]  
    TerminateControl = []  
    DealPublishControl = ["f00XX3"] 
    DisableOwnerFallback = false  
    DisableWorkerFallback = false 
如果你配置了DealPublishControl，在所有子系统都要配置。

问题反馈与交流
已经创建了关于分离存储市场的讨论话题，可以在https://github.com/filecoin-project/community-china/discussions/149互相交流，解决分离子系统中遇到的问题

真实数据项目文档
以下是部分文档： Filplus文档地址：[链接](https://docs.filecoin.io/store/filecoin-plus/)　　 Estuary: [文档](https://docs.estuary.tech/), [网址](https://estuary.tech/) Filplus: [注册网址](https://plus.fil.org/)

## ### The market 节点配置
* [Subsystems]
*   EnableMining = false
*   EnableSealing = false
*   EnableSectorStorage = false
*   EnableMarkets = true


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



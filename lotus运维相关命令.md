## 运维命令
### 查看钱包地址
 ./lotus wallet list
miner账户提币到钱包
 ./lotus-miner actor withdraw 700
### 钱包转账
 ./lotus send --from=钱包地址 目标钱包地址 金额
### 换owner
*  ./lotus-miner actor set-owner --really-do-it 新地址 旧地址
*  ./lotus-miner actor set-owner --really-do-it 新地址 新地址
### 换worker
*  ./lotus-miner actor propose-change-worker --really-do-it 新地址
*  ./lotus-miner actor confirm-change-worker --really-do-it 新地址
### 换post钱包
 ./lotus-miner actor control set --really-do-it 地址
### 预设默认钱包地址
 ./lotus wallet set-default 地址
### 查看本地消息池
 ./lotus mpool pending --local
### 堵塞后增加金额疏通
 ./lotus mpool replace --gas-feecap=11166828735 --gas-premium=666666 f3tgwwxo6bpcdqts775wafte64jn6ydnsyrpwedthgf7b7ktbvzjblxp33nfytkv6zxm2yqmnfczx2ilxibbdq137802
 // --gas-feecap= 上链费用(一般给11位) --gas-premium=给矿工小费(不用太多) 钱包地址(对应"From"的钱包地址) "Nonce"值
### 重启lotus导致消息丢失
 ./lotus send --nonce=2396 --gas-feecap=31166828735 --gas-premium=666666 --gas-limit=95516221 f3rjqeslxvswwtydbd3kayqodwslzx7lkbkj5sd75s5w7czsadqz2vpkm5nj5zjqqqumhbhf5cswzd4ueggrea 0.1
 //--nonce= 丢失的数据nonce
### 销毁扇区
 ./lotus-shed sectors terminate --really-do-it 扇区名
### 错误扇区
 ./lotus-miner proving faults
### 扇区状态
 ./lotus-miner sectors status 扇区名
### 查看扇区状态日志
 ./lotus-miner sectors status --log 扇区名
### 改变扇区状态
 ./lotus-miner sectors update-state --really-do-it 107333 CommitFailed
### 扇区post窗口查看
 ./lotus-miner proving deadlines
### 查看worker的指定状态日志
*  grep phase2 worker.log
* //seal_commit_phase1 c1
*  //seal_commit_phase2 c2
*  //seal_pre_commit_phase1 p1
*  //seal_pre_commit_phase2 p2
### 同步高度状态
 ./lotus sync status
### 测试窗口
 ./lotus-miner tools try-post --deadline=窗口号
### 添加storage路径
 ./lotus-miner storage attach 目录
### 修改区块高度
 ./lotus chain sethead --epoch 383500
### 石榴同步
*  ./lotus net connect /dns4/bootstrap1.testnet.filfox.info/tcp/16666/p2p/12D3KooW9uSxsSh3qwAPxSwwRDVqTTPg8HTBthujVYFXy7Dizb6Q
*  ./lotus net connect /dns4/bootstrap2.testnet.filfox.info/tcp/16666/p2p/12D3KooWKths1fzziHsmeMdTdV7dgB9DzoeiGVSwcW2HCygztH9e
### lotus的导入导出
*  导出 ./lotus chain export --recent-stateroots=2000 --skip-old-msgs snapshot.car
*  导入 ./lotus daemon --import-snapshot /root/snapshot.car
### 钱包的导入导出
 导出：./lotus wallet export {钱包地址}
 生成私钥
导入：./lotus wallet import
 回车，填入私钥

* apt install zsh sshpass zssh -y
* wget https://gitee.com/mirrors/oh-my-zsh/raw/master/tools/install.sh
* sed -i "s/-ohmyzsh/ohmyzsh/-mirrors/oh-my-zsh/" install.sh
* sed -i "s/REMOTE:-https://github.com/REMOTE:-https://gitee.com/" install.sh
* bash install.sh

* 1.使用go1.11以上版本并开启go module机制
* export GOPROXY=https://goproxy.baidu.com/ ## 配置GOPROXY环境变量
*  2.使用go1.13以上版本
* go env -w GONOPROXY=**.baidu.com** ## 配置GONOPROXY环境变量,所有百度内代码,不走代理
*  go env -w GONOSUMDB=* ## 配置GONOSUMDB,暂不支持sumdb索引
*  go env -w GOPROXY=https://goproxy.baidu.com ## 配置GOPROXY,可以下载墙外代码

### 修改签名
 ./lotus wallet sign 钱包地址 浏览器签名号
确认是否正常跳过扇区
*  grep "Sealing restartSectors SkipSectorId" log/miner.log
* export GOPROXY=https://goproxy.io
*  export GO111MODULE=on
### worker重启后miner未发任务
*  grep "Manager WorkerSealingNum Before Set workerHost" log/miner.log
* ./lotus-miner sealing set-num --hostname=ipfspower-hostname --num=0
### 恢复扇区
*  export FIL_PROOFS_USE_GPU_TREE_BUILDER=1 && FIL_PROOFS_USE_GPU_COLUMN_BUILDER=1 && export RUST_LOG=Trace && export FIL_PROOFS_MAXIMIZE_CACHING=1
* nohup ./lotus-recover sealing --storage-dir=/lotus_data/sealing --miner-addr=节点号 --ticket-preimage=c3d97ded3551483480c6c84ddd9e6bbab1d7ad5b6cb114f074fe046f8c0db842 --sector-num=扇区号 >/lotus_data/sealing/a.log &
### 查看post日志是否正常
*  grep "generate_window_post" log/miner.sh
*  grep "Submitted window post" log/miner.sh
### 查看出块权
*  grep "mined new block" log/miner.sh
*  grep "mining block submit newly mined block successfully" log/miner
### 1.get deal info
lotus state get-deal 2486895

### 2.get miner info
lotus state miner-info f0***

### 3.do the retrieve
lotus client retrieve --provider f020** mAXASIBuJX1tt/ILVju/eAUZ9TlrotBg9/dMGe2Awb7SC5AgQ aaa

### 4.add to market balance
lotus wallet market add --from f3** --address f0** 20

### 5.set miner addrs
lotus-miner actor set-addrs /ip4/114.22.99.111/tcp/2002

### 6.set deal price
lotus-miner storage-deals set-ask --price 0 --verified-price 0 --min-piece-size 1MiB --max-piece-size 32GiB

### 7.get boost net listen
boostd --boost-repo=/root/boost net listen

### 8.get boost net id
boostd --boost-repo=/root/boost net id

### 9.set peer id
lotus-miner actor set-peer-id <PeerID> 

### 10.query ask miner info
lotus client query-ask f0***

### 11.start boost
boostd --vv --boost-repo=/root/boost run

### 12.get deal detail info locally
curl -X POST -H "Content-Type: application/json" -d '{"query":"query { deals(offset: 5, limit: 10) { deals { ID CreatedAt PieceCid } } }"}' http://localhost:8080/graphql/query | jq

### 13.检查是否支持http检索
boost provider retrieval-transports

### 14.获取boostapi
boostd auth api-info --perm=admin

### 15.启动boost http
booster-http run --api-boost=$BOOST_API_INFO --api-fullnode=$FULLNODE_API_INFO --api-storage=$MINER_API_INFO

### 16.http检索
curl https://foo.com/piece/bagaSomePieceCID -o download.piece








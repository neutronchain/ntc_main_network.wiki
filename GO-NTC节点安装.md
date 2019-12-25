Welcome to the ntc_main_network wiki!
Neutroncoin-NTC 中子链节点手册
步骤
1. 安装依赖
# apt update
# apt upgrade
# sudo apt-get install -y build-essential
# 安装 Go 1.7.0 版本 
2. 一键部署
# cd /usr/local/src/gntc_bin/
# cp ../build/bin/gntc ./bin/gntc
# ./backend.sh
4. 进入控制台
# cd /usr/local/src/gntc_bin/
# ./bin/gntc attach ./data/gntc.ipc
5. 查看节点信息（以太坊命令一直）
# admin.peers
# admin.addPeer()
6. 创建账号
# personal.newAccount()
# ****** ---- Enter new account password
# ****** ---- Confirm the new account password
7. 挖矿
# miner.start()
8. 查询账户
# ntc.getBalance(ntc.coinbase)
9. 解锁账户
# personal.unlockAccount(ntc.coinbase)
10. 转账
# ntc.sendTransaction({from: ntc.accounts[0], to: ntc.accounts[1], value: web3.toWei(1)})
11. 退出控制台
# exit
12. 查看log
# cd /usr/local/src/gntc_bin/
# tail -f gntc.log
13. 停止GNTC命令
# cd /usr/local/src/gntc_bin/
# ./stop.sh
备注
我们参考:
• Ethereum

Neutroncoin NTC neutron chain node manual

1. Installation dependency

# apt update
# apt upgrade
# sudo apt-get install -y build-essential
# Install go version 1.7.0

2. One click deployment

# cd /usr/local/src/gntc_bin/
# cp ../build/bin/gntc ./bin/gntc
# ./backend.sh

3. Enter the console

# cd /usr/local/src/gntc_bin/
# ./bin/gntc attach ./data/gntc.ipc
4. View node information (Ethereum command always)

# admin.peers
# admin.addPeer()
5. Create an account
# personal.newAccount()
# ****** ---- Enter new account password
# ****** ---- Confirm the new account password
6.Minner
# miner.start()
7.Query account
# ntc.getBalance(ntc.coinbase)

8. Unlock account
# personal.unlockAccount(ntc.coinbase)

9. transfers
# ntc.sendTransaction({from: ntc.accounts[0], to: ntc.accounts[1], value: web3.toWei(1)})

10. Exit the console

Exit

11. View log
# cd /usr/local/src/gntc_bin/
# tail -f gntc.log

12. Stop GNTC command

# cd /usr/local/src/gntc_bin/
./stop.sh









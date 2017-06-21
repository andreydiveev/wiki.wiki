Install ZCash wallet:

    sudo apt-get install apt-transport-https
    wget -qO - https://apt.z.cash/zcash.asc | sudo apt-key add -
    echo "deb [arch=amd64] https://apt.z.cash/ jessie main" | sudo tee /etc/apt/sources.list.d/zcash.list
    sudo apt-get update && sudo apt-get install zcash
    zcash-fetch-params
    mkdir ~/.zcash
    echo "rpcuser=zaibatsu" >> ~/.zcash/zcash.conf
    echo "mainnet=1" >> ~/.zcash/zcash.conf
    echo "addnode=mainnet.z.cash" >> ~/.zcash/zcash.conf
    zcashd


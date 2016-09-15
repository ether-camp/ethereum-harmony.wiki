## Connecting to private network

Supposing we need to connect Harmony to network named jungle.

### Add network specific genesis file
You must have genesis file **jungle.json**

### Add network specific config file
Create config file **jungle.conf** with content:

```
# Peer discovery is supposed to be disabled
peer.discovery.enabled = false

# List of nodes the peer should connect to
peer.active = [
    {
            ip = hostname1.com
            port = 30303
            nodeId = e437a4836b77ad9d777...234542e21b95aa8c3489
        }
    {
            ip = hostname2.com
            port = 30303
            nodeId = 4567a4836b77ad9d9ff...0d8542e21b95aa8c5e6c
        }
]

# Network id
peer.networkId = 777

# Network genesis file
# No need to change it because we will use -DgenesisFile
genesis = jungle.json

# Consensus algorithm 
blockchain.config.name = null
blockchain.config.class = "org.ethereum.config.blockchain.FrontierConfig"
```


Be sure to change options highlighted with bold to your network specific values 

If the private network is running with the Frontier consensus algorithm use the config as written above.  
For Homestead network use the class `org.ethereum.config.blockchain.HomesteadConfig`
If some algorithm constants or algorithms are different then the custom class (analogous to `org.ethereum.config.blockchain.FrontierConfig`) should be created.

### Running
Get sources via:
`git clone git@github.com:ether-camp/ethereum-harmony.git`
`cd ethereum-harmony`

System should have NodeJS and bower to be installed.
Install NodeJS https://nodejs.org/en/download/package-manager/
Install bower via     `npm install -g bower`
Run bower via         `bower install`


Launch Harmony with 
`gradlew bootRun -Dethereumj.conf.file=ABS_PATH_TO/jungle.conf -DgenesisFile=ABS_PATH_TO/jungle.json`

By default, Harmony will keep database at user home location at ~/ethereumj/database. To change that location need to run with: 
`-Ddatabase.dir="~/ethereumj/PATH_TO_DATABASE"`

### References
Full ethereumj config file sample with description: https://github.com/ethereum/ethereumj/blob/develop/ethereumj-core/src/main/resources/ethereumj.conf



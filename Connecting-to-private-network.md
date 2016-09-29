Supposing we need to connect Harmony to network named jungle.

### Add network specific genesis file
You must have genesis file let's call it: <b>jungle.json</b>
The file will contain all the information about the 
concrete blockchain genesis block, check the example
of genesis file for the live Ethereum network : [frontier.json]( https://gist.githubusercontent.com/romanman/2802605b617eedc2d94c65ed7776db90/raw/481991fa1970200c075afe447fb900fe5b24f69f/frontier.json)


### Add network specific config file
Create config file <b>jungle.conf</b> with content:

<pre>
# Peer discovery is supposed to be disabled
peer.discovery.enabled = false

# List of nodes the peer should connect to
peer.active = [
    {
            ip = <b>hostname1.com</b>
            port = <b>30303</b>
            nodeId = <b>e437a4836b77ad9d777...234542e21b95aa8c3489</b>
        }
    {
            ip = <b>hostname2.com</b>
            port = <b>30303</b>
            nodeId = <b>4567a4836b77ad9d9ff...0d8542e21b95aa8c5e6c</b>
        }
]

# Network id
peer.networkId = <b>777</b>

# Network genesis file
# No need to change it because we will use -DgenesisFile
genesis = jungle.json

# Consensus algorithm 
blockchain.config.name = null
blockchain.config.class = <b>"org.ethereum.config.blockchain.FrontierConfig"</b>
</pre>


Be sure to change options highlighted with **bold** to your network specific values 

If the private network is running with the Frontier consensus algorithm use the config as written above.  
For Homestead network use the class `org.ethereum.config.blockchain.HomesteadConfig`
If some algorithm constants or algorithms are different then the custom class (analogous to `org.ethereum.config.blockchain.FrontierConfig`) should be created.

### Running

1. Get sources via:

 `git clone git@github.com:ether-camp/ethereum-harmony.git`

 `cd ethereum-harmony`

1. System should have NodeJS to be installed https://nodejs.org/en/download/package-manager/

1. Install bower via     `npm install -g bower`

1. Run bower via         `bower install`


Launch Harmony with 
<pre>gradlew bootRun -Dethereumj.conf.file=<b>ABS_PATH_TO/jungle.conf</b> -DgenesisFile=<b>ABS_PATH_TO/jungle.json</b></pre>

By default, Harmony will keep database at user home location at ~/ethereumj/database. To change that location you need to run with: 
<pre>-Ddatabase.dir=<b>"~/ethereumj/PATH_TO_DATABASE"</b></pre>

Default ports are:
 - 30303 for peer. Use `-Dpeer.listen.port=33333` to change
 - 8080 for web interface and JSON RPC. Use `-Dserver.port=8888` to change

### References
Full ethereumj config file sample with description: https://github.com/ethereum/ethereumj/blob/develop/ethereumj-core/src/main/resources/ethereumj.conf



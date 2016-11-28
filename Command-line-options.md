## Network selection

| Environment        | Run      | ... |
| ------------- |:-------------|------------- |
| Live      | `gradlew bootRun` | Start server connecting to **Live** network |
| Ropsten      | `gradlew runRopsten` | Start server connecting to **Ropsten** network |
| Test      | `gradlew runTest`      | Start server connecting to **Test** network |
| Classic | `gradlew runClassic`      | Start server connecting to **Ethereum Classic** network |   
| Private | `gradlew runPrivate`      | Start server, no network connection, single miner running|    

## Available options

`-Dserver.port=8080` - change http port for web interface and JSON-RCP;

`-Dpeer.listen.port=30303` - change peer port for incoming connections;

`-Ddatabase.dir="ABS_PATH_TO/ethereumj/database"` - path to database;

`-Dethereumj.conf.file=ABS_PATH_TO/ethereum.conf` - path to ethereumj configuration file;

`-DgenesisFile=ABS_PATH_TO/genesis.json` - path to genesis file;

Any option from [ethereumj.conf](https://github.com/ethereum/ethereumj/blob/master/ethereumj-core/src/main/resources/ethereumj.conf) can be set from command line.
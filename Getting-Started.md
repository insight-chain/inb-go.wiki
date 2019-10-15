
## INB GO

Official golang implementation of the Insight Chain


## Building 

First, you need both a Go (version 1.10 or later) and a C compiler.

```shell
make ginb
```

or, to build the full suite of utilities:

```shell
make all
```


## Running

Going through all the possible command line flags is out of scope here ,
but we've enumerated a few common parameter combos to get you up to speed quickly
on how you can run your own `ginb` instance.

### Full node on the main INB network

By far the most common scenario is people wanting to simply interact with the INB
network: create accounts; transfer funds; Mortgage or release; deploy and interact with contracts. For this
particular use-case the user doesn't care about years-old historical data, so we can
fast-sync quickly to the current state of the network. To do so:

```shell
$ ginb console
```

### Full supernode on the main INB network



```json
{
    "config":{
        "chainId":95,
        "homesteadBlock":0,
        "eip155Block":0,
        "eip158Block":0,
        "byzantiumBlock":0,
        "vdpos":{
            "period":2,
            "signerPeriod":2,
            "signerBlocks":6,
            "maxSignersCount":21,
            "genesisTimestamp":1570673410,
            "signers":[
                "0x95f373ce7e92c0e7985dd12944d8ed1b723c8d72",
                "0x9553bc7c161136f0f08c98ba6f3f95849f152d87",
                "0x9556929be9c2bdcded7d584ffd48c65dcbb22c75",
                "0x9504ac0486b0fea4749b3a2f38225171edc95a8c",
                "0x95e78cf5497386fcafbc0dead27d28e839d41d1b",
                "0x9590b32da533b91ab340492b12541b47851cc609",
                "0x95445416137779d9bc29ecff8db42bd861581bd9",
                "0x95e9a8a9ef8585a93f0c80f83a634296e92069ea",
                "0x9577c971c06f5920d432dfda7b6ca3cc23539789",
                "0x9508ac98df738230b14110a7dee2a8ab730be704",
                "0x953c542cec85e3e54c73a26b8e34f9a69817bd6a",
                "0x9568ade80a088b39ef9da797c989b92ef81733de",
                "0x9556938c28aeb6bae0c647cc710d37940d70d255",
                "0x955ad7af8e7e3b301123579dd5913573e8f4a4b6",
                "0x95bc719649fa1a7dc86b71003c0e98b1205557e5",
                "0x95b29221d6d0379944cf550a51331e8aeb706516",
                "0x950502b1248318303e924749d050dbb5a52de01d",
                "0x95705e355439e317c7b3f2eea5b7db03167f27fb",
                "0x95e64721f19aa5df4b1f079d71a154aee834bc49",
                "0x95732462a5d0716766ce16609df5eb7c1d2c9e84",
                "0x95bc8272348dae44fde83966b4e5743ce0d2c888"
            ],
            "enodes":[
                {
                    "address":"0x95f373ce7e92c0e7985dd12944d8ed1b723c8d72",
                    "id":"7c3c278ff335c15493d2390880effe3ee11761e0fbf8757daa1a1aa9b31d508494485432d762863140ec5a7cb9473fd6b8718fc1eba7d1e0d1b65b1131015505",
                    "ip":"172.31.16.101",
                    "port":"30001",
                    "name":"ECommerce Node",
                    "nation":"SG",
                    "rewardAccount":"0x95d9eecef1c0ac48c33d13525cb3abe061d54173"
                },
                {
                    "address":"0x9553bc7c161136f0f08c98ba6f3f95849f152d87",
                    "id":"bb6ea2712f87335dad864a9bdb5f85d656e0282013919fc929d38966e4db6687a2890e401c11d2ab1676c0765c8033948e7443dac4589754197619bed9b7eabe",
                    "ip":"172.31.16.51",
                    "port":"30001",
                    "name":"Ads Node",
                    "nation":"SG",
                    "rewardAccount":"0x95e912c97a4236cf435f35818be95320e1c521c7"
                },
                {
                    "address":"0x9556929be9c2bdcded7d584ffd48c65dcbb22c75",
                    "id":"bf1339d97cb9211befa060437b7c228b92fbc0e60568ba463e122ef32f9cf1c586588199ad7785c976be33b6e67bb9081899403ceaa5477a42acb50d3897ce72",
                    "ip":"172.31.18.120",
                    "port":"30001",
                    "name":"Vote Node",
                    "nation":"SG",
                    "rewardAccount":"0x953d2976adc9998cf500351c77b0a68d883f95f0"
                },
                {
                    "address":"0x9504ac0486b0fea4749b3a2f38225171edc95a8c",
                    "id":"eddc7cfe62d78c9ad529cfd6d947e6fbf893a555de786d9d1cf1b5171bc1462db495c9f6c6a0e507c182e33bfb58421c996acd018945e72d5e9a0ce03a1e9072",
                    "ip":"172.31.31.186",
                    "port":"30001",
                    "name":"Review Node",
                    "nation":"SG",
                    "rewardAccount":"0x95827dfeae02cd47bc0bd72bfa7dac78cb708685"
                },
                {
                    "address":"0x95e78cf5497386fcafbc0dead27d28e839d41d1b",
                    "id":"95b0396032c940b216d8cb053eac6c66deb87c65c0d7c09b616ec324fe16179828f70d67cfbda1d1c191a0f8792bd527b163160f009fc6ce92a0bf8f1bf9dab4",
                    "ip":"172.31.30.153",
                    "port":"30001",
                    "name":"Forecast Node",
                    "nation":"SG",
                    "rewardAccount":"0x958afabd21e3dfcc8ef555d95c6516c3374d9421"
                },
                {
                    "address":"0x9590b32da533b91ab340492b12541b47851cc609",
                    "id":"8b4e7127c50cc5f96824a4e453db93c611debe22b1f9b445ecb0b8d953f01f705211edc7b38cfde9959327045ee5c792b487e83d38b6ac008feef614650917b0",
                    "ip":"172.31.18.159",
                    "port":"30001",
                    "name":"Survey Node",
                    "nation":"SG",
                    "rewardAccount":"0x9541a6d7426f2dd5677dde10767f26c41962a6f2"
                },
                {
                    "address":"0x95445416137779d9bc29ecff8db42bd861581bd9",
                    "id":"d4f5ab54133670814d424d089f9082b03d40ef0e27f67420b42b3ee415b574a88a503240065c0deaa6c29c95f0e25923ca211e532a54ee3b05bd67f367d49135",
                    "ip":"172.31.18.59",
                    "port":"30001",
                    "name":"Community Node",
                    "nation":"SG",
                    "rewardAccount":"0x9541694c88c2b942848da40fcb33509e5c7b5a46"
                },
                {
                    "address":"0x95e9a8a9ef8585a93f0c80f83a634296e92069ea",
                    "id":"b89865edce0f01ca291386ef0f3be0dd7dd1a7f14f4509c070f01beb58fb5691ef84254d3dd933e0b9bf4f708bcf3e8d8384edb46f0423009e7c1ee4b3d2647d",
                    "ip":"172.31.25.155",
                    "port":"30001",
                    "name":"KPayment Node",
                    "nation":"SG",
                    "rewardAccount":"0x957a99612a15ef2708d2541e008e74167e6ed045"
                },
                {
                    "address":"0x9577c971c06f5920d432dfda7b6ca3cc23539789",
                    "id":"df58d2711185eec44a6964d648eac41aa3ee1f8852b4889138731c404151e4fa0496a3e9d56bee3bbd1fa08494658496cf3466302c7a67712abdd455b6eade24",
                    "ip":"172.31.23.177",
                    "port":"30001",
                    "name":"SEconomy Node",
                    "nation":"SG",
                    "rewardAccount":"0x9542e10659af030e671fa9c5283d63c7ae35341a"
                },
                {
                    "address":"0x9508ac98df738230b14110a7dee2a8ab730be704",
                    "id":"a067723b7996d96d96d8a9e4337d68b6fec90be311bbd2a7ef45ca153da225c055e864629a11f9ce8cff91333d1aa3f7b33101b429c418af49d9bbb2f7c58bbe",
                    "ip":"172.31.16.86",
                    "port":"30001",
                    "name":"Credit Node",
                    "nation":"SG",
                    "rewardAccount":"0x9598649cb0bc9bb78d2e21dcfab3796c35c7f091"
                },
                {
                    "address":"0x953c542cec85e3e54c73a26b8e34f9a69817bd6a",
                    "id":"87a5bd9e733efa3cdc7f4fe998a81eafae8254ea339437f94debfb99cdc61d0cd07c82f928432c335af80e8907848b3849fcd4c8a9dbab7288cc5dbb7c61236f",
                    "ip":"172.31.21.245",
                    "port":"30001",
                    "name":"Media Node",
                    "nation":"SG",
                    "rewardAccount":"0x95bfb3d0ac5bc27b37d0ea821d80f85ef4addecd"
                },
                {
                    "address":"0x9568ade80a088b39ef9da797c989b92ef81733de",
                    "id":"53a42ffd6ec1d507c7e1824229faa60d9da3aab76574613cae23760fa1b4636dcb93d813d18d90d1680b6a0e5120374801f452b44ca067355e21a6ab5a3c9682",
                    "ip":"172.31.27.37",
                    "port":"30001",
                    "name":"Search Node",
                    "nation":"SG",
                    "rewardAccount":"0x95ffb20da62823a621581caf6734902b0375b017"
                },
                {
                    "address":"0x9556938c28aeb6bae0c647cc710d37940d70d255",
                    "id":"81473b2d3095fc82584523b35e2ec47b39943ff6b82c426044ee608d154f7303ac5620e215105ca7fa21727779bcbee84447a024944fbe2a675275a76bccc629",
                    "ip":"172.31.28.159",
                    "port":"30001",
                    "name":"Raffle Node",
                    "nation":"SG",
                    "rewardAccount":"0x9534bf6abc6e97e203e8df1c5d6667abf62f5a9c"
                },
                {
                    "address":"0x955ad7af8e7e3b301123579dd5913573e8f4a4b6",
                    "id":"faa3ce056ce9d19ed960f10962cbe8d2a4e73f04ffbc9bb603c23cce1a272ebf6f513e8b6558b5641d5da3eeb38fa7af48699b970cb1bf52cdacfaec1aead9dc",
                    "ip":"172.31.18.75",
                    "port":"30001",
                    "name":"Travel Node",
                    "nation":"SG",
                    "rewardAccount":"0x95ca6cefc3c43eb31c953c86fbb06b841e3d707d"
                },
                {
                    "address":"0x95bc719649fa1a7dc86b71003c0e98b1205557e5",
                    "id":"a823f8dd6e7c2673843645d1f970867ca23d7de64d5d540c10cd43991680786e6084ff1a99562830613da0015f28c9a4b401b4362843a32504c4cbd6847c59a9",
                    "ip":"172.31.20.248",
                    "port":"30001",
                    "name":"O2O Node",
                    "nation":"SG",
                    "rewardAccount":"0x950645791eaf8366a348153d1faf8f6eb393fdfb"
                },
                {
                    "address":"0x95b29221d6d0379944cf550a51331e8aeb706516",
                    "id":"8ec4e08819df1c9b9eeddbf3cd14e41efee93dea0853336cbb0a446731f54c26d3906325b99d5e4eb364df4d35027efd179b2ae80077205bbde6dc812f890c67",
                    "ip":"172.31.18.174",
                    "port":"30001",
                    "name":"QA Node",
                    "nation":"SG",
                    "rewardAccount":"0x95477959cc99816f9a22fbab9bfc5064ba934c4a"
                },
                {
                    "address":"0x950502b1248318303e924749d050dbb5a52de01d",
                    "id":"66a42bec58b6ac953b1c7e3820f79bb5e0c54b15e1cd14beb77c3b1a8d84a0938ec4e8ba7f095f34b2a9547c08ae501a3191552588a4543731f6e059bc0075a8",
                    "ip":"172.31.31.176",
                    "port":"30001",
                    "name":"Gaming Node",
                    "nation":"SG",
                    "rewardAccount":"0x95c240b7b0c22b1f5cf5e00e241fe7a84c6f5843"
                },
                {
                    "address":"0x95705e355439e317c7b3f2eea5b7db03167f27fb",
                    "id":"6fc1c1297cd5bd8b93c398d54be60009a8aa9cc26648c6e3aabde71218f67f0deedbcd4735cd9c77a35ea76f2d67f11c84fef776e776c842cfb17063d168247f",
                    "ip":"172.31.29.189",
                    "port":"30001",
                    "name":"Employ Node",
                    "nation":"SG",
                    "rewardAccount":"0x95b1c7fbabaa364c16dac8aebeba35c170d5d8c6"
                },
                {
                    "address":"0x95e64721f19aa5df4b1f079d71a154aee834bc49",
                    "id":"ec5aed8535f76dc66f66ef0e4cd7ad21ecaf5675518d5ff109e9e3c78da75a9eedc9cffb38ab7258f7beb1cbb14ac33f1e90c7687daf4f78a92ba791ee70dc26",
                    "ip":"172.31.30.147",
                    "port":"30001",
                    "name":"Music Node",
                    "nation":"SG",
                    "rewardAccount":"0x95e74347073e35f70cf2cec6ca2fe426a3e3a773"
                },
                {
                    "address":"0x95732462a5d0716766ce16609df5eb7c1d2c9e84",
                    "id":"708bec8502d969525e357e84e28fb9073036472575caf41c7a8818e1aec895b5c8d9e621ca3d495529a3542d351dac9168e74fdafa824b6a4911bf747f3b5c26",
                    "ip":"172.31.31.85",
                    "port":"30001",
                    "name":"SCoin Node",
                    "nation":"SG",
                    "rewardAccount":"0x95ea2370accae9ed24250e021676ea0640e864f5"
                },
                {
                    "address":"0x95bc8272348dae44fde83966b4e5743ce0d2c888",
                    "id":"bbe4e10dcb8fd68f0fd00a7b03ee04e5c8735e991ac4575c6aa772b8c9c4f0d3eb402e800e5bd1f7aa33e68a34d1cd8410c7fc85cc2600422a37f3e7ac9ee6bc",
                    "ip":"172.31.22.49",
                    "port":"30001",
                    "name":"Retail Node",
                    "nation":"SG",
                    "rewardAccount":"0x954f12a4d1fce75e5eee2d07a95a7a8a0bf7e732"
                }
            ]
        }
    },
    "coinbase":"0x9500000000000000000000000000000000000000",
    "difficulty":"0x1",
    "extraData":"0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "resLimit":"0x3d0900",
    "nonce":"0x0",
    "mixHash":"0x0000000000000000000000000000000000000000000000000000000000000000",
    "parentHash":"0x0000000000000000000000000000000000000000000000000000000000000000",
    "timestamp":"0x5d9e9302",
    "alloc":{
        "0x9590000000000000000000000000000000000000":{
            "balance":"499100000000000"
        },
        "0x9511000000000000000000000000000000000000":{
            "balance":"20000000000000"
        },
        "0x9513100000000000000000000000000000000000":{
            "balance":"20000000000000"
        },
        "0x9513300000000000000000000000000000000000":{
            "balance":"100000000000000"
        },
        "0x9513500000000000000000000000000000000000":{
            "balance":"20000000000000"
        },
        "0x9515000000000000000000000000000000000000":{
            "balance":"20000000000000"
        },
        "0x9517100000000000000000000000000000000000":{
            "balance":"14000000000000"
        },
        "0x9517300000000000000000000000000000000000":{
            "balance":"6000000000000"
        },
        "0x95c38c36a9f80d98afc649a51d8f57aa1a6ccbac":{
            "balance":"300900000000000"
        }
    },
    "SpecialConsensus":{
        "molecule":90,
        "denominator":100,
        "specialNumber":[
            {
                "number":31536000
            },
            {
                "number":63072000
            },
            {
                "number":94608000
            },
            {
                "number":126144000
            },
            {
                "number":157680000
            },
            {
                "number":189216000
            },
            {
                "number":220752000
            },
            {
                "number":252288000
            },
            {
                "number":283824000
            },
            {
                "number":315360000
            },
            {
                "number":346896000
            }
        ],
        "specialConsensusAddress":[
            {
                "specialType":110,
                "address":"0x9511000000000000000000000000000000000000",
                "toAddress":"0x950d15be8a55af57b9374a53fe30a722d3bf8b62"
            },
            {
                "specialType":131,
                "address":"0x9513100000000000000000000000000000000000"
            },
            {
                "specialType":133,
                "address":"0x9513300000000000000000000000000000000000"
            },
            {
                "specialType":135,
                "address":"0x9513500000000000000000000000000000000000",
                "toAddress":"0x9513510000000000000000000000000000000000"
            },
            {
                "specialType":150,
                "address":"0x9515000000000000000000000000000000000000",
                "toAddress":"0x95648adb1b8cb5bc818a3c1fff29b19f7738f452"
            },
            {
                "specialType":171,
                "address":"0x9517100000000000000000000000000000000000",
                "toAddress":"0x9517110000000000000000000000000000000000"
            },
            {
                "specialType":173,
                "address":"0x9517300000000000000000000000000000000000",
                "toAddress":"0x95308388a1c0e56ab5a169f198925c75f7321013"
            },
            {
                "specialType":900,
                "address":"0x9590000000000000000000000000000000000000"
            }
        ]
    }
}

```
Tip:Then everyone initializes the Genesis Block with the same set of genesis.json files
```shell
$ ginb init path/to/genesis.json
```
Finally start the network
```shell
$ ginb --datadir data1/ --networkid 95 --nodiscover --rpcport 6002 --port 30002 console
```
Connect the full node of the main network
```shell
$ admin.addPeer("enode://9bd89a896a06157c29822bb4e6d5e1dcd9ebe8b1474b996feb6965083b184d29268221c9b5dc753877815c1db7aa7ed4ef043181c2c93206d848af434adcf6b4@18.140.180.156:30001")

$ admin.addPeer("enode://db8d8e407a25be2860bac6bf2e2b810f1ab600ad59877f188d0564cf5ea3f92301833c6fa7742d53c9216e0b7f91c7971562146c5c24af73152b85d99ed3073e@18.140.157.71:30001")
```



### Programmatically interfacing `ginb` nodes

As a developer, sooner rather than later you'll want to start interacting with `ginb` and the
Insight network via your own programs and not manually through the console. To aid
this, `ginb` has built-in support for a JSON-RPC based APIs 
and [`ginb` specific APIs]
These can be exposed via HTTP, WebSockets and IPC (UNIX sockets on UNIX based
platforms, and named pipes on Windows).

The IPC interface is enabled by default and exposes all the APIs supported by `ginb`,
whereas the HTTP and WS interfaces need to manually be enabled and only expose a
subset of APIs due to security reasons. These can be turned on/off and configured as
you'd expect.

HTTP based JSON-RPC API options:

  * `--rpc` Enable the HTTP-RPC server
  * `--rpcaddr` HTTP-RPC server listening interface (default: `localhost`)
  * `--rpcport` HTTP-RPC server listening port (default: `8545`)
  * `--rpcapi` API's offered over the HTTP-RPC interface (default: `inb,net,web3`)
  * `--rpccorsdomain` Comma separated list of domains from which to accept cross origin requests (browser enforced)
  * `--ws` Enable the WS-RPC server
  * `--wsaddr` WS-RPC server listening interface (default: `localhost`)
  * `--wsport` WS-RPC server listening port (default: `8546`)
  * `--wsapi` API's offered over the WS-RPC interface (default: `inb,net,web3`)
  * `--wsorigins` Origins from which to accept websockets requests
  * `--ipcdisable` Disable the IPC-RPC server
  * `--ipcapi` API's offered over the IPC-RPC interface (default: `admin,debug,inb.vdpos,miner,net,personal,shh,txpool,web3`)
  * `--ipcpath` Filename for IPC socket/pipe within the datadir (explicit paths escape it)

You'll need to use your own programming environments' capabilities (libraries, tools, etc) to
connect via HTTP, WS or IPC to a `ginb` node configured with the above flags and you'll
need to speak [JSON-RPC](https://www.jsonrpc.org/specification) on all transports. You
can reuse the same connection for multiple requests!

**Note: Please understand the security implications of opening up an HTTP/WS based
transport before doing so! Hackers on the internet are actively trying to subvert
Insight nodes with exposed APIs! Further, all browser tabs can access locally
running web servers, so malicious web pages could try to subvert locally available
APIs!**

### Operating a private network

Maintaining your own private network is more involved as a lot of configurations taken for
granted in the official networks need to be manually set up.

#### Defining the private genesis state

First, you'll need to create the genesis state of your networks, which all nodes need to be
aware of and agree upon. This consists of a small JSON file (e.g. call it `genesis.json`):

```json
{
    "config":{
        "chainId":891,
        "homesteadBlock":0,
        "eip155Block":0,
        "eip158Block":0,
        "byzantiumBlock":0,
        "vdpos":{
            "period":2,
            "signerPeriod":2,
            "signerBlocks":6,
            "loopCntRecalculate":5,
            "maxSignersCount":2,
            "genesisTimestamp":1567172325,
            "signers":[
                "0x954204e369e35950a64b11e717429903b9126bdd",
                "0x9587ca9a08d2cc0d26856658a6dc00307fbd04d7"
            ],
            "enodes":[
                {
                    "address":"0x954204e369e35950a64b11e717429903b9126bdd",
                    "id":"5bf05d3a68ef6539a514fb80b22df87167223dfd02f0f4c22dfdf1231d20707787d7a5fba76809c93b21a4f83a395835757499685c683d38e3443e8511e87b3d",
                    "ip":"192.168.1.118",
                    "port":"30001",
                    "rewardAccount":"0x954204e369e35950a64b11e717429903b9126bd0",
                    "name":"in b1",
                    "nation":"China",
                    "image":"www.image.com",
                    "website":"www.insightchain.io",
                    "email":"insightchain@xx.com"
                },
                {
                    "address":"0x9587ca9a08d2cc0d26856658a6dc00307fbd04d7",
                    "id":"94e575d18276ceb679394adaf8af2db1a35efc2577c5344b27f92dc424bbf570e5aeb2de0392f83d80a97b3b65cb002630f04377e13ab7042c2f36ec54cdc4e6",
                    "ip":"192.168.1.118",
                    "rewardAccount":"0x954204e369e35950a64b11e717429903b9126bd9",
                    "port":"30002",
                    "name":"inb2",
                    "nation":"Japan",
                    "image":"www.image.com",
                    "website":"www.insightchain.io",
                    "email":"insightchain@xx.com"
                },
                {
                    "address":"0x9587ca9a08d2cc0d26856658a6dc00307fbd04d2",
                    "id":"d1128842977e039c8758d2a51ed1da441e76a7b7de22d5b639bf6274c8affbfa08d73f7844a758d02c413a3877c6c1e002b9d86d3373e72c453c6b93742c653e",
                    "ip":"192.168.1.107",
                    "port":"30003",
                    "name":"inb3",
                    "nation":"USA",
                    "image":"www.image.com",
                    "website":"www.insightchain.io",
                    "email":"insightchain@xx.com"
                }
            ]
        }
    },
    "coinbase":"0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113",
    "difficulty":"0x1",
    "extraData":"0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "resLimit":"0x5d6926e5",
    "nonce":"0x0",
    "mixHash":"0x0000000000000000000000000000000000000000000000000000000000000000",
    "parentHash":"0x0000000000000000000000000000000000000000000000000000000000000000",
    "timestamp":"0x5d68fc3d",
    "alloc":{
        "0x954204e369e35950a64b11e717429903b9126bdd":{
            "balance":"100000000000000"
        },
        "0x9587ca9a08d2cc0d26856658a6dc00307fbd04d7":{
            "balance":"100000000000000"
        },
        "9590000000000000000000000000000000000000":{
            "balance":"499100000000000"
        },
        "9511000000000000000000000000000000000000":{
            "balance":"20000000000000"
        },
        "9513100000000000000000000000000000000000":{
            "balance":"20000000000000"
        },
        "9513300000000000000000000000000000000000":{
            "balance":"100000000000000"
        },
        "9513500000000000000000000000000000000000":{
            "balance":"20000000000000"
        },
        "9515000000000000000000000000000000000000":{
            "balance":"20000000000000"
        },
        "9517100000000000000000000000000000000000":{
            "balance":"14000000000000"
        },
        "9517300000000000000000000000000000000000":{
            "balance":"6000000000000"
        },
        "0x9523099a2b0fff0147d44fc83247e3073c2ca422":{
            "balance":"300900000000000"
        },
        "0x9529e10ae8188b5c3dac285e4f449756f96fc9c0":{
            "balance":"300900000000000"
        }
    },
    "SpecialConsensus":{
        "molecule":90,
        "denominator":100,
        "specialNumber":[
            {
                "number":31536000
            },
            {
                "number":63072000
            },
            {
                "number":94608000
            },
            {
                "number":126144000
            },
            {
                "number":157680000
            },
            {
                "number":189216000
            },
            {
                "number":220752000
            },
            {
                "number":252288000
            },
            {
                "number":283824000
            },
            {
                "number":315360000
            },
            {
                "number":346896000
            }
        ],
        "specialConsensusAddress":[
            {
                "specialType":110,
                "address":"0x9511000000000000000000000000000000000000",
                "toAddress":"0x9563ac25412fc6254a7a3f02ff3246c09f039a45"
            },
            {
                "specialType":131,
                "address":"0x9513100000000000000000000000000000000000"
            },
            {
                "specialType":133,
                "address":"0x9513300000000000000000000000000000000000"
            },
            {
                "specialType":135,
                "address":"0x9513500000000000000000000000000000000000",
                "toAddress":"0x9513510000000000000000000000000000000000"
            },
            {
                "specialType":150,
                "address":"0x9515000000000000000000000000000000000000",
                "toAddress":"0x95cd4c0bf6b5f95ed9139aa7c2f213c44e2fd4fe"
            },
            {
                "specialType":171,
                "address":"0x9517100000000000000000000000000000000000",
                "toAddress":"0x9517110000000000000000000000000000000000"
            },
            {
                "specialType":173,
                "address":"0x9517300000000000000000000000000000000000",
                "toAddress":"0x9515febf9b7f96db00685ec70dc23370741db6c0"
            },
            {
                "specialType":900,
                "address":"0x9590000000000000000000000000000000000000"
            }
        ]
    }
}
```
Vdpos is necessary. Period represents the number of seconds between blocks, signerPeriod represents the number of seconds blocks between two super nodes, signerBlocks represents the number of packaged blocks per super node, epoch represents the interval between emptying voting information and re-voting, and maxSignersCount represents the maximum number of super nodes.
Enodes represents information about all super nodes that were first voted for and everyone automatically connects to the supernodes' networks.


The above fields should be fine for most purposes, although we'd recommend changing
the `nonce` to some random value so you prevent unknown remote nodes from being able
to connect to you. If you'd like to pre-fund some accounts for easier testing, you can
populate the `alloc` field with account configs:

```json
"alloc": {
  "0x0000000000000000000000000000000000000001": {
    "balance": "111111111"
  },
  "0x0000000000000000000000000000000000000002": {
    "balance": "222222222"
  }
}
```

With the genesis state defined in the above JSON file, you'll need to initialize **every**
`ginb` node with it prior to starting it up to ensure all blockchain parameters are correctly
set:

```shell
$ ginb init path/to/genesis.json
```



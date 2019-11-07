Welcome to the INB-GO wiki!






## Management APIs

To offer these APIs over the GINB RPC endpoints, please specify them with the `--${interface}api`
command line argument (where `${interface}` can be `rpc` for the HTTP endpoint, `ws` for the WebSocket
endpoint and `ipc` for the unix socket (Unix) or named pipe (Windows) endpoint).

For example: `ginb --ipcapi admin,inb,miner --rpcapi inb,web3 --rpc`

* Enables the admin, official DApp and miner API over the IPC interface
* Enables the official DApp and web3 API over the HTTP interface

The HTTP RPC interface must be explicitly enabled using the `--rpc` flag.

Please note, offering an API over the HTTP (`rpc`) or WebSocket (`ws`) interfaces will give everyone
access to the APIs who can access this interface (DApps, browser tabs, etc). Be careful which APIs
you enable. By default GiINB enables all APIs over the IPC (`ipc`) interface and only the `db`, `inb`,
`net` and `web3` APIs over the HTTP and WebSocket interfaces.

To determine which APIs an interface provides, the `modules` JSON-RPC method can be invoked. For
example over an `ipc` interface on unix systems:

```
echo '{"jsonrpc":"2.0","method":"rpc_modules","params":[],"id":1}' | nc -U $datadir/ginb.ipc
```

will give all enabled modules including the version number:

```
{  
   "id":1,
   "jsonrpc":"2.0",
   "result":{  
      "admin":"1.0",
      "db":"1.0",
      "debug":"1.0",
      "inb":"1.0",
      "vdpos":"1.0",
      "miner":"1.0",
      "net":"1.0",
      "personal":"1.0",
      "shh":"1.0",
      "txpool":"1.0",
      "web3":"1.0"
   }
}
```

## Consuming the management APIs

These additional APIs follow the same conventions as the official DApp APIs. Web3 can be
[extended](https://github.com/ethereum/web3.js/pull/229) and used to consume these additional APIs. 

The different functions are split into multiple smaller logically grouped APIs. Examples are given
for the [JavaScript console](https://github.com/ethereum/go-ethereum/wiki/JavaScript-Console) but
can easily be converted to an RPC request.

**2 examples:**

* Console: `miner.start()`

* IPC: `echo '{"jsonrpc":"2.0","method":"miner_start","params":[],"id":1}' | nc -U $datadir/ginb.ipc`

* HTTP: `curl -X POST --data '{"jsonrpc":"2.0","method":"miner_start","params":[],"id":74}' localhost:8545`

With the number of THREADS as an arguments:

* Console: `miner.start(4)`

* IPC: `echo '{"jsonrpc":"2.0","method":"miner_start","params":[4],"id":1}' | nc -U $datadir/ginb.ipc`

* HTTP: `curl -X POST --data '{"jsonrpc":"2.0","method":"miner_start","params":[4],"id":74}' localhost:8545`

## List of management APIs

Beside the officially exposed DApp API namespaces (`inb`, `shh`, `web3`), GINB provides the following
extra management API namespaces:

* `admin`: GINB node management
* `inb`: GINB main management
* `vdpos`: Consensus management
* `miner`: Miner and DAG management
* `personal`: Account management
* `txpool`: Transaction pool inspection



| [admin](#admin)              | [miner](#miner)                     | [personal](#personal)                    | [inb](#inb)          | [vdops](#vdpos)          |[txpool](#txpool)          |
| :--------------------------- | :---------------------------------- | :--------------------------------------- | :------------------------- | :------------------------- | :------------------------- |
| [addPeer](#admin_addpeer)    | [setExtra](#miner_setextra)         | [ecRecover](#personal_ecrecover)         | [accounts](#inb_accounts) |  [getSuperNodesInfo](#vdpos_getsupernodesinfo) |[content](#txpool_content) |
| [datadir](#datadir)          | [setGasPrice](#miner_setgasprice)   | [importRawKey](#personal_importrawkey)   | [getBalance](#inb_getbalance) |  [getCandidateNodesInfo](#vdpos_getcandidatenodesinfo)   | [inspect](#txpool_inspect) |
| [nodeInfo](#admin_nodeinfo)  | [start](#miner_start)               | [listAccounts](#personal_listaccounts)   | [getBlockTransactionCountByHash](#inb_getblocktransactioncountbyhash)   | [getLightTokenAccountByAccountAddress](#vdpos_getlighttokenaccountbyaccountaddress)| [status](#txpool_status)   |
| [peers](#admin_peers)        | [stop](#miner_stop)                 | [lockAccount](#personal_lockaccount)     |  [sendTransaction](#inb_sendtransaction)  | [getLightTokenBalanceByAddress](#vdpos_getlighttokenbalancebyaddress) |                           |
| [setSolc](#admin_setcolc)    | [getHashrate](#miner_gethashrate)   | [newAccount](#personal_newaccount)       |    [getBlock](#inb_getblock)     | [getLightTokenByAddress](#vdpos_getlighttokenbyaddress) |                           |
| [startRPC](#admin_startrpc)  |                                     | [unlockAccount](#personal_unlockaccount) | [getAccountInfo](#inb_getaccountinfo)  | [getLightTokenStakingsByAddress](#vdpos_getlighttokenstakingsbyaddress) |                            |
| [startWS](#admin_startws)    |                                     | [sign](#personal_sign)                   |       [blockNumber](#inb_blocknumber)         |                          |                        |
| [stopRPC](#admin_stoprpc)    |                                     |                                          |    [getTransaction](#inb_gettransaction)      |                           |
| [stopWS](#admin_stopws)      |                                     |                                          |    |                         |                           |
|                              |                                     |                                          |                                 |                           |                            |
|                              |                                     |                                          |                         |                          |                           |
|                              |                                     |                                          |                          |                          |                            |


## Admin

The `admin` API gives you access to several non-standard RPC methods, which will allow you to have
a fine grained control over your GINB instance, including but not limited to network peer and RPC
endpoint management.

### admin_addPeer

The `addPeer` administrative method requests adding a new remote node to the list of tracked static
nodes. The node will try to maintain connectivity to these nodes at all times, reconnecting every
once in a while if the remote connection goes down.

However, it provides nodes with the function of automatically connecting super nodes.
 Of course, when super nodes change, nodes can also automatically connect to them.

| Client  | Method invocation                              |
|:-------:|------------------------------------------------|
| Go      | `admin.AddPeer(url string) (bool, error)`      |
| Console | `admin.addPeer(url)`                           |
| RPC     | `{"method": "admin_addPeer", "params": [url]}` |

#### Example

```javascript
> admin.addPeer("enode://a979fb575495b8d6db44f750317d0f4622bf4c2aa3365d6af7c284339968eef29b69ad0dce72a4d8db5ebb4968de0e3bec910127f134779fbcb0cb6d3331163c@52.16.188.185:30303")
true
```

### admin_datadir

The `datadir` administrative property can be queried for the absolute path the running GINB node
currently uses to store all its databases.

| Client  | Method invocation                 |
|:-------:|-----------------------------------|
| Go      | `admin.Datadir() (string, error`) |
| Console | `admin.datadir`                   |
| RPC     | `{"method": "admin_datadir"}`     |

#### Example

```javascript
> admin.datadir
"/home/karalabe/.insight"
```

### admin_nodeInfo

The `nodeInfo` administrative property can be queried for all the information known about the running
GINB node at the networking granularity. These include general information about the node itself as a
participant of the [ÐΞVp2p](https://github.com/ethereum/wiki/wiki/%C3%90%CE%9EVp2p-Wire-Protocol) P2P
overlay protocol, as well as specialized information added by each of the running application protocols
(e.g. `inb`, `les`, `shh`, `bzz`).

| Client  | Method invocation                         |
|:-------:|-------------------------------------------|
| Go      | `admin.NodeInfo() (*p2p.NodeInfo, error`) |
| Console | `admin.nodeInfo`                          |
| RPC     | `{"method": "admin_nodeInfo"}`            |

#### Example

```javascript
> admin.nodeInfo
{
  enode: "enode://44826a5d6a55f88a18298bca4773fca5749cdc3a5c9f308aa7d810e9b31123f3e7c5fba0b1d70aac5308426f47df2a128a6747040a3815cc7dd7167d03be320d@[::]:30303",
  id: "44826a5d6a55f88a18298bca4773fca5749cdc3a5c9f308aa7d810e9b31123f3e7c5fba0b1d70aac5308426f47df2a128a6747040a3815cc7dd7167d03be320d",
  ip: "::",
  listenAddr: "[::]:30303",
  name: "Ginb/v1.5.0-unstable/linux/go1.6",
  ports: {
    discovery: 30303,
    listener: 30303
  },
  protocols: {
    inb: {
      difficulty: 17334254859343145000,
      genesis: "0xd4e56740f876aef8c010b86a40d5f56745a118d0906a34e69aec8c0db1cb8fa3",
      head: "0xb83f73fbe6220c111136aefd27b160bf4a34085c65ba89f24246b3162257c36a",
      network: 1
    }
  }
}
```

### admin_peers

The `peers` administrative property can be queried for all the information known about the connected
remote nodes at the networking granularity. These include general information about the nodes themselves
as participants of the P2P overlay protocol, as well as specialized information added by each of the running application
protocols (e.g. `inb`, `les`, `shh`, `bzz`).

| Client  | Method invocation                        |
|:-------:|------------------------------------------|
| Go      | `admin.Peers() ([]*p2p.PeerInfo, error`) |
| Console | `admin.peers`                            |
| RPC     | `{"method": "admin_peers"}`              |

#### Example

```javascript
> admin.peers
[{
    caps: ["inb/61", "inb/62", "inb/63"],
    id: "08a6b39263470c78d3e4f58e3c997cd2e7af623afce64656cfc56480babcea7a9138f3d09d7b9879344c2d2e457679e3655d4b56eaff5fd4fd7f147bdb045124",
    name: "Ginb/v1.5.0-unstable/linux/go1.5.1",
    network: {
      localAddress: "192.168.0.104:51068",
      remoteAddress: "71.62.31.72:30303"
    },
    protocols: {
      inb: {
        difficulty: 17334052235346465000,
        head: "5794b768dae6c6ee5366e6ca7662bdff2882576e09609bf778633e470e0e7852",
        version: 63
      }
    }
}, /* ... */ {
    caps: ["inb/61", "inb/62", "inb/63"],
    id: "fcad9f6d3faf89a0908a11ddae9d4be3a1039108263b06c96171eb3b0f3ba85a7095a03bb65198c35a04829032d198759edfca9b63a8b69dc47a205d94fce7cc",
    name: "Ginb/v1.3.5-506c9277/linux/go1.4.2",
    network: {
      localAddress: "192.168.0.104:55968",
      remoteAddress: "121.196.232.205:30303"
    },
    protocols: {
      inb: {
        difficulty: 17335165914080772000,
        head: "5794b768dae6c6ee5366e6ca7662bdff2882576e09609bf778633e470e0e7852",
        version: 63
      }
    }
}]
```

### admin_setSolc

The `setSolc` administrative method sets the Solidity compiler path to be used by the node when
invoking the `inb_compileSolidity` RPC method. The Solidity compiler path defaults to `/usr/bin/solc`
if not set, so you only need to change it for using a non-standard compiler location.

The method accepts an absolute path to the Solidity compiler to use (specifying a relative path
would depend on the current – to the user unknown – working directory of GINB), and returns the
version string reported by `solc --version`.

| Client  | Method invocation                               |
|:-------:|-------------------------------------------------|
| Go      | `admin.SetSolc(path string) (string, error`)    |
| Console | `admin.setSolc(path)`                           |
| RPC     | `{"method": "admin_setSolc", "params": [path]}` |

#### Example

```javascript
> admin.setSolc("/usr/bin/solc")
"solc, the solidity compiler commandline interface\nVersion: 0.3.2-0/Release-Linux/g++/Interpreter\n\npath: /usr/bin/solc"
```

### admin_startRPC

The `startRPC` administrative method starts an HTTP based [JSON RPC](http://www.jsonrpc.org/specification)
API webserver to handle client requests. All the parameters are optional:

* `host`: network interface to open the listener socket on (defaults to `"localhost"`)
* `port`: network port to open the listener socket on (defaults to `8545`)
* `cors`: cross-origin resource sharing header to use (defaults to `""`)
* `apis`: API modules to offer over this interface (defaults to `"inb,net,web3"`)

The method returns a boolean flag specifying whether the HTTP RPC listener was opened or not. Please note, only one HTTP endpoint is allowed to be active at any time.

| Client  | Method invocation                                                                             |
|:-------:|-----------------------------------------------------------------------------------------------|
| Go      | `admin.StartRPC(host *string, port *rpc.HexNumber, cors *string, apis *string) (bool, error)` |
| Console | `admin.startRPC(host, port, cors, apis)`                                                      |
| RPC     | `{"method": "admin_startRPC", "params": [host, port, cors, apis]}`                            |

#### Example

```javascript
> admin.startRPC("127.0.0.1", 8545)
true
```

### admin_startWS

The `startWS` administrative method starts an WebSocket based [JSON RPC](http://www.jsonrpc.org/specification)
API webserver to handle client requests. All the parameters are optional:

* `host`: network interface to open the listener socket on (defaults to `"localhost"`)
* `port`: network port to open the listener socket on (defaults to `8546`)
* `cors`: cross-origin resource sharing header to use (defaults to `""`)
* `apis`: API modules to offer over this interface (defaults to `"inb,net,web3"`)

The method returns a boolean flag specifying whether the WebSocket RPC listener was opened or not. Please note, only one WebSocket endpoint is allowed to be active at any time.

| Client  | Method invocation                                                                             |
|:-------:|-----------------------------------------------------------------------------------------------|
| Go      | `admin.StartWS(host *string, port *rpc.HexNumber, cors *string, apis *string) (bool, error)` |
| Console | `admin.startWS(host, port, cors, apis)`                                                      |
| RPC     | `{"method": "admin_startWS", "params": [host, port, cors, apis]}`                            |

#### Example

```javascript
> admin.startWS("127.0.0.1", 8546)
true
```

### admin_stopRPC

The `stopRPC` administrative method closes the currently open HTTP RPC endpoint. As the node can only have a single HTTP endpoint running, this method takes no parameters, returning a boolean whether the endpoint was closed or not.

| Client  | Method invocation               |
|:-------:|---------------------------------|
| Go      | `admin.StopRPC() (bool, error`) |
| Console | `admin.stopRPC()`               |
| RPC     | `{"method": "admin_stopRPC"`    |

#### Example

```javascript
> admin.stopRPC()
true
```

### admin_stopWS

The `stopWS` administrative method closes the currently open WebSocket RPC endpoint. As the node can only have a single WebSocket endpoint running, this method takes no parameters, returning a boolean whether the endpoint was closed or not.

| Client  | Method invocation              |
|:-------:|--------------------------------|
| Go      | `admin.StopWS() (bool, error`) |
| Console | `admin.stopWS()`               |
| RPC     | `{"method": "admin_stopWS"`    |

#### Example

```javascript
> admin.stopWS()
true
```



## Miner

The `miner` API allows you to remote control the node's mining operation and set various
mining specific settings.

### miner_setExtra

Sets the extra data a miner can include when miner blocks. This is capped at
32 bytes.

| Client  | Method invocation                                  |
|:-------:|----------------------------------------------------|
| Go      | `miner.setExtra(extra string) (bool, error)`       |
| Console | `miner.setExtra(string)`                           |
| RPC     | `{"method": "miner_setExtra", "params": [string]}` |


### miner_setGasPrice

Sets the minimal accepted gas price when mining transactions. Any transactions that are
below this limit are excluded from the mining process.

| Client  | Method invocation                                     |
|:-------:|-------------------------------------------------------|
| Go      | `miner.setGasPrice(number *rpc.HexNumber) bool`       |
| Console | `miner.setGasPrice(number)`                           |
| RPC     | `{"method": "miner_setGasPrice", "params": [number]}` |

### miner_start

Start the vdpos mining process with the given number of threads and generate a new DAG
if need be.

| Client  | Method invocation                                   |
|:-------:|-----------------------------------------------------|
| Go      | `miner.Start(threads *rpc.HexNumber) (bool, error)` |
| Console | `miner.start(number)`                               |
| RPC     | `{"method": "miner_start", "params": [number]}`     |


### miner_stop

Stop the vdpos mining operation.

| Client  | Method invocation                            |
|:-------:|----------------------------------------------|
| Go      | `miner.Stop() bool`                          |
| Console | `miner.stop()`                               |
| RPC     | `{"method": "miner_stop", "params": []}`     |


## Personal

The personal API manages private keys in the key store.

### personal_importRawKey

Imports the given unencrypted private key (hex string) into the key store,
encrypting it with the passphrase.

Returns the address of the new account.
 
| Client    | Method invocation                                                 |
| :-------: | ----------------------------------------------------------------- |
| Console   | `personal.importRawKey(keydata, passphrase)`                      |
| RPC       | `{"method": "personal_importRawKey", "params": [string, string]}` |

### personal_listAccounts

Returns all the insight account addresses of all keys
in the key store.

| Client    | Method invocation                                   |
| :-------: | --------------------------------------------------- |
| Console   | `personal.listAccounts`                             |
| RPC       | `{"method": "personal_listAccounts", "params": []}` |

#### Example

``` javascript
> personal.listAccounts
["0x9597870f263700f46aa00d967821199b9bc5a120", "0x9580b31a78c30fc628f20b2c89d7ddbf6e53cedc"]
```

### personal_lockAccount

Removes the private key with given address from memory.
The account can no longer be used to send transactions.
 
| Client    | Method invocation                                        |
| :-------: | -------------------------------------------------------- |
| Console   | `personal.lockAccount(address)`                          |
| RPC       | `{"method": "personal_lockAccount", "params": [string]}` |

### personal_newAccount

Generates a new private key and stores it in the key store directory.
The key file is encrypted with the given passphrase.
Returns the address of the new account.

At the GINB console, `newAccount` will prompt for a passphrase when 
it is not supplied as the argument.

| Client    | Method invocation                                       |
| :-------: | ---------------------------------------------------     |
| Console   | `personal.newAccount()`                                 |
| RPC       | `{"method": "personal_newAccount", "params": [string]}` |

#### Example
 
``` javascript
> personal.newAccount()
Passphrase: 
Repeat passphrase: 
"0x9597870f263700f46aa00d967821199b9bc5a120"
```

The passphrase can also be supplied as a string.

``` javascript
> personal.newAccount("h4ck3r")
"0x9580b31a78c30fc628f20b2c89d7ddbf6e53cedc"
```

### personal_unlockAccount

Decrypts the key with the given address from the key store.

Both passphrase and unlock duration are optional when using the JavaScript console.
If the passphrase is not supplied as an argument, the console will prompt for
the passphrase interactively.

The unencrypted key will be held in memory until the unlock duration expires.
If the unlock duration defaults to 300 seconds. An explicit duration
of zero seconds unlocks the key until GINB exits.

The account can be used with `inb_sign` and `inb_sendTransaction` while it is unlocked.
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `personal.unlockAccount(address, passphrase, duration)`                    |
| RPC       | `{"method": "personal_unlockAccount", "params": [string, string, number]}` |

#### Examples

``` javascript
> personal.unlockAccount("0x9597870f263700f46aa00d967821199b9bc5a120")
Unlock account 0x9597870f263700f46aa00d967821199b9bc5a120
Passphrase: 
true
```

Supplying the passphrase and unlock duration as arguments:

``` javascript
> personal.unlockAccount("0x9597870f263700f46aa00d967821199b9bc5a120", "foo", 30)
true
```

If you want to type in the passphrase and stil override the default unlock duration,
pass `null` as the passphrase.

```
> personal.unlockAccount("0x9597870f263700f46aa00d967821199b9bc5a120", null, 30)
Unlock account 0x9597870f263700f46aa00d967821199b9bc5a120
Passphrase: 
true
```


### personal_sign

The sign method calculates an Insight specific signature with:
`sign(keccack256("\x19Insight Signed Message:\n" + len(message) + message)))`.

By adding a prefix to the message makes the calculated signature recognisable as an Insight specific signature. This prevents misuse where a malicious DApp can sign arbitrary data (e.g. transaction) and use the signature to impersonate the victim.

See ecRecover to verify the signature.

| Client  | Method invocation                                     |
|:-------:|-------------------------------------------------------|   
| Console | `personal.sign(message, account, [password])`                |
| RPC     | `{"method": "personal_sign", "params": [message, account, password]}` |


#### Examples

``` javascript
> personal.sign("0xdeadbeaf", "0x952055d370f73ec7d8a03e965129118dc8f5bf83", "")
"0xa3f20717a250c2b0b729b7e5becbff67fdaef7e0699da4de7ca5895b02a170a12d887fd3b17bfdce3481f10bea41f45ba9f709d39ce8325427b57afcfc994cee1b"
```

### personal_ecRecover

`ecRecover` returns the address associated with the private key that was used to calculate the signature in `personal_sign`. 

| Client  | Method invocation                                     |
|:-------:|-------------------------------------------------------|   
| Console | `personal.ecRecover(message, signature)`                 |
| RPC     | `{"method": "personal_ecRecover", "params": [message, signature]}` |


#### Examples

``` javascript
> personal.sign("0xdeadbeaf", "0x952055d370f73ec7d8a03e965129118dc8f5bf83", "")
"0xa3f20717a250c2b0b729b7e5becbff67fdaef7e0699da4de7ca5895b02a170a12d887fd3b17bfdce3481f10bea41f45ba9f709d39ce8325427b57afcfc994cee1b"
> personal.ecRecover("0xdeadbeaf", "0xa3f20717a250c2b0b729b7e5becbff67fdaef7e0699da4de7ca5895b02a170a12d887fd3b17bfdce3481f10bea41f45ba9f709d39ce8325427b57afcfc994cee1b")
"0x952055d370f73ec7d8a03e965129118dc8f5bf83"
```

## INB

The INB API manages main functions.

### Inb_accounts

Returns a list of addresses owned by client.

 
| Client    | Method invocation                                                 |
| :-------: | ----------------------------------------------------------------- |
| Console   | `inb_accounts`                      |
| RPC       | `{"method": "inb_accounts", "params": []}` |


#### Example

``` javascript
> inb_accounts
["0x9597870f263700f46aa00d967821199b9bc5a120"]
```

### Inb_getBalance

Returns the Balance of most account.

params:
1 DATA, 20 Bytes - address to check for balance.
2 QUANTITY|TAG - integer block number, or the string "latest", "earliest" or "pending"

| Client    | Method invocation                                   |
| :-------: | --------------------------------------------------- |
| Console   | `inb_getBalance("0x954770007dda54cF92009BFF0dE90c06F603a09f","latest")`                             |
| RPC       | `{"method": "inb_getBalance", "params": ["0x954770007dda54cF92009BFF0dE90c06F603a09f", "latest"],"id":1}` |

#### Example

``` javascript
> inb.getBalance("0x954770007dda54cF92009BFF0dE90c06F603a09f","latest")
  1000000000
```

### Inb_getBlockTransactionCountByHash

Returns the number of transactions in a block from a block matching the given block hash.
 
| Client    | Method invocation                                        |
| :-------: | -------------------------------------------------------- |
| Console   | `inb.getBlockTransactionCountByHash("0x9503239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238")`                          |
| RPC       | `{"method": "inb.getBlockTransactionCountByHash", "params": ["0x9503239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"]}` |

returns:
- integer of the number of transactions in this block.

#### Example

``` javascript
> inb.getBlockTransactionCountByHash("0x9503239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238")
  {
  "id":1,
  "jsonrpc": "2.0",
  "result": "0xc" // 11
}
```



### Inb_sendTransaction


Parameters
from: DATA, 20 Bytes - The address the transaction is send from.  
to: DATA, 20 Bytes - (optional when creating new contract) The address the transaction is directed to.  
txType: DATA,int -There are 15 transaction types.   
value: QUANTITY - (optional) Integer of the value sent with this transaction  
data: DATA - The compiled code of a contract OR the hash of the invoked method signature and encoded parameters  
nonce: QUANTITY - (optional) Integer of a nonce. This allows to overwrite your own pending transactions that use the same nonce.  

| Client    | Method invocation                                       |
| :-------: | ---------------------------------------------------     |
| Console   | `inb_sendTransaction(params)`                                 |
| RPC       | `{"method": "inb_sendTransaction", "params": [from:string,to:string,value:int,txType:int,data:string]}` |


There are 15 transaction types  
1 Ordinary   
2 Staking  
3 TimeLimitedStaking  
4 UnStaking  
5 Vote  
6 Reset  
7 Receive  
8 ReceiveLockedAward  
9 ReceiveVoteAward  
10 UpdateNodeInformation  
11 SpecialTx  
12 Contract  
13 IssueLightToken  
14 TransferLightToken  
15 InsteadTimeLimitedStaking  
16 StakeLightToken  
17 UnstakingLightToken  
18 InsteadStakingLightToken  
#### Example
1 Ordinary  
(1) Ordinary transfer
console
``` javascript
> inb.sendTransaction({from:"0x954204e369e35950a64b11e717429903b9126bdd",to:"0x95c27bb5429dfdbf3ed25a193e3e0257b1c2f947",value:"100000000000",txType:1})
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113",to:"0x95c27bb5429dfdbf3ed25a193e3e0257b1c2f947","value": "100000000000","txType": 1}],"id":67}' 192.168.1.118:8545
```

(2) signPaymentTransaction  
Paying resources for others  
step 1: sender sign transaction  
resourcePayer: payer's address  
console
``` javascript
> inb.signTransaction({"from": "959177a12f447616ac02fc0b15cf05165ad71824", "to": "0x95d5b39f85b1e5db4ff6fc1f3063d4b50ff3e259", "value": 3000000,"txType":1,"nonce":0,"resourcePayer":"9575cab9b6d9b6e2e7e905f95a4d7dce98968113"})

{
  raw: "0xf878809495d5b39f85b1e5db4ff6fc1f3063d4b50ff3e259832dc6c0803fa0a91a5ca2e69c34892586c39a13ffb72ac2ce46d0caea844b496ec76354610d4aa07219118207dd2f890ee9136cfc858af5d27859a220c3bede891e45623db4888c01d8949575cab9b6d9b6e2e7e905f95a4d7dce98968113808080",
  tx: {
    extraSignature: {
      resourcePayer: "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113",
      rp: null,
      sp: null,
      vp: null
    },
    hash: "0x9da09864e4b0901fe4549c05022f1f81ba701813bd1a47fc195273d6da448beb",
    input: "0x",
    nonce: "0x0",
    r: "0xa91a5ca2e69c34892586c39a13ffb72ac2ce46d0caea844b496ec76354610d4a",
    s: "0x7219118207dd2f890ee9136cfc858af5d27859a220c3bede891e45623db4888c",
    to: "0x95d5b39f85b1e5db4ff6fc1f3063d4b50ff3e259",
    txType: "0x1",
    v: "0x3f",
    value: "0x2dc6c0"
  }
}
```

step 2: payer sign transaction  
console
``` javascript
> inb.signPaymentTransaction('0xf878809495d5b39f85b1e5db4ff6fc1f3063d4b50ff3e259832dc6c0803fa0a91a5ca2e69c34892586c39a13ffb72ac2ce46d0caea844b496ec76354610d4aa07219118207dd2f890ee9136cfc858af5d27859a220c3bede891e45623db4888c01d8949575cab9b6d9b6e2e7e905f95a4d7dce98968113808080')

{
  raw: "0xf8b9809495d5b39f85b1e5db4ff6fc1f3063d4b50ff3e259832dc6c0803fa0a91a5ca2e69c34892586c39a13ffb72ac2ce46d0caea844b496ec76354610d4aa07219118207dd2f890ee9136cfc858af5d27859a220c3bede891e45623db4888c01f858949575cab9b6d9b6e2e7e905f95a4d7dce989681133fa06deb9688f5c7ff24bbb4708b74f5e4483a7fee36ea85f637f93e0d6934fe5be2a065b1fb8b94ebb607acbde7de4b945447001ceabd72f1f045ea8c6f813b922521",
  tx: {
    extraSignature: {
      resourcePayer: "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113",
      rp: 4.971834851018751e+76,
      sp: 4.59980657388245e+76,
      vp: 63
    },
    hash: "0xe9ae830e58b48fec05dfa61561deb53f4f17da1014b37bb4f50ed12a1e46bf7f",
    input: "0x",
    nonce: "0x0",
    r: "0xa91a5ca2e69c34892586c39a13ffb72ac2ce46d0caea844b496ec76354610d4a",
    s: "0x7219118207dd2f890ee9136cfc858af5d27859a220c3bede891e45623db4888c",
    to: "0x95d5b39f85b1e5db4ff6fc1f3063d4b50ff3e259",
    txType: "0x1",
    v: "0x3f",
    value: "0x2dc6c0"
  }
}
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_signPaymentTransaction","params":["0xf878809495d5b39f85b1e5db4ff6fc1f3063d4b50ff3e259832dc6c0803fa0a91a5ca2e69c34892586c39a13ffb72ac2ce46d0caea844b496ec76354610d4aa07219118207dd2f890ee9136cfc858af5d27859a220c3bede891e45623db4888c01d8949575cab9b6d9b6e2e7e905f95a4d7dce98968113808080"],"id":67}' 192.168.1.85:8545
```

step 3: send transaction  
console
``` javascript
> inb.sendRawTransaction('0xf8b9809495d5b39f85b1e5db4ff6fc1f3063d4b50ff3e259832dc6c0803fa0a91a5ca2e69c34892586c39a13ffb72ac2ce46d0caea844b496ec76354610d4aa07219118207dd2f890ee9136cfc858af5d27859a220c3bede891e45623db4888c01f858949575cab9b6d9b6e2e7e905f95a4d7dce989681133fa06deb9688f5c7ff24bbb4708b74f5e4483a7fee36ea85f637f93e0d6934fe5be2a065b1fb8b94ebb607acbde7de4b945447001ceabd72f1f045ea8c6f813b922521')
```
rpc
``` javascript
> curl -X POST --data '{"jsonrpc":"2.0","method":"inb_sendRawTransaction","params":[“0xf8b9809495d5b39f85b1e5db4ff6fc1f3063d4b50ff3e259832dc6c0803fa0a91a5ca2e69c34892586c39a13ffb72ac2ce46d0caea844b496ec76354610d4aa07219118207dd2f890ee9136cfc858af5d27859a220c3bede891e45623db4888c01f858949575cab9b6d9b6e2e7e905f95a4d7dce989681133fa06deb9688f5c7ff24bbb4708b74f5e4483a7fee36ea85f637f93e0d6934fe5be2a065b1fb8b94ebb607acbde7de4b945447001ceabd72f1f045ea8c6f813b922521”],"id":1}'
```

2 Staking    
Access to resources

console
``` javascript
> inb.sendTransaction({from:"9575cab9b6d9b6e2e7e905f95a4d7dce98968113",value:20000000,txType:2})

```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113","value": "100000000000","txType": 2}],"id":67}' 192.168.1.118:8545
```

3 TimeLimitedStaking   
Staking on a regular basis to earn income, the following block heights are optional: days(30、90、180、360、720、1080、1800、3600) * 86400 / 2 (block production interval)

console
``` javascript
> inb.sendTransaction({from:"9575cab9b6d9b6e2e7e905f95a4d7dce98968113",value:100000000,"data":"0x313535353230303030","txType":3})
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113","value": "100000000000","txType": 3}],"id":67}' 192.168.1.118:8545
```

4 UnStaking  
Initiate Unstaking resource application

console
``` javascript
> inb.sendTransaction({from:"9575cab9b6d9b6e2e7e905f95a4d7dce98968113",value:200000,"txType":4})

```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113","value": "0x9184e72a","txType": 4}],"id":67}' 192.168.1.85:8545
```

5 Vote  
vote for candidateNodes,auto use all staking in your account，you can vote for at least one node and at most 10 nodes. 

console
``` javascript
> inb.sendTransaction({from:"0x9597a6b7adb28dc2f07eb4a5b5288e4c1ee06a47",value:0,txType:5,data:web3.toHex("9575cab9b6d9b6e2e7e905f95a4d7dce98968113,9575cab9b6d9b6e2e7e905f95a4d7dce98968666")})
```
rpc
``` javascript
> RPC
curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x9597a6b7adb28dc2f07eb4a5b5288e4c1ee06a47","value": "0x0","txType": 5,"data":"0x393537356361623962366439623665326537653930356639356134643764636539383936383131332c39353735636162396236643962366532653765393035663935613464376463653938393638363636"}],"id":67}' 192.168.1.85:8545
```

6 Reset  
Receive the consumed resources once a day

console
``` javascript
> inb.sendTransaction({from:"0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113",value:0,"txType":6})
```
rpc
``` javascript
> RPC
curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113","value": "0x0","txType": 6,}],"id":67}' 192.168.1.85:8545
```


7 Receive  
Receiving Unstaking amount , delay three days after unstaking of the application

console
``` javascript
> inb.sendTransaction({from:"0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113",value:0,"txType":7})
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113","value": "0x0,"txType": 7}],"id":67}' 192.168.1.85:8545
```

8 ReceiveLockedAward  
When you have a lock record and  have voted ,also the last time you received the award is more than seven days, you can send a transaction with the current lock record hash.

console
``` javascript
> inb.sendTransaction({from:"954204e369e35950a64b11e717429903b9126bdd",value:0,txType:8,data:"0x9182dbb8b12bcc6351635846b69abc7721f97c8b709b3c3994abfa6d35263c89"})
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113","value": "0x0,"txType":8,data:"0x9182dbb8b12bcc6351635846b69abc7721f97c8b709b3c3994abfa6d35263c89"}],"id":67}' 192.168.1.85:8545
```



9 ReceiveVoteAward  
When you have voted and the last time you received the award is more than seven days, you can send the transaction

console
``` javascript
> inb.sendTransaction({from:"954204e369e35950a64b11e717429903b9126bdd",to:"954204e369e35950a64b11e717429903b9126bdd",value:0,txType:9})
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113","value": "0x0,"txType":9}],"id":67}' 192.168.1.85:8545
```

10 UpdateNodeInformation  
If you mortgage the amount of inb equal to or greater than 10000 inb, you can register as a candidate node. If you have enough votes, you will become a super node.

console
``` javascript
> inb.sendTransaction({from:"0x954204e369e35950a64b11e717429903b9126bdd",txType:10,value:0,data:web3i.toHex({"id":"5bf05d3a68ef6539a514fb80b22df87167223dfd02f0f4c22dfdf1231d20707787d7a5fba76809c93b21a4f83a395835757499685c683d38e3443e8511e87b3d","ip":"192.168.1.118","port":"30002","rewardAccount":"0x954204e369e35950a64b11e717429903b9126bd0","name":"in b1","nation":"China","image":"www.image.com","website":"www.insightchain.io","email":"insightchain@xx.com","extraData":"{\"facebook\":\"\",\"telegraph\":\"hujj\",\"github\":\"\",\"twitter\":\"hjbbb\",\"wechat\":\"fyhh\",\"intro\":\"bhjw\"}"})})
```
id:nodeid of the current node,necessary.  
ip:ip of the machine,necessary. 
port:port of the machine,necessary. 
rewardAccount:when you pack blocks, the reward will be given to this account instead of your coinbase. If not, it will be given to coinbase.
extraData:extraData, fill in JSON format if you want

rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113","value": "0x0,"txType":10,data:"7b226964223a223562663035643361363865663635333961353134666238306232326466383731363732323364666430326630663463323264666466313233316432303730373738376437613566626137363830396339336232316134663833613339353833353735373439393638356336383364333865333434336538353131653837623364222c226970223a223139322e3136382e312e313138222c22706f7274223a223330303032222c227265776172644163636f756e74223a22307839353432303465333639653335393530613634623131653731373432393930336239313236626430222c226e616d65223a22696e6231222c226e6174696f6e223a224368696e61222c22696d616765223a227777772e696d6167652e636f6d222c2277656273697465223a227777772e696e7369676874636861696e2e696f222c22656d61696c223a22696e7369676874636861696e4078782e636f6d222c22657874726144617461223a227b66616365626f6f6b3a2c74656c6567726170683a68756a6a2c6769746875623a2c747769747465723a686a6262622c7765636861743a667968682c696e74726f3a62686a777d227d"'}],"id":67}' 192.168.1.85:8545
```

11 SpecialTx  
Special transactions arise automatically with block issuance

12 Contract  
A smart contract is a computer protocol designed to disseminate, verify, or execute a contract in an informational manner. Smart contracts allow for trusted transactions without third parties, which are traceable and irreversible.  

example:

``` javascript
> pragma solidity ^0.4.25;

contract helloworld {
    string content;

    function setContent(string memory _str) public {
        content = _str;
    }

    function getContent() view public returns (string memory){
        return content;
    }

}
```


Create contract:
console
``` javascript
> var helloworldContract = web3.eth.contract([{"constant":false,"inputs":[{"name":"_str","type":"string"}],"name":"setContent","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"getContent","outputs":[{"name":"","type":"string"}],"payable":false,"stateMutability":"view","type":"function"}]);
var helloworld = helloworldContract.new(
   {
     from: web3.eth.accounts[0], 
     data: '0x608060405234801561001057600080fd5b506102a7806100206000396000f30060806040526004361061004b5763ffffffff7c01000000000000000000000000000000000000000000000000000000006000350416633be8fd6a811461005057806359016c79146100ab575b600080fd5b34801561005c57600080fd5b506040805160206004803580820135601f81018490048402850184019095528484526100a99436949293602493928401919081908401838280828437509497506101359650505050505050565b005b3480156100b757600080fd5b506100c061014c565b6040805160208082528351818301528351919283929083019185019080838360005b838110156100fa5781810151838201526020016100e2565b50505050905090810190601f1680156101275780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b80516101489060009060208401906101e3565b5050565b60008054604080516020601f60026000196101006001881615020190951694909404938401819004810282018101909252828152606093909290918301828280156101d85780601f106101ad576101008083540402835291602001916101d8565b820191906000526020600020905b8154815290600101906020018083116101bb57829003601f168201915b505050505090505b90565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f1061022457805160ff1916838001178555610251565b82800160010185558215610251579182015b82811115610251578251825591602001919060010190610236565b5061025d929150610261565b5090565b6101e091905b8082111561025d57600081556001016102675600a165627a7a723058206b8bb7f409198947ab18dfa180f61dc18e43faf5d0ff2e4776d996405e0049750029', 
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x95563a6e83a47bacd746fe067948dcf14b04016e","data": "0x95563a6e83a47bacd746fe067948dcf14b04016e608060405234801561001057600080fd5b506102a7806100206000396000f30060806040526004361061004b5763ffffffff7c01000000000000000000000000000000000000000000000000000000006000350416633be8fd6a811461005057806359016c79146100ab575b600080fd5b34801561005c57600080fd5b506040805160206004803580820135601f81018490048402850184019095528484526100a99436949293602493928401919081908401838280828437509497506101359650505050505050565b005b3480156100b757600080fd5b506100c061014c565b6040805160208082528351818301528351919283929083019185019080838360005b838110156100fa5781810151838201526020016100e2565b50505050905090810190601f1680156101275780820380516001836020036101000a031916815260200191505b509250505060405180910390f35b80516101489060009060208401906101e3565b5050565b60008054604080516020601f60026000196101006001881615020190951694909404938401819004810282018101909252828152606093909290918301828280156101d85780601f106101ad576101008083540402835291602001916101d8565b820191906000526020600020905b8154815290600101906020018083116101bb57829003601f168201915b505050505090505b90565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f1061022457805160ff1916838001178555610251565b82800160010185558215610251579182015b82811115610251578251825591602001919060010190610236565b5061025d929150610261565b5090565b6101e091905b8082111561025d57600081556001016102675600a165627a7a7230582025c9799942beb0e3aa5f70b913c2d4a14d193a1afedf45d68998e2ed3654aec90029","txtype":12}],"id":6}' 192.168.1.85:8545
```

Call contract:
console
``` javascript
>  
myAccount=inb.accounts[0];

contractAddres="The address returned by the above deployment contract";
 
abi=[{xxxx}]
 
//abi is the first piece of code copied above
 
myContract=inb.contract(abi).at(contractAddres);
 

myContract.setContent(web3.tohex("What you want to enter"));
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x95db260b3e200963cac64a57238a1459dc095ad5","to":"0x95393871ffbc80ffebda89dc537ec9a3ac0e0707","data": "0xd50f6bf00000000000000000000000009535b7d915458ef540ade6068dfe2f44e8fa733c","txtype":1}],"id":6}' 192.168.1.85:8545
```


13 IssueLightToken   
Issue token
console
``` javascript
> inb.sendTransaction({from:"954ca253c7a0a4a6d3603d9a931f2be52ea0882b",value:1000000000,txType:13,data:web3i.toHex({"name":"shenshuhang","symbol":"ssh2222","decimals":1,"totalSupply":10000000})})
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{
  "from": "954ca253c7a0a4a6d3603d9a931f2be52ea0882b",
  "value": "0x3b9aca00",
  "txType": 13,
  "data":"0x7b226e616d65223a227368656e73687568616e67222c2273796d626f6c223a2273736832323232222c22646563696d616c73223a312c22746f74616c537570706c79223a31303030303030307d"
}],"id":67}' 192.168.1.184:6001
```


14 TransferLightToken  
Transfer LightToken  
console
``` javascript
> inb.sendTransaction({from:"0x954ca253c7a0a4a6d3603d9a931f2be52ea0882b",to:"0x954ca253c7a0a4a6d3603d9a931f2be52ea088cc",value:500,txType:14,data:web3i.toHex("952d04facdec151d6ff59dcfea32353f53b36631")})
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{
  "from": "0x954ca253c7a0a4a6d3603d9a931f2be52ea0882b",
  "to": "0x954ca253c7a0a4a6d3603d9a931f2be52ea088cc",
  "value": "0x1f4",
  "txType": 14,
  "data":"0x39353264303466616364656331353164366666353964636665613332333533663533623336363331"
}],"id":67}' 192.168.1.184:6001
```

15 InsteadTimeLimitedStaking  
Staking for others INB, Only for Staking and the following block heights are optional: days(30、90、180、360、720、1080、1800、3600) * 86400 / 2 (block production interval)  
console
``` javascript
> inb.sendTransaction({from:"9575cab9b6d9b6e2e7e905f95a4d7dce98968113",to:"959177a12f447616ac02fc0b15cf11165ad71825",value:20000000000,"data":web3.toHex("blockNumber:155520000"),"txType":15})
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{"from": "0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113","to": "0x959177a12f447616ac02fc0b15cf05165ad71824","value": "0x1","txType": 15,"data": "0x626c6f636b4e756d6265723a313535353230303030"}],"id":67}' 192.168.1.85:8545
```

16 StakeLightToken  
Staking LightToken for others, Only for Staking and the following block heights are optional: days(30、90、180、360、720、1080、1800、3600) * 86400 / 2 (block production interval)  
console
``` javascript
> inb.sendTransaction({from:"954ca253c7a0a4a6d3603d9a931f2be52ea0882b",value:1000,txType:16,data:web3i.toHex({"lightTokenAddress":"0x952d04facdec151d6ff59dcfea32353f53b36631","lockHeights":1296000})})
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{
  "from": "954ca253c7a0a4a6d3603d9a931f2be52ea0882b",
  "value": "0x3e8",
  "txType": 16,
  "data":"0x7b226c69676874546f6b656e41646472657373223a22307839353264303466616364656331353164366666353964636665613332333533663533623336363331222c226c6f636b48656967687473223a313239363030307d"
}],"id":67}' 192.168.1.184:6001
```

17 UnstakingLightToken  
Initiate Unstaking LightToken  
console
``` javascript
> inb.sendTransaction({from:"954ca253c7a0a4a6d3603d9a931f2be52ea0882b",value:1,txType:17,data:web3i.toHex({"lightTokenAddress":"0x952d04facdec151d6ff59dcfea32353f53b36631","stakingHash":"0xb32cbdaf35d5963a128083788739d45d8d15998e7603230cfe37b3a7b2841077"})})
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{
  "from": "954ca253c7a0a4a6d3603d9a931f2be52ea0882b",
  "value": "0x1",
  "txType": 17,
  "data":"0x7b226c69676874546f6b656e41646472657373223a22307839353264303466616364656331353164366666353964636665613332333533663533623336363331222c227374616b696e6748617368223a22307862333263626461663335643539363361313238303833373838373339643435643864313539393865373630333233306366653337623361376232383431303737227d"
}],"id":67}' 192.168.1.184:6001
```

18 InsteadStakingLightToken  
Staking for others light token, Only for Staking and the following block heights are optional: days(30、90、180、360、720、1080、1800、3600) * 86400 / 2 (block production interval)  
console
``` javascript
> inb.sendTransaction({from:"954ca253c7a0a4a6d3603d9a931f2be52ea0882b",to:"954ca253c7a0a4a6d3603d9a931f2be52ea088dd",value:1000,txType:18,data:web3i.toHex({"lightTokenAddress":"0x952d04facdec151d6ff59dcfea32353f53b36631","lockHeights":1296000})})
```
rpc
``` javascript
> curl -X POST -H "Content-Type":application/json --data '{"jsonrpc":"2.0","method":"inb_sendTransaction","params":[{
  "from": "0x954ca253c7a0a4a6d3603d9a931f2be52ea0882b",
  "to": "954ca253c7a0a4a6d3603d9a931f2be52ea088dd",
  "value": "0x3e8",
  "txType": 18,
  "data":"0x7b226c69676874546f6b656e41646472657373223a22307839353264303466616364656331353164366666353964636665613332333533663533623336363331222c226c6f636b48656967687473223a313239363030307d"
}],"id":67}' 192.168.1.184:6001
```

### Inb_getBlock


Returns information about a block by hash.
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `inb_getBlock(hash/number)`                    |
| RPC       | `{"method": "inb_getBlock", "params": [string/int]}` |

#### Examples

``` javascript
> inb_getBlock("0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331")

{
  SpecialConsensus: "+QGxWmT4QsWEA8JnAMWEB4TOAMWEC0c1AMWEDwmcAMWEEswDAMWEFo5qAMWEGlDRAMWEHhM4AMWEIdWfAMWEJZgGAMWEKVptAPkBaOtulJURAAAAAAAAAAAAAAAAAAAAAAAAlJVjrCVBL8YlSno/Av8yRsCfA5pF7IGDlJUTEAAAAAAAAAAAAAAAAAAAAAAAlAAAAAAAAAAAAAAAAAAAAAAAAAAA7IGFlJUTMAAAAAAAAAAAAAAAAAAAAAAAlAAAAAAAAAAAAAAAAAAAAAAAAAAA7IGHlJUTUAAAAAAAAAAAAAAAAAAAAAAAlJUTUQAAAAAAAAAAAAAAAAAAAAAA7IGWlJUVAAAAAAAAAAAAAAAAAAAAAAAAlJXNTAv2tfle2ROap8LyE8ROL9T+7IGrlJUXEAAAAAAAAAAAAAAAAAAAAAAAlJUXEQAAAAAAAAAAAAAAAAAAAAAA7IGtlJUXMAAAAAAAAAAAAAAAAAAAAAAAlJUV/r+bf5bbAGhexw3CM3B0HbbA7YIDhJSVkAAAAAAAAAAAAAAAAAAAAAAAAJQAAAAAAAAAAAAAAAAAAAAAAAAAAA==",
  difficulty: 1,
  extraData: "0xd9830108148467696e6288676f312e31302e348664617277696e0000000000000a8946428f4fa1ae354b1a9c5d8bb77473c8dddd2d34c52d90d0cf80251ab67370a03e965ed5323c35b476c71f706f0de279edb0ffbdd1cb13deb3471785a9c901",
  hash: "0xe5aab23c7e2bee5b6f73034254d0087290f37d421a5c3eb5237656d2f6100f93",
  logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  miner: "0x954204e369e35950a64b11e717429903b9126bdd",
  mixHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
  nonce: "0x0000000000000000",
  number: 4,
  parentHash: "0x7231dddfbc7058870bcd4ae3e839b1c3023358bf90942cd11d5efe7fa4a91809",
  receiptsRoot: "0x272fd489d84ff7ae29abc235dee6fac37e109520bec0452779828dc29736a41a",
  resLimit: 1561059525,
  resUsed: 1560,
  reward: "12683",
  sha3Uncles: "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
  size: 1502,
  stateRoot: "0x08237d698fd41594ffbc63082eccf956d19e8a9430691f8306cf0e9bf90a5e45",
  timestamp: 1570506171,
  totalDifficulty: 5,
  transactions: ["0xb6dc354f6d9b78ac5a0cebb770ab197bc33c35a64b145397f8a377f51ee8b46f", "0x20694a375523070a1944b5b079f70b156604977532548ca9096c3e0a93eedbd7", "0x9d7cabefb39e32f1eba374cc761157ccb5fd6165c21723941c19a56ac0b8c88d", "0x11f1ebd3dc060865f547e34622f052deedd300d2f797c9f4622408b4a8474a3d"],
  transactionsRoot: "0x6b2a05809135158330e1b8f87487bd9284a5c2d286577e91c0a1d3eb21155bfe",
  uncles: []
}
```

``` javascript
> inb_getBlock(4)

{
  SpecialConsensus: "+QGxWmT4QsWEA8JnAMWEB4TOAMWEC0c1AMWEDwmcAMWEEswDAMWEFo5qAMWEGlDRAMWEHhM4AMWEIdWfAMWEJZgGAMWEKVptAPkBaOtulJURAAAAAAAAAAAAAAAAAAAAAAAAlJVjrCVBL8YlSno/Av8yRsCfA5pF7IGDlJUTEAAAAAAAAAAAAAAAAAAAAAAAlAAAAAAAAAAAAAAAAAAAAAAAAAAA7IGFlJUTMAAAAAAAAAAAAAAAAAAAAAAAlAAAAAAAAAAAAAAAAAAAAAAAAAAA7IGHlJUTUAAAAAAAAAAAAAAAAAAAAAAAlJUTUQAAAAAAAAAAAAAAAAAAAAAA7IGWlJUVAAAAAAAAAAAAAAAAAAAAAAAAlJXNTAv2tfle2ROap8LyE8ROL9T+7IGrlJUXEAAAAAAAAAAAAAAAAAAAAAAAlJUXEQAAAAAAAAAAAAAAAAAAAAAA7IGtlJUXMAAAAAAAAAAAAAAAAAAAAAAAlJUV/r+bf5bbAGhexw3CM3B0HbbA7YIDhJSVkAAAAAAAAAAAAAAAAAAAAAAAAJQAAAAAAAAAAAAAAAAAAAAAAAAAAA==",
  difficulty: 1,
  extraData: "0xd9830108148467696e6288676f312e31302e348664617277696e0000000000000a8946428f4fa1ae354b1a9c5d8bb77473c8dddd2d34c52d90d0cf80251ab67370a03e965ed5323c35b476c71f706f0de279edb0ffbdd1cb13deb3471785a9c901",
  hash: "0xe5aab23c7e2bee5b6f73034254d0087290f37d421a5c3eb5237656d2f6100f93",
  logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  miner: "0x954204e369e35950a64b11e717429903b9126bdd",
  mixHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
  nonce: "0x0000000000000000",
  number: 4,
  parentHash: "0x7231dddfbc7058870bcd4ae3e839b1c3023358bf90942cd11d5efe7fa4a91809",
  receiptsRoot: "0x272fd489d84ff7ae29abc235dee6fac37e109520bec0452779828dc29736a41a",
  resLimit: 1561059525,
  resUsed: 1560,
  reward: "12683",
  sha3Uncles: "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
  size: 1502,
  stateRoot: "0x08237d698fd41594ffbc63082eccf956d19e8a9430691f8306cf0e9bf90a5e45",
  timestamp: 1570506171,
  totalDifficulty: 5,
  transactions: ["0xb6dc354f6d9b78ac5a0cebb770ab197bc33c35a64b145397f8a377f51ee8b46f", "0x20694a375523070a1944b5b079f70b156604977532548ca9096c3e0a93eedbd7", "0x9d7cabefb39e32f1eba374cc761157ccb5fd6165c21723941c19a56ac0b8c88d", "0x11f1ebd3dc060865f547e34622f052deedd300d2f797c9f4622408b4a8474a3d"],
  transactionsRoot: "0x6b2a05809135158330e1b8f87487bd9284a5c2d286577e91c0a1d3eb21155bfe",
  uncles: []
}
```


### Inb_getAccountInfo


Get information about current account including balance, net, etc.
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `inb_getAccountInfo(address)`                    |
| RPC       | `{"method": "inb_getAccountInfo", "params": [string]}` |

#### Examples

``` javascript
> inb.getAccountInfo("0x954204e369e35950a64b11e717429903b9126bdd")

{
  Balance: 88997780000000,
  CodeHash: "xdJGAYb3IzySfn2y3McDwOUAtlPKgic7e/rYBF2FpHA=",
  LastReceivedVoteRewardHeight: 3715,
  Nonce: 4,
  Res: {
    Height: 7,
    StakingValue: 11002220000000,
    Usable: 242048839100,
    Used: 900
  },
  Root: "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
  Stakings: [{
      Hash: "0xafd6d1c7d59b78e357a7d7a354dea49b867ac69a478544f6100cb1dfc31b8f6c",
      LastReceivedHeight: 3715,
      LockHeights: 1296000,
      Received: 0,
      StartHeight: 3715,
      Value: 10000000000000
  }],
  UnStaking: {
    StartHeight: 0,
    Value: 0
  },
  Voted: 11002220000000
}

```
Res: account resources.  
Res.Height: block height of last reset resource.  
Res.StakingValue: number of staking INB.  
Res.Usable: number of resources available  
Res.Used: number of resources used  

stakings: account lock record  
Stakings.Hash: This is the hash that sends the staking transaction , When receive lock reward, data needs to pass in the hash value to confirm that the lock reward is being received.  
Stakings.LastReceivedHeight: block height for the last reward of staking
Stakings.LockHeights: Lock height,there are only the following options:1296000(30 days),3888000(90 days),7776000(180 days),15552000(360 days),31104000(720 days),46656000(1080 days),77760000(1800 days),155520000(3600 days)
Stakings.Received: Received inb rewards  
Stakings.StartHeight: block height of Sending staking transaction  
Stakings.Value: value of staking  

UnStaking:  
UnStaking.StartHeight: Block height of Last unStaking  
UnStaking.Value: Total number of unreceived UnStaking  

Voted: If the account has voted, the value is equal to the amount of stakingValue.  
LastReceivedVoteRewardHeight: The height of the block that received the voting award last time , if no reward has been received, the value is zero.  




### Inb_blockNumber

Get the latest block height
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `inb_blockNumber()`                    |
| RPC       | `{"method": "inb_blockNumber", "params": []}` |

#### Examples

``` javascript
> inb.blockNumber()
224763
```


### Inb_getTransaction

Get the transaction by hash
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `inb_getTransaction(hash)`                    |
| RPC       | `{"method": "inb_getTransaction", "params": [string]}` |

#### Examples

``` javascript
> inb.getTransaction("0xf7b65ea742c6e16789f7b85c8c2c5fabd8be0490705b9d2f3a4b968e4d8e826e")
{
  blockHash: "0x0248c483789f0af00d52110eb8f35f12cc8702a1868774ca00ae9899672170bf",
  blockNumber: 2,
  from: "0x9511000000000000000000000000000000000000",
  hash: "0xf7b65ea742c6e16789f7b85c8c2c5fabd8be0490705b9d2f3a4b968e4d8e826e",
  input: "0x9511000000000000000000000000000000000000",
  nonce: 1,
  r: "0x0",
  s: "0x0",
  to: "0x950d15be8a55af57b9374a53fe30a722d3bf8b62",
  transactionIndex: 0,
  txType: 11,
  v: "0x0",
  value: 12683
}
```


## Vdpos

Insightchain consensus



### Vdpos_getSuperNodesInfo

Get the super node information and votes of the current round super node

| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `vdpos_getSuperNodesInfo()`                    |
| RPC       | `{"method": "vdpos_getSuperNodesInfo", "params": []}` |


``` javascript
> vdpos_getSuperNodesInfo()

[{
    Address: "0x954204e369e35950a64b11e717429903b9126bdd",
    NodeInfo: {
      address: "0x954204e369e35950a64b11e717429903b9126bdd",
      email: "insightchain@xx.com",
      extraData: "",
      id: "40f5c7b507aa0630f18fbc93ea5ebbb6d10a1500a1927beaa67f64d23e7819b18ea6811c08027b78fdb3b3941f1ab4714cf0368390448f77fe6c45018c810b2f",
      image: "www.image.com",
      ip: "192.168.1.118",
      name: "inb1",
      nation: "China",
      port: "30001",
      rewardAccount: "0x954204e369e35950a64b11e717429903b9126bd0",
      website: "www.insightchain.io"
    },
    StakingValue: 1002220000000,
    TimeLimitedStakingValue: 0,
    VotesValue: 1002220000000
}, {
    Address: "0x9587ca9a08d2cc0d26856658a6dc00307fbd04d7",
    NodeInfo: {
      address: "0x9587ca9a08d2cc0d26856658a6dc00307fbd04d7",
      email: "insightchain@xx.com",
      extraData: "",
      id: "94e575d18276ceb679394adaf8af2db1a35efc2577c5344b27f92dc424bbf570e5aeb2de0392f83d80a97b3b65cb002630f04377e13ab7042c2f36ec54cdc4e6",
      image: "www.image.com",
      ip: "192.168.1.118",
      name: "inb2",
      nation: "Japan",
      port: "30002",
      rewardAccount: "",
      website: "www.insightchain.io"
    },
    StakingValue: 0,
    TimeLimitedStakingValue: 0,
    VotesValue: 50000000000
}]
```

### Vdpos_getCandidateNodesInfo

Get the Candidate node information and votes of the current round candidate node

| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `vdpos_getCandidateNodesInfo()`                    |
| RPC       | `{"method": "vdpos_getCandidateNodesInfo", "params": []}` |


``` javascript
> vdpos.getCandidateNodesInfo()

[{
    Address: "0x954204e369e35950a64b11e717429903b9126bdd",
    NodeInfo: {
      address: "0x954204e369e35950a64b11e717429903b9126bdd",
      email: "insightchain@xx.com",
      extraData: "",
      id: "40f5c7b507aa0630f18fbc93ea5ebbb6d10a1500a1927beaa67f64d23e7819b18ea6811c08027b78fdb3b3941f1ab4714cf0368390448f77fe6c45018c810b2f",
      image: "www.image.com",
      ip: "192.168.1.118",
      name: "inb1",
      nation: "China",
      port: "30001",
      rewardAccount: "0x954204e369e35950a64b11e717429903b9126bd0",
      website: "www.insightchain.io"
    },
    StakingValue: 1002220000000,
    TimeLimitedStakingValue: 0,
    VotesValue: 1002220000000
}, {
    Address: "0x9587ca9a08d2cc0d26856658a6dc00307fbd04d2",
    NodeInfo: {
      address: "0x9587ca9a08d2cc0d26856658a6dc00307fbd04d2",
      email: "insightchain@xx.com",
      extraData: "",
      id: "d1128842977e039c8758d2a51ed1da441e76a7b7de22d5b639bf6274c8affbfa08d73f7844a758d02c413a3877c6c1e002b9d86d3373e72c453c6b93742c653e",
      image: "www.image.com",
      ip: "192.168.1.107",
      name: "inb3",
      nation: "USA",
      port: "30003",
      rewardAccount: "",
      website: "www.insightchain.io"
    },
    StakingValue: 0,
    TimeLimitedStakingValue: 0,
    VotesValue: 0
}, {
    Address: "0x9587ca9a08d2cc0d26856658a6dc00307fbd04d7",
    NodeInfo: {
      address: "0x9587ca9a08d2cc0d26856658a6dc00307fbd04d7",
      email: "insightchain@xx.com",
      extraData: "",
      id: "94e575d18276ceb679394adaf8af2db1a35efc2577c5344b27f92dc424bbf570e5aeb2de0392f83d80a97b3b65cb002630f04377e13ab7042c2f36ec54cdc4e6",
      image: "www.image.com",
      ip: "192.168.1.118",
      name: "inb2",
      nation: "Japan",
      port: "30002",
      rewardAccount: "",
      website: "www.insightchain.io"
    },
    StakingValue: 0,
    TimeLimitedStakingValue: 0,
    VotesValue: 50000000000
}]
```

### Vdpos_getLightTokenAccountByAccountAddress


| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `vdpos_getLightTokenAccountByAccountAddress(address)`                    |
| RPC       | `{"method": "vdpos_getLightTokenAccountByAccountAddress", "params": [string]}` |


``` javascript
> vdpos.getLightTokenAccountByAccountAddress("0x954ca253c7a0a4a6d3603d9a931f2be52ea0882b")
{
  Address: "0x954204e369e35950a64b11e717429903b9126bdd",
  LightTokens: [{
      ApproveInfos: [],
      Balance: 100000,
      LT: {
        Address: "0x95d3446665f2417f7928ba38ea4ca9de4920576b",
        Decimals: 4,
        IssuedAccountAddress: "0x954204e369e35950a64b11e717429903b9126bdd",
        IssuedTxHash: "0xd3446665f2417f7928ba38ea4ca9de4920576b80ebc0801abe8d26254844a806",
        Name: "shenshuhang22",
        Owner: "0x954204e369e35950a64b11e717429903b9126bdd",
        PayForInb: 1000000000,
        Symbol: "ssh2222",
        TotalStakings: 0,
        TotalSupply: 100000,
        Type: 1
      },
      LightTokenAddress: "0x95d3446665f2417f7928ba38ea4ca9de4920576b",
      Stakings: [],
      State: 0
  }]
}
```


### Vdpos_getLightTokenBalanceByAddress


| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `vdpos_getLightTokenBalanceByAddress(address,address)`                    |
| RPC       | `{"method": "vdpos_getLightTokenBalanceByAddress", "params": [string,string]}` |


``` javascript
> vdpos.getLightTokenBalanceByAddress("0x954204e369e35950a64b11e717429903b9126bdd","0x95d3446665f2417f7928ba38ea4ca9de4920576b")
"100000"
```


### Vdpos_getLightTokenByAddress


| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `vdpos_getLightTokenByAddress(address)`                    |
| RPC       | `{"method": "vdpos_getLightTokenByAddress", "params": [string]}` |


``` javascript
> vdpos.getLightTokenByAddress("0x95d3446665f2417f7928ba38ea4ca9de4920576b")
{
  Address: "0x95d3446665f2417f7928ba38ea4ca9de4920576b",
  Decimals: 4,
  IssuedAccountAddress: "0x954204e369e35950a64b11e717429903b9126bdd",
  IssuedTxHash: "0xd3446665f2417f7928ba38ea4ca9de4920576b80ebc0801abe8d26254844a806",
  Name: "shenshuhang22",
  Owner: "0x954204e369e35950a64b11e717429903b9126bdd",
  PayForInb: 1000000000,
  Symbol: "ssh2222",
  TotalStakings: 0,
  TotalSupply: 100000,
  Type: 1
}
```


### Vdpos_getLightTokenStakingsByAddress


| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `vdpos_getLightTokenStakingsByAddress(address,address)`                    |
| RPC       | `{"method": "vdpos_getLightTokenStakingsByAddress", "params": [string,string]}` |


``` javascript
> vdpos.getLightTokenStakingsByAddress("0x9587ca9a08d2cc0d26856658a6dc00307fbd04d7","0x95d3446665f2417f7928ba38ea4ca9de4920576b")
[{
    Hash: "0xfd8f6e8975958b798d9d4e2373210125cbf7f7aabfaac0c510e45edcd12facb5",
    LockHeights: 1296000,
    StartHeight: 135,
    Value: 1000
}]
```




## Txpool

The `txpool` API gives you access to several non-standard RPC methods to inspect the contents of the
transaction pool containing all the currently pending transactions as well as the ones queued for
future processing.

### txpool_content

The `content` inspection property can be queried to list the exact details of all the transactions
currently pending for inclusion in the next block(s), as well as the ones that are being scheduled
for future execution only.

The result is an object with two fields `pending` and `queued`. Each of these fields are associative
arrays, in which each entry maps an origin-address to a batch of scheduled transactions. These batches
themselves are maps associating nonces with actual transactions.

Please note, there may be multiple transactions associated with the same account and nonce. This can
happen if the user broadcast mutliple ones with varying gas allowances (or even complerely different
transactions).

| Client  | Method invocation                                                       |
|:-------:|-------------------------------------------------------------------------|
| Go      | `txpool.Content() (map[string]map[string]map[string][]*RPCTransaction)` |
| Console | `txpool.content`                                                        |
| RPC     | `{"method": "txpool_content"}`                                          |

#### Example

```javascript
> txpool.content
{
  pending: {
    0x9516d5032f356960cd3749c31ab34eeff21b3395: {
      806: [{
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x9516d5032f356960cd3749c31ab34eeff21b3395",
        gas: "0x5208",
        gasPrice: "0xba43b7400",
        hash: "0x95953a2d01f55cfe080c0c94150a60105e8ac3d51153058a1f03dd239dd08586",
        input: "0x",
        nonce: "0x326",
        to: "0x9569a91a3cf4be60020fb58b893b7cbb65376db8",
        transactionIndex: null,
        value: "0x19a99f0cf456000"
      }]
    },
    0x955d407e5a0b506e1cb2fae163100b5de01f5193c: {
      34: [{
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x95d407e5a0b506e1cb2fae163100b5de01f5193c",
        gas: "0x44c72",
        gasPrice: "0x4a817c800",
        hash: "0xb5b8b853af32226755a65ba0602f7ed0e8be2211516153b75e9ed640a7d359fe",
        input: "0xb61d27f600000000000000000000000024d407e5a0b506e1cb2fae163100b5de01f5193c00000000000000000000000000000000000000000000000053444835ec580000000000000000000000000000000000000000000000000000000000000000006000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        nonce: "0x22",
        to: "0x9520785200f74861b69c49e4ab32399a71b34f1a",
        transactionIndex: null,
        value: "0x0"
      }]
    }
  },
  queued: {
    0x956a3fc5d6f7d259ebfb4cc2ae75115475e9867c: {
      3: [{
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x956a3fc5d6f7d259ebfb4cc2ae75115475e9867c",
        gas: "0x15f90",
        gasPrice: "0x4a817c800",
        hash: "0x57b30c59fc39a50e1cba90e3099286dfa5aaf60294a629240b5bbec6e2e66576",
        input: "0x",
        nonce: "0x3",
        to: "0x956fb27de7e7370008f5da379f74dd49f5f2f80f",
        transactionIndex: null,
        value: "0x1f161421c8e0000"
      }]
    },
    0x9511bf0459b0c4b2f87f8cebca4cfc26f294b63a: {
      2: [{
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x9511bf0459b0c4b2f87f8cebca4cfc26f294b63a",
        gas: "0x15f90",
        gasPrice: "0xba43b7400",
        hash: "0x3a3c0698552eec2455ed3190eac3996feccc806970a4a056106deaf6ceb1e5e3",
        input: "0x",
        nonce: "0x2",
        to: "0x95a461f25ee6a318bdef7f33de634a67bb67ac9d",
        transactionIndex: null,
        value: "0xebec21ee1da40000"
      }],
      6: [{
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x9511bf0459b0c4b2f87f8cebca4cfc26f294b63a",
        gas: "0x15f90",
        gasPrice: "0x4a817c800",
        hash: "0xbbcd1e45eae3b859203a04be7d6e1d7b03b222ec1d66dfcc8011dd39794b147e",
        input: "0x",
        nonce: "0x6",
        to: "0x9568f3f8c2b42435d6c136757382e4a59436a681",
        transactionIndex: null,
        value: "0xf9a951af55470000"
      }, {
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x9511bf0459b0c4b2f87f8cebca4cfc26f294b63a",
        gas: "0x15f90",
        gasPrice: "0x4a817c800",
        hash: "0x60803251d43f072904dc3a2d6a084701cd35b4985790baaf8a8f76696041b272",
        input: "0x",
        nonce: "0x6",
        to: "0x95b7b4e0ecb095fbd01dffa62010801296a9ac78",
        transactionIndex: null,
        value: "0xebe866f5f0a06000"
      }],
    }
  }
}
```

### txpool_inspect

The `inspect` inspection property can be queried to list a textual summary of all the transactions
currently pending for inclusion in the next block(s), as well as the ones that are being scheduled
for future execution only. This is a method specifically tailored to developers to quickly see the
transactions in the pool and find any potential issues.

The result is an object with two fields `pending` and `queued`. Each of these fields are associative
arrays, in which each entry maps an origin-address to a batch of scheduled transactions. These batches
themselves are maps associating nonces with transactions summary strings.

Please note, there may be multiple transactions associated with the same account and nonce. This can
happen if the user broadcast mutliple ones with varying gas allowances (or even complerely different
transactions).

| Client  | Method invocation                                              |
|:-------:|----------------------------------------------------------------|
| Go      | `txpool.Inspect() (map[string]map[string]map[string][]string)` |
| Console | `txpool.inspect`                                               |
| RPC     | `{"method": "txpool_inspect"}`                                 |

#### Example

```javascript
> txpool.inspect
{
  pending: {
    0x95588a9301b0428d95e6fc3a5024fce8bec12d51: {
      31813: ["0x9575ee30428b2a71c428afa5e89e427905f95f7e: 0 wei + 500000 × 20000000000 gas"]
    },
    0x9565aca4d5fc5b5c859090a6c34d164135398226: {
      563662: ["0x958c1fa64b34db746925c6f8a3dd81128e40355e: 1051546810000000000 wei + 90000 × 20000000000 gas"],
      563663: ["0x95517b1491a0299a44d668473411676f94e97e34: 1051190740000000000 wei + 90000 × 20000000000 gas"],
      563664: ["0x952a7fe169c8f8eee251bb00d9fb6d304ce07d3a: 1050828950000000000 wei + 90000 × 20000000000 gas"],
      563665: ["0x956c4695da477f8c663ea2d8b768ad82cb6a8522: 1050544770000000000 wei + 90000 × 20000000000 gas"],
      563666: ["0x959b148094c50f4d20b01caf21b85edb711574db: 1048598530000000000 wei + 90000 × 20000000000 gas"],
      563667: ["0x95b3bd66770b0d1eecefce090dafee36257538ae: 1048367260000000000 wei + 90000 × 20000000000 gas"],
      563668: ["0x958569500925d53e06dd0993014ad166fd7dd381: 1048126690000000000 wei + 90000 × 20000000000 gas"],
      563669: ["0x95cb4c90477a4b8ff7190b79b524773cbe3be661: 1047965690000000000 wei + 90000 × 20000000000 gas"],
      563670: ["0x95fef5bc94b031407ffe71ae8076ca0fbf190963: 1047859050000000000 wei + 90000 × 20000000000 gas"]
    },
    0x9574e688d7de157c5c0583df424eaab2676ac162: {
      3: ["0x959bc244d798123fde783fcc1c72d3bb8c189413: 30000000000000000000 wei + 85000 × 21000000000 gas"]
    },
    0x958f9d01323e150096650ab989cfecd39d757aec: {
      777: ["0x9579c72690750f079ae6ab6ccd7e7aedc03c7720: 0 wei + 1000000 × 20000000000 gas"]
    },
    0x95916c870cf66967b6510b76c07e9d13a5d23514: {
      2: ["0x956f25199d60982a8f31a8dff4da8acb982e6aba: 26000000000000000000 wei + 90000 × 20000000000 gas"]
    },
    0x950ca4f217e052753614d6b019948824d0d8688b: {
      0: ["0x9510543af39aba0cd09dbb2d50200b3e800a63d2: 1000000000000000000 wei + 50000 × 1171602790622 gas"]
    },
    0x95674fdde714fd979de3edf0f56aa9716b898ec8: {
      70148: ["0x959c55ead9f997f7fa20ebe40fb4649943d7db66: 1000767667434026200 wei + 90000 × 20000000000 gas"]
    }
  },
  queued: {
    0x956000de1578619320aba5e392706b131fb1de6f: {
      6: ["0x9583534d0bcd0186d326c993031311c0ac0d9b2d: 9000000000000000000 wei + 21000 × 20000000000 gas"]
    },
    0x9530608c678e1ac464a8994c3b33e5cdf3497112: {
      6: ["0x9573547e27f8303c87089dc42d9288aa2b9d8f06: 50000000000000000000 wei + 90000 × 50000000000 gas"]
    },
    0x956a3fc5d6f7d259ebfb4cc2ae75115475e9867c: {
      3: ["0x956fb27de7e7370008f5da379f74dd49f5f2f80f: 140000000000000000 wei + 90000 × 20000000000 gas"]
    },
    0x9511bf0459b0c4b2f87f8cebca4cfc26f294b63a: {
      2: ["0x95a461f25ee6a318bdef7f33de634a67bb67ac9d: 17000000000000000000 wei + 90000 × 50000000000 gas"],
      6: ["0x9568f3f8c2b42435d6c136757382e4a59436a681: 17990000000000000000 wei + 90000 × 20000000000 gas", "0x95b7b4e0ecb095fbd01dffa62010801296a9ac78: 16998950000000000000 wei + 90000 × 20000000000 gas"],
      7: ["0x9568f3f8c2b42435d6c136757382e4a59436a681: 17900000000000000000 wei + 90000 × 20000000000 gas"]
    }
  }
}
```

### txpool_status

The `status` inspection property can be queried for the number of transactions currently pending for
inclusion in the next block(s), as well as the ones that are being scheduled for future execution only.

The result is an object with two fields `pending` and `queued`, each of which is a counter representing
the number of transactions in that particular state.

| Client  | Method invocation                             |
|:-------:|-----------------------------------------------|
| Go      | `txpool.Status() (map[string]*rpc.HexNumber)` |
| Console | `txpool.status`                               |
| RPC     | `{"method": "txpool_status"}`                 |

#### Example

```javascript
> txpool.status
{
  pending: 10,
  queued: 7
}
```
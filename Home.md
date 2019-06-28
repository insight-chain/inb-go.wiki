Welcome to the inb-go wiki!




## Management APIs

To offer these APIs over the Ginb RPC endpoints, please specify them with the `--${interface}api`
command line argument (where `${interface}` can be `rpc` for the HTTP endpoint, `ws` for the WebSocket
endpoint and `ipc` for the unix socket (Unix) or named pipe (Windows) endpoint).

For example: `ginb --ipcapi admin,inb,miner --rpcapi inb,web3 --rpc`

* Enables the admin, official DApp and miner API over the IPC interface
* Enables the official DApp and web3 API over the HTTP interface

The HTTP RPC interface must be explicitly enabled using the `--rpc` flag.

Please note, offering an API over the HTTP (`rpc`) or WebSocket (`ws`) interfaces will give everyone
access to the APIs who can access this interface (DApps, browser tabs, etc). Be careful which APIs
you enable. By default Ginb enables all APIs over the IPC (`ipc`) interface and only the `db`, `inb`,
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

Beside the officially exposed DApp API namespaces (`inb`, `shh`, `web3`), Ginb provides the following
extra management API namespaces:

* `admin`: Ginb node management
* `inb`: Ginb main management
* `vdpos`: Consensus management
* `miner`: Miner and DAG management
* `personal`: Account management
* `txpool`: Transaction pool inspection



| [admin](#admin)              | [miner](#miner)                     | [personal](#personal)                    | [inb](#inb)          | [vdops](#vdpos)          |[txpool](#txpool)          |
| :--------------------------- | :---------------------------------- | :--------------------------------------- | :------------------------- | :------------------------- | :------------------------- |
| [addPeer](#admin_addpeer)    | [setExtra](#miner_setextra)         | [ecRecover](#personal_ecrecover)         | [accounts](#accounts) | [getSnapshot](#getSnapshot) |[content](#txpool_content) |
| [datadir](#datadir)          | [setGasPrice](#miner_setgasprice)   | [importRawKey](#personal_importrawkey)   | [getBalance](#getBalance) | [getSuperNodesInfo](#getSuperNodesInfo) | [inspect](#txpool_inspect) |
| [nodeInfo](#admin_nodeinfo)  | [start](#miner_start)               | [listAccounts](#personal_listaccounts)   | [getBlockTransactionCountByHash](#getBlockTransactionCountByHash)   |                                      | [status](#txpool_status)   |
| [peers](#admin_peers)        | [stop](#miner_stop)                 | [lockAccount](#personal_lockaccount)     | [mortgageNet](#mortgageNet)   |                       |                           |
| [setSolc](#admin_setcolc)    | [getHashrate](#miner_gethashrate)   | [newAccount](#personal_newaccount)       | [unmortgageNet](#unmortgageNet)   |                        |                           |
| [startRPC](#admin_startrpc)  | [setInberbase](#miner_setinberbase) | [unlockAccount](#personal_unlockaccount) | [sendTransaction](#sendTransaction)   |                          |                            |
| [startWS](#admin_startws)    |                                     |                                          | [sendVote](#sendVote)  |                          |                        |
| [stopRPC](#admin_stoprpc)    |                                     | [sign](#personal_sign)                   | [getBlock](#getBlock)  |                          |                           |
| [stopWS](#admin_stopws)      |                                     |                                          |                         |                         |                           |
|                              |                                     |                                          |                          |                           |                            |
|                              |                                     |                                          |                         |                          |                           |
|                              |                                     |                                          |                          |                          |                            |
|                              |                                     |                                          |                           |                          |                            |
|                              |                                     |                                          |                          |                          |                           |
|                              |                                     |                                          |                          |                          |                           |
|                              |                                     |                                          |                         |                         |                            |
|                              |                                     |                                          |                          |                           |                            |
|                              |                                     |                                          |                          |                          |                           |
|                              |                                     |                                          |                          |                          |                            |
|                              |                                     |                                          |                         |                          |                            |
|                              |                                     |                                          |                         |                          |                           |
|                              |                                     |                                          |                            |                            |                            |
|                              |                                     |                                          |                            |                            |                            |
|                              |                                     |                                          |                            |                           |                           |
|                              |                                     |                                          |

## Admin

The `admin` API gives you access to several non-standard RPC methods, which will allow you to have
a fine grained control over your Ginb instance, including but not limited to network peer and RPC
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

The `datadir` administrative property can be queried for the absolute path the running Ginb node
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
Ginb node at the networking granularity. These include general information about the node itself as a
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
as participants of the [ÐΞVp2p](https://github.com/ethereum/wiki/wiki/%C3%90%CE%9EVp2p-Wire-Protocol)
P2P overlay protocol, as well as specialized information added by each of the running application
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
would depend on the current – to the user unknown – working directory of Ginb), and returns the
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
* `cors`: [cross-origin resource sharing](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) header to use (defaults to `""`)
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
* `cors`: [cross-origin resource sharing](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) header to use (defaults to `""`)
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


### miner_setInberBase

Sets the inberbase, where mining rewards will go. 

| Client  | Method invocation                                           |
|:-------:|-------------------------------------------------------------|
| Go      | `miner.SetInberbase(common.Address) bool`                   |
| Console | `miner.setInberbase(address)`                               |
| RPC     | `{"method": "miner_setInberbase", "params": [address]}`     |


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
["0x5e97870f263700f46aa00d967821199b9bc5a120", "0x3d80b31a78c30fc628f20b2c89d7ddbf6e53cedc"]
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

At the ginb console, `newAccount` will prompt for a passphrase when 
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
"0x5e97870f263700f46aa00d967821199b9bc5a120"
```

The passphrase can also be supplied as a string.

``` javascript
> personal.newAccount("h4ck3r")
"0x3d80b31a78c30fc628f20b2c89d7ddbf6e53cedc"
```

### personal_unlockAccount

Decrypts the key with the given address from the key store.

Both passphrase and unlock duration are optional when using the JavaScript console.
If the passphrase is not supplied as an argument, the console will prompt for
the passphrase interactively.

The unencrypted key will be held in memory until the unlock duration expires.
If the unlock duration defaults to 300 seconds. An explicit duration
of zero seconds unlocks the key until ginb exits.

The account can be used with `inb_sign` and `inb_sendTransaction` while it is unlocked.
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `personal.unlockAccount(address, passphrase, duration)`                    |
| RPC       | `{"method": "personal_unlockAccount", "params": [string, string, number]}` |

#### Examples

``` javascript
> personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120")
Unlock account 0x5e97870f263700f46aa00d967821199b9bc5a120
Passphrase: 
true
```

Supplying the passphrase and unlock duration as arguments:

``` javascript
> personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120", "foo", 30)
true
```

If you want to type in the passphrase and stil override the default unlock duration,
pass `null` as the passphrase.

```
> personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120", null, 30)
Unlock account 0x5e97870f263700f46aa00d967821199b9bc5a120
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
> personal.sign("0xdeadbeaf", "0x9b2055d370f73ec7d8a03e965129118dc8f5bf83", "")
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
> personal.sign("0xdeadbeaf", "0x9b2055d370f73ec7d8a03e965129118dc8f5bf83", "")
"0xa3f20717a250c2b0b729b7e5becbff67fdaef7e0699da4de7ca5895b02a170a12d887fd3b17bfdce3481f10bea41f45ba9f709d39ce8325427b57afcfc994cee1b"
> personal.ecRecover("0xdeadbeaf", "0xa3f20717a250c2b0b729b7e5becbff67fdaef7e0699da4de7ca5895b02a170a12d887fd3b17bfdce3481f10bea41f45ba9f709d39ce8325427b57afcfc994cee1b")
"0x9b2055d370f73ec7d8a03e965129118dc8f5bf83"
```

## Inb

The inb API manages main functions.

### Inb_accounts

Returns a list of addresses owned by client.

 
| Client    | Method invocation                                                 |
| :-------: | ----------------------------------------------------------------- |
| Console   | `inb_accounts`                      |
| RPC       | `{"method": "inb_accounts", "params": []}` |


#### Example

``` javascript
> inb_accounts
["0x5e97870f263700f46aa00d967821199b9bc5a120"]
```

### Inb_getBalance

Returns the number of most recent block.

params:
1 DATA, 20 Bytes - address to check for balance.
2 QUANTITY|TAG - integer block number, or the string "latest", "earliest" or "pending"

| Client    | Method invocation                                   |
| :-------: | --------------------------------------------------- |
| Console   | `inb_getBalance("0xc94770007dda54cF92009BFF0dE90c06F603a09f","latest")`                             |
| RPC       | `{"method": "inb_getBalance", "params": ["0xc94770007dda54cF92009BFF0dE90c06F603a09f", "latest"],"id":1}` |

#### Example

``` javascript
> inb_blockNumber
  "0xc93" //1206
```

### Inb_getBlockTransactionCountByHash

Returns the number of transactions in a block from a block matching the given block hash.
 
| Client    | Method invocation                                        |
| :-------: | -------------------------------------------------------- |
| Console   | `inb.getBlockTransactionCountByHash("0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238")`                          |
| RPC       | `{"method": "inb.getBlockTransactionCountByHash", "params": ["0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"]}` |

returns:
- integer of the number of transactions in this block.

#### Example

``` javascript
> inb.getBlockTransactionCountByHash("0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238")
  {
  "id":1,
  "jsonrpc": "2.0",
  "result": "0xc" // 11
}
```



### Inb_mortgageNet

Mortgage inb as equivalent net resources for transfer consumption.
 
| Client    | Method invocation                                        |
| :-------: | -------------------------------------------------------- |
| Console   | `inb.mortgageNet(own_address,own_address,value,function)`                          |
| RPC       | `{"method": "inb.mortgageNet", "params": [string,string,int,func]}` |


#### Example

``` javascript
> inb.mortgageNet({from:"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238",to:"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238",value:"100000000000",data:web3.toHex("mortgageNet")})
```


### Inb_unmortgageNet

Return the remaining net to inb at the current exchange rate.
 
| Client    | Method invocation                                        |
| :-------: | -------------------------------------------------------- |
| Console   | `inb.unmortgageNet(own_address,own_address,value,function)`                          |
| RPC       | `{"method": "inb.unmortgageNet", "params": [string,string,int,func]}` |


#### Example

``` javascript
> inb.unmortgageNet({from:"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238",to:"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238",value:"100000000000",data:web3.toHex("unmortgageNet")})
```

### Inb_sendTransaction


Parameters
from: DATA, 20 Bytes - The address the transaction is send from.
to: DATA, 20 Bytes - (optional when creating new contract) The address the transaction is directed to.
gas: QUANTITY - (optional, default: 90000) Integer of the gas provided for the transaction execution. It will return unused gas.
gasPrice: QUANTITY - (optional, default: To-Be-Determined) Integer of the gasPrice used for each paid gas
value: QUANTITY - (optional) Integer of the value sent with this transaction
data: DATA - The compiled code of a contract OR the hash of the invoked method signature and encoded parameters
nonce: QUANTITY - (optional) Integer of a nonce. This allows to overwrite your own pending transactions that use the same nonce.

| Client    | Method invocation                                       |
| :-------: | ---------------------------------------------------     |
| Console   | `inb_sendTransaction(params)`                                 |
| RPC       | `{"method": "inb_sendTransaction", "params": [from:string,to:string,value:int]}` |

#### Example
1 Creates new message call transaction or a contract creation, if the data field contains code.

``` javascript
> inb.sendTransaction({from:"8176e796c45955164d1a4d64993253c8bc51c277",to:"21d6e796c45955164d1a4d64993253c8bc51c277",value:90000000000})
```


2 Register Super Node Information
``` javascript
> inb.sendTransaction({from:"8176e796c45955164d1a4d64993253c8bc51c277",to:"8176e796c45955164d1a4d64993253c8bc51c277",value:0,data:web3.toHex("inb:1:event:declare:7123f4e21691a91207b8188d13a5606c8868ff32341fcca1de9c29be48b36396e2eb584ce2d81f11ef40ce02289978e81599b118a7f515e8999ec31a24500b95~192.168.0.1~8080~ghy~China~beijing~www.image.com~www.baidu.com~774331288@qq.com~name/lgggg-age/200-jobs/dsf22eeeeefsdf")})

```
if you want to be a super-node, you have to fill in the information of your node , with multiple messages separated by `~`

information:
1.nodeid
2.ip
3.port
4.name
5.nation
6.city
7.image-address
8.website
9.email
10.Data provide some other K-V information if you want to store，attributes are separated by `-` and key and value are separated by `/` 



### Inb_sendVote


Vote to a node. When a node has enough votes, the node becomes a super-node.
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `inb_sendVote(address, address, 0, function)`                    |
| RPC       | `{"method": "inb_sendVote", "params": [string, string, int, function]}` |

#### Examples

``` javascript
> inb_sendVote({from:"51d600ad305f7153f8669d54ce22edefc0d5d424",to:"aeba8091e4da4b4c83e894892de946cc2aa968ee",value:0,data:web3.toHex("inb:1:event:vote")})
```

### Inb_getBlock


Returns information about a block by hash.
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `inb_getBlock(hash)`                    |
| RPC       | `{"method": "inb_getBlock", "params": [string]}` |

#### Examples

``` javascript
> inb_getBlock("0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331")

{
  difficulty: 1,
  extraData: "0xd9830108148467696e6288676f312e31302e348664617277696e000000000000f84dc0c0c0845d135630f83f941d255ad06b015930c5a1296ec271d6a1e8abad34942c964f20216a19fba988a76ce86483a0eb1cfc9194a0a554f46b4ce102f006b8dd585c501ee02d31bac080c0c0ab3b692c3e8d8c7989867faafbcb69ec6faf3a1fbc4f0defa172cf6a4a525d5f47fd7320a2ad01cbfb2f7e885b0e5a89ca9767b3608cf636ca67efa0b00c28ad01",
  gasLimit: 3144658,
  gasUsed: 0,
  hash: "0xe03e75e5393535e9112a4178b51e1fefb20096fed212e55b606d2e79beb82706",
  logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  miner: "0x1d255ad06b015930c5a1296ec271d6a1e8abad34",
  mixHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
  nonce: "0x0000000000000000",
  number: 1,
  parentHash: "0x0205113baa7a77013a02df61652f902bb12d47b3c14d1d8f6dcf107754c09581",
  receiptsRoot: "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
  sha3Uncles: "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
  size: 685,
  stateRoot: "0x75a9caaf93fe9aede6dd47935a2baeb6d1571a8041120204f46c48518b50a59a",
  timestamp: 1561548336,
  totalDifficulty: 2,
  transactions: [],
  transactionsRoot: "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
  uncles: []
}
```




## Vdpos

Insightchain consensus

### Vdpos_getSnapshot

When the height of the block chain is an integer multiple of Checkpoint Interval, the mining process takes a snapshot of the current relevant data and state and stores it in the database.
GetSnapshot : Returns a snapshot of the block corresponding to the specified number


| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `vdpos_getSnapshot(int)`                    |
| RPC       | `{"method": "vdpos_getSnapshot", "params": [int]}` |


``` javascript
> vdpos_getSnapshot(5)

{
  LCRS: 5,
  candidates: {
    0x1d255ad06b015930c5a1296ec271d6a1e8abad34: 1,
    0x2c964f20216a19fba988a76ce86483a0eb1cfc91: 1,
    0xa0a554f46b4ce102f006b8dd585c501ee02d31ba: 1
  },
  confirmedNumber: 4,
  confirms: {},
  hash: "0xb37cb228572ffc0333241c12c6f59b876113d84bc774d2b058799d8b9edad91c",
  headerTime: 1561685920,
  historyHash: ["0x0205113baa7a77013a02df61652f902bb12d47b3c14d1d8f6dcf107754c09581", "0xe03e75e5393535e9112a4178b51e1fefb20096fed212e55b606d2e79beb82706", "0x57a1a263e370bb719fc3d4d411357b046429d4cf29e6b249be7ad56702cb22ad", "0x4fda53d5241d2bc2475953737394702de038c62684b5a5c460d8de1845b30dd0", "0xbaab441b59b5163578733121e600a78460539a11ad3de3bd32812e42dcee99aa", "0xb37cb228572ffc0333241c12c6f59b876113d84bc774d2b058799d8b9edad91c"],
  loopStartTime: 1561548336,
  number: 5,
  period: 3,
  punished: {},
  signerPeriod: 3,
  signers: ["0x1d255ad06b015930c5a1296ec271d6a1e8abad34", "0x2c964f20216a19fba988a76ce86483a0eb1cfc91", "0xa0a554f46b4ce102f006b8dd585c501ee02d31ba"],
  tally: {
    0x1d255ad06b015930c5a1296ec271d6a1e8abad34: 1,
    0x2c964f20216a19fba988a76ce86483a0eb1cfc91: 1,
    0xa0a554f46b4ce102f006b8dd585c501ee02d31ba: 1
  },
  voters: {
    0x1d255ad06b015930c5a1296ec271d6a1e8abad34: 0,
    0x2c964f20216a19fba988a76ce86483a0eb1cfc91: 0,
    0xa0a554f46b4ce102f006b8dd585c501ee02d31ba: 0
  },
  votes: {
    0x1d255ad06b015930c5a1296ec271d6a1e8abad34: {
      Candidate: ["0x1d255ad06b015930c5a1296ec271d6a1e8abad34"],
      Stake: 1,
      Voter: "0x1d255ad06b015930c5a1296ec271d6a1e8abad34"
    },
    0x2c964f20216a19fba988a76ce86483a0eb1cfc91: {
      Candidate: ["0x2c964f20216a19fba988a76ce86483a0eb1cfc91"],
      Stake: 1,
      Voter: "0x2c964f20216a19fba988a76ce86483a0eb1cfc91"
    },
    0xa0a554f46b4ce102f006b8dd585c501ee02d31ba: {
      Candidate: ["0xa0a554f46b4ce102f006b8dd585c501ee02d31ba"],
      Stake: 1,
      Voter: "0xa0a554f46b4ce102f006b8dd585c501ee02d31ba"
    }
  }
}
```
Returns the current round of voting information，tally recorded the candidate's address and number of votes，Signers represent all supernodes

### Vdpos_getSuperNodesInfo

Get the node information and votes of the current round super node

| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `vdpos_getSuperNodesInfo()`                    |
| RPC       | `{"method": "vdpos_getSuperNodesInfo", "params": []}` |


``` javascript
> vdpos_getSuperNodesInfo()

[{
    address: "0xa0a554f46b4ce102f006b8dd585c501ee02d31ba",
    city: "beijing",
    data: "{\"name\":\"insight\",\"age\":\"200\"}",
    email: "774331288@qq.com",
    id: "7123f4e21691a91207b8188d13a5606c8868ff32341fcca1de9c29be48b36396e2eb584ce2d81f11ef40ce02289978e81599b118a7f515e8999ec31a24500b95",
    image: "www.image.com",
    ip: "192.168.0.1",
    name: "ghy",
    nation: "China",
    port: "8080",
    vote: 1,
    website: "www.insight.com"
}，
{
    address: "0x8176e796c45955164d1a4d64993253c8bc51c277",
    city: "shanghai",
    data: "{\"name\":\"insight\",\"hobby\":\"miner\",\"jobs\":\"baseketvall\"}",
    email: "insight@insight.com",
    id: "8123f4e21691a91207b8188d13a5606c8868ff32341fcca1de9c29be48b36396e2eb584ce2d81f11ef40ce02289978e81599b118a7f515e8999ec31a24500b95",
    image: "www.image.com",
    ip: "50.15.41.105",
    name: "insight",
    nation: "China",
    port: "60001",
    vote: 2,
    website: "www.insight.com"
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
    0x0216d5032f356960cd3749c31ab34eeff21b3395: {
      806: [{
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x0216d5032f356960cd3749c31ab34eeff21b3395",
        gas: "0x5208",
        gasPrice: "0xba43b7400",
        hash: "0xaf953a2d01f55cfe080c0c94150a60105e8ac3d51153058a1f03dd239dd08586",
        input: "0x",
        nonce: "0x326",
        to: "0x7f69a91a3cf4be60020fb58b893b7cbb65376db8",
        transactionIndex: null,
        value: "0x19a99f0cf456000"
      }]
    },
    0x24d407e5a0b506e1cb2fae163100b5de01f5193c: {
      34: [{
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x24d407e5a0b506e1cb2fae163100b5de01f5193c",
        gas: "0x44c72",
        gasPrice: "0x4a817c800",
        hash: "0xb5b8b853af32226755a65ba0602f7ed0e8be2211516153b75e9ed640a7d359fe",
        input: "0xb61d27f600000000000000000000000024d407e5a0b506e1cb2fae163100b5de01f5193c00000000000000000000000000000000000000000000000053444835ec580000000000000000000000000000000000000000000000000000000000000000006000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        nonce: "0x22",
        to: "0x7320785200f74861b69c49e4ab32399a71b34f1a",
        transactionIndex: null,
        value: "0x0"
      }]
    }
  },
  queued: {
    0x976a3fc5d6f7d259ebfb4cc2ae75115475e9867c: {
      3: [{
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x976a3fc5d6f7d259ebfb4cc2ae75115475e9867c",
        gas: "0x15f90",
        gasPrice: "0x4a817c800",
        hash: "0x57b30c59fc39a50e1cba90e3099286dfa5aaf60294a629240b5bbec6e2e66576",
        input: "0x",
        nonce: "0x3",
        to: "0x346fb27de7e7370008f5da379f74dd49f5f2f80f",
        transactionIndex: null,
        value: "0x1f161421c8e0000"
      }]
    },
    0x9b11bf0459b0c4b2f87f8cebca4cfc26f294b63a: {
      2: [{
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x9b11bf0459b0c4b2f87f8cebca4cfc26f294b63a",
        gas: "0x15f90",
        gasPrice: "0xba43b7400",
        hash: "0x3a3c0698552eec2455ed3190eac3996feccc806970a4a056106deaf6ceb1e5e3",
        input: "0x",
        nonce: "0x2",
        to: "0x24a461f25ee6a318bdef7f33de634a67bb67ac9d",
        transactionIndex: null,
        value: "0xebec21ee1da40000"
      }],
      6: [{
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x9b11bf0459b0c4b2f87f8cebca4cfc26f294b63a",
        gas: "0x15f90",
        gasPrice: "0x4a817c800",
        hash: "0xbbcd1e45eae3b859203a04be7d6e1d7b03b222ec1d66dfcc8011dd39794b147e",
        input: "0x",
        nonce: "0x6",
        to: "0x6368f3f8c2b42435d6c136757382e4a59436a681",
        transactionIndex: null,
        value: "0xf9a951af55470000"
      }, {
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0x9b11bf0459b0c4b2f87f8cebca4cfc26f294b63a",
        gas: "0x15f90",
        gasPrice: "0x4a817c800",
        hash: "0x60803251d43f072904dc3a2d6a084701cd35b4985790baaf8a8f76696041b272",
        input: "0x",
        nonce: "0x6",
        to: "0x8db7b4e0ecb095fbd01dffa62010801296a9ac78",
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
    0x26588a9301b0428d95e6fc3a5024fce8bec12d51: {
      31813: ["0x3375ee30428b2a71c428afa5e89e427905f95f7e: 0 wei + 500000 × 20000000000 gas"]
    },
    0x2a65aca4d5fc5b5c859090a6c34d164135398226: {
      563662: ["0x958c1fa64b34db746925c6f8a3dd81128e40355e: 1051546810000000000 wei + 90000 × 20000000000 gas"],
      563663: ["0x77517b1491a0299a44d668473411676f94e97e34: 1051190740000000000 wei + 90000 × 20000000000 gas"],
      563664: ["0x3e2a7fe169c8f8eee251bb00d9fb6d304ce07d3a: 1050828950000000000 wei + 90000 × 20000000000 gas"],
      563665: ["0xaf6c4695da477f8c663ea2d8b768ad82cb6a8522: 1050544770000000000 wei + 90000 × 20000000000 gas"],
      563666: ["0x139b148094c50f4d20b01caf21b85edb711574db: 1048598530000000000 wei + 90000 × 20000000000 gas"],
      563667: ["0x48b3bd66770b0d1eecefce090dafee36257538ae: 1048367260000000000 wei + 90000 × 20000000000 gas"],
      563668: ["0x468569500925d53e06dd0993014ad166fd7dd381: 1048126690000000000 wei + 90000 × 20000000000 gas"],
      563669: ["0x3dcb4c90477a4b8ff7190b79b524773cbe3be661: 1047965690000000000 wei + 90000 × 20000000000 gas"],
      563670: ["0x6dfef5bc94b031407ffe71ae8076ca0fbf190963: 1047859050000000000 wei + 90000 × 20000000000 gas"]
    },
    0x9174e688d7de157c5c0583df424eaab2676ac162: {
      3: ["0xbb9bc244d798123fde783fcc1c72d3bb8c189413: 30000000000000000000 wei + 85000 × 21000000000 gas"]
    },
    0xb18f9d01323e150096650ab989cfecd39d757aec: {
      777: ["0xcd79c72690750f079ae6ab6ccd7e7aedc03c7720: 0 wei + 1000000 × 20000000000 gas"]
    },
    0xb2916c870cf66967b6510b76c07e9d13a5d23514: {
      2: ["0x576f25199d60982a8f31a8dff4da8acb982e6aba: 26000000000000000000 wei + 90000 × 20000000000 gas"]
    },
    0xbc0ca4f217e052753614d6b019948824d0d8688b: {
      0: ["0x2910543af39aba0cd09dbb2d50200b3e800a63d2: 1000000000000000000 wei + 50000 × 1171602790622 gas"]
    },
    0xea674fdde714fd979de3edf0f56aa9716b898ec8: {
      70148: ["0xe39c55ead9f997f7fa20ebe40fb4649943d7db66: 1000767667434026200 wei + 90000 × 20000000000 gas"]
    }
  },
  queued: {
    0x0f6000de1578619320aba5e392706b131fb1de6f: {
      6: ["0x8383534d0bcd0186d326c993031311c0ac0d9b2d: 9000000000000000000 wei + 21000 × 20000000000 gas"]
    },
    0x5b30608c678e1ac464a8994c3b33e5cdf3497112: {
      6: ["0x9773547e27f8303c87089dc42d9288aa2b9d8f06: 50000000000000000000 wei + 90000 × 50000000000 gas"]
    },
    0x976a3fc5d6f7d259ebfb4cc2ae75115475e9867c: {
      3: ["0x346fb27de7e7370008f5da379f74dd49f5f2f80f: 140000000000000000 wei + 90000 × 20000000000 gas"]
    },
    0x9b11bf0459b0c4b2f87f8cebca4cfc26f294b63a: {
      2: ["0x24a461f25ee6a318bdef7f33de634a67bb67ac9d: 17000000000000000000 wei + 90000 × 50000000000 gas"],
      6: ["0x6368f3f8c2b42435d6c136757382e4a59436a681: 17990000000000000000 wei + 90000 × 20000000000 gas", "0x8db7b4e0ecb095fbd01dffa62010801296a9ac78: 16998950000000000000 wei + 90000 × 20000000000 gas"],
      7: ["0x6368f3f8c2b42435d6c136757382e4a59436a681: 17900000000000000000 wei + 90000 × 20000000000 gas"]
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
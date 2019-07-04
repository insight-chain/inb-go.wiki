Before doing so, make sure you have read about [Geting Started](https://github.com/insight-chain/inb-go/wiki/Geting-Started)  and know how to join the inb network or create a private chain

##  Create your own account and make sure have enough INB


When you are in an INB network, you need an INB account of your own
```shell
> personal.newAccount()
Passphrase: 
Repeat passphrase: 
"0xb85990c3d3f9ff378ac506ef582fb311bde5576e"
```

If you already have your own account and private key, you can skip this step.   
 Note that the INB network is also compatible with the Ethereum net address and private key



If this is a super node, you can wait for him to mine and get a reward to make sure there are enough INB in the account. 
Or you can refer to [configuring the genesis.json](https://github.com/insight-chain/inb-go/wiki/Get-Starting) file to have INB in your account at network startup


##  mortgage
Mortgage INB as equivalent net resources for transfer consumption.  
When your account gets net, you can trade. Every operation consumes net. When it's exhausted, you can't trade unless you mortgage INB again, or you can wait for the next   natural day, all of your mortgaged INB will recalculate the net replenishment to your account at the current exchange rate.  



### example
```shell
> inb.mortgageNet({from:"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238",to:"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238",value:"100000000000",data:web3.toHex("mortgageNet")})

"0xc0546905222a1aee4544992dde0119de6ac1e80b3138b6294f4a076b5143690b"

```

Parameters:  
From and to are both own mortgage account and guarantee that they have enough INB  
Value: number of INB to be mortgaged  
Data: represents that this is a mortgage operation  


## SendTransaction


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


## SendVote


Vote to a node. When a node has enough votes, the node becomes a super-node.
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `inb_sendVote(address, address, 0, function)`                    |
| RPC       | `{"method": "inb_sendVote", "params": [string, string, int, function]}` |

#### Examples

``` javascript
> inb.sendVote({from:"51d600ad305f7153f8669d54ce22edefc0d5d424",to:"aeba8091e4da4b4c83e894892de946cc2aa968ee",value:0,data:web3.toHex("inb:1:event:vote")})
```





## unMortgageNet
Unmortgage will return your mortgaged INB to you and withdraw the corresponding net 


### example
```shell
> inb.unMortgageNet({from:"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238",to:"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238",value:"100000000000",data:web3.toHex("unMortgageNet")})

"0xc0546905222a1aee4544992dde0119de6ac1e80b3138b6294f4a076b5143690b"

```

Parameters:  
From and to are both own unmortgage account and guarantee that they have enough net  
Value: number of INB to be ummortgaged  
Data: represents that this is a unmortgage operation  





## queryAccoutInfo


Get information about current account including balance, net, etc.
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `inb_getAccountInfo(address)`                    |
| RPC       | `{"method": "inb_getAccountInfo", "params": [string]}` |

### Examples

``` javascript
> inb_getAccountInfo("0x03fe99b42106a7532ff55babcda0bfa227e8b553")

{
  Balance: 2.071136478944698e+21,
  CodeHash: "xdJGAYb3IzySfn2y3McDwOUAtlPKgic7e/rYBF2FpHA=",
  Nonce: 5,
  Resources: {
    CPU: {
      MortgagteINB: 0,
      Usableness: 0,
      Used: 0
    },
    Date: "",
    NET: {
      MortgagteINB: 25105000000000,
      Usableness: 3000000000,
      Used: 80800000
    }
  },
  Root: "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421"
}

```


Before doing so, make sure you have read about [Getting Started](https://github.com/insight-chain/inb-go/wiki/Getting-Started)  and know how to join the inb network or create a private chain

##  Create your own account and make sure have enough INB

1INB=100000wei

When you are in an INB network, you need an INB account of your own
```shell
> personal.newAccount()
Passphrase: 
Repeat passphrase: 
"0x955990c3d3f9ff378ac506ef582fb311bde5576e"
```

If you already have your own account and private key, you can skip this step.   


If this is a super node, you can wait for him to mine and get a reward to make sure there are enough INB in the account. 
Or you can refer to [configuring the genesis.json](https://github.com/insight-chain/inb-go/wiki/Getting-Started) file to have INB in your account at network startup


##  sendTransaction

### Staking
Staking INB as equivalent res resources for transfer consumption.  
When your account gets res, you can trade. Every operation consumes res. When it's exhausted, you can't trade unless you staking INB again, or you can wait for the next natural day, all of your staking INB will recalculate the net replenishment to your account at the current exchange rate.  

```shell
> inb.sendTransaction({from:"0x954204e369e35950a64b11e717429903b9126bdd",value:"100000000000",txType:2})

"0xc0546905222a1aee4544992dde0119de6ac1e80b3138b6294f4a076b5143690b"

```

Parameters:  
From is own staking account and guarantee that they have enough INB  
Value: number of staking INB  
txType: 2 for staking



### Ordinary transfer


```shell
> inb.sendTransaction({from:"0x954204e369e35950a64b11e717429903b9126bdd",to:"0x95c27bb5429dfdbf3ed25a193e3e0257b1c2f947",value:"100000000000",txType:1})

"0xc0546905222a1aee4544992dde0119de6ac1e80b3138b6294f4a076b5143690b"

```



### SendVote
vote for candidateNodes,auto use all staking in your account，you can vote for at least one node and at most 10 nodes. 

#### Examples

``` javascript
> inb.sendTransaction({from:"0x9597a6b7adb28dc2f07eb4a5b5288e4c1ee06a47",value:0,txType:5,data:web3.toHex("9575cab9b6d9b6e2e7e905f95a4d7dce98968113,9575cab9b6d9b6e2e7e905f95a4d7dce98968666")})

```

### TimeLimitedStaking
Staking on a regular basis to earn income, the following block heights are optional: days(30、90、180、360、720、1080、1800、3600) * 86400 / 2 (block production interval)

#### Examples

``` javascript
> inb.sendTransaction({from:"9575cab9b6d9b6e2e7e905f95a4d7dce98968113",value:100000000,data:"0x31323936303030","txType":3})

```
if you want timelimitedStaking 1296000 (30 days),you need to convert 1296000 hex to 0x31323936303030 for data.

## Unstaking
Initiate Unstaking resource application


### example
```shell
> inb.sendTransaction({from:"9575cab9b6d9b6e2e7e905f95a4d7dce98968113",value:200000,"txType":4})
"0xc0546905222a1aee4544992dde0119de6ac1e80b3138b6294f4a076b5143690b"

```


## Receive
Receiving Unstaking amount , delay three days after unstaking of the application


### example
```shell
> inb.sendTransaction({from:"0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113",value:0,"txType":7})
"0xc0546905222a1aee4544992dde0119de6ac1e80b3138b6294f4a076b5143690b"

```


## ReceiveLockedAward
When you have a lock record and have voted ,also the last time you received the award is more than seven days, you can send a transaction with the current lock record hash.


### example
```shell
> inb.sendTransaction({from:"954204e369e35950a64b11e717429903b9126bdd",value:0,txType:8,data:"0xc0546905222a1aee4544992dde0119de6ac1e80b3138b6294f4a076b5143690b"})


```


## ReceiveVoteAward
When you have voted and the last time you received the award is more than seven days, you can send the transaction


### example
```shell
> inb.sendTransaction({from:"954204e369e35950a64b11e717429903b9126bdd",to:"954204e369e35950a64b11e717429903b9126bdd",value:0,txType:9})

```

## InsteadMortgage
Staking for others, Only for Staking and the following block heights are optional: days(30、90、180、360、720、1080、1800、3600) * 86400 / 2 (block production interval)


### example
```shell
> inb.sendTransaction({from:"9575cab9b6d9b6e2e7e905f95a4d7dce98968113",to:"959177a12f447616ac02fc0b15cf11165ad71825",value:20000000000,"data":web3.toHex("blockNumber:155520000"),"txType":15})
"0xc0546905222a1aee4544992dde0119de6ac1e80b3138b6294f4a076b5143690b"

```

## Reset
Receive the consumed resources once a day


### example
```shell
> inb.sendTransaction({from:"0x9575cab9b6d9b6e2e7e905f95a4d7dce98968113",value:0,"txType":6})
"0xc0546905222a1aee4544992dde0119de6ac1e80b3138b6294f4a076b5143690b"

```


## queryAccoutInfo


Get information about current account including balance, net, etc.
 
| Client    | Method invocation                                                          |
| :-------: | -------------------------------------------------------------------------- |
| Console   | `inb_getAccountInfo(address)`                    |
| RPC       | `{"method": "inb_getAccountInfo", "params": [string]}` |

### Examples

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
Stakings.LastReceivedHeight: block height for the last reward of staking Stakings.LockHeights: Lock height,there are only the following options:1296000(30 days),3888000(90 days),7776000(180 days),15552000(360 days),31104000(720 days),46656000(1080 days),77760000(1800 days),155520000(3600 days) Stakings.Received: Received inb rewards
Stakings.StartHeight: block height of Sending staking transaction
Stakings.Value: value of staking

UnStaking:
UnStaking.StartHeight: Block height of Last unStaking
UnStaking.Value: Total number of unreceived UnStaking

Voted: If the account has voted, the value is equal to the amount of stakingValue.
LastReceivedVoteRewardHeight: The height of the block that received the voting award last time , if no reward has been received, the value is zero.

##  Print privateKey by keystore and passphrase
```shell
$ ginb privatekey dataPath passphrase
```

```shell
$ ginb privatekey data01/keystore/UTC--2019-09-23T06-28-26.973869108Z--954204e369e35950a64b11e717429903b9126bdd 1
privateKey: 0b64a4705f5562b6465a7128a528ce349d96d45aff3f1f80ffc342db5380cb15
address: 0x954204E369E35950a64b11E717429903b9126bdD
```

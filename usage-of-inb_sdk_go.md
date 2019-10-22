## preparations
```
cd $GOPATH/src
mkdir -p github.com/insight-chain && cd $GOPATH/src/github.com/insight-chain
git clone https://github.com/insight-chain/inb-go.git
git clone https://github.com/insight-chain/inb_sdk.git
cd inb_sdk
vim conf.json
{
  "url": "http://192.168.1.127:6001",
  "privateKeyFile": "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-17T07-08-07.247806464Z--952180cc82c09745a6a0dd338cecc9758619dcea",
  "password" : "1"
}
// In the json file, url is the rpc address of node to be connected, privateKeyFile is the account keystore file path to be operated, and password is the account password.
```
## usage examples of inb_sdk_go

#### 0.Import package and initialization.
```
import (
    "fmt"
    "github.com/insight-chain/inb-go/core/types"
    "github.com/insight-chain/inb_sdk/api"
    "github.com/insight-chain/inb_sdk/sdk-types"
)
var conf *sdk_types.Configure
var txType types.TxType

func init() {
	conf = api.InitConfig()
}
```
#### 1.Create an account and get a private key.

```
privKey, address := api.GenPrivKey()
//privKey:2aabeb3b4419e164114a7cda10e846fb8507559feeda20f2363da30e42f4b864
//address:0x9598eBBcAadb115F91829d43f24eF502c360c15F
```
#### 2.Import the keystore to get the account private key.
```
privKey, address, err := api.KeystoreToPrivateKey(conf)
//privKey:16927473f4d24b40529b55cf67ed64de1d2a5edb709b2bcbcdc0b4dee4e69d2c
//address:0x952180cc82C09745a6A0DD338cECc9758619DCEA
```
#### 3.Send an ordinary transfer transaction.
```
privKey := "16927473f4d24b40529b55cf67ed64de1d2a5edb709b2bcbcdc0b4dee4e69d2c"
fromAddress := "0x952180cc82c09745a6a0dd338cecc9758619dcea"
toAddress := "0x95e7f9263b6d51f49da1ca309d04ebc7b4aad94c"
value := 1000000000
tx, err := api.Ordinary(privKey, fromAddress, toAddress, value)
//0xff8ca980fdebb724d6b81315a0e7a0c8efbb6843886d9aacc49e2687f06c3bd5
```
#### 4.Send a staking transaction to get resources ,the value must be over 100000.
```
privKey := "16927473f4d24b40529b55cf67ed64de1d2a5edb709b2bcbcdc0b4dee4e69d2c"
fromAddress := "0x952180cc82c09745a6a0dd338cecc9758619dcea"
value := 100000
tx, err := api.Staking(privKey, fromAddress, value)
//0xa540f1352ace51d6a806d41071d7c7dd3155255199f1bdd0a5d7813d16463878
```
#### 5.Send an unstaking transaction to initiate unstaking resource application,the value must be over 100000.
```
privKey := "16927473f4d24b40529b55cf67ed64de1d2a5edb709b2bcbcdc0b4dee4e69d2c"
fromAddress := "0x952180cc82c09745a6a0dd338cecc9758619dcea"
value := 100000
tx, err := api.UnStaking(privKey, fromAddress, value)
//0xf59ffa77c0ca97d286da23c35e703cab39148403bbd97fd0f283f803791696c6
```
#### 6.Vote for candidateNodes,auto use all staking in your account,you can vote for at least one node and at most 10 nodes.
```
privKey := "16927473f4d24b40529b55cf67ed64de1d2a5edb709b2bcbcdc0b4dee4e69d2c"
fromAddress := "0x952180cc82c09745a6a0dd338cecc9758619dcea"
toAddress := "0x957c9C2EE36D1eE7B07cFf6aC1Cdd465869D6Ef9"
tx, _ := api.Vote(privKey, fromAddress, toAddress)
//0x90ccdf6def233f6d1484d46bb856c117cc24986b70f44715ee183269b7ad515a
```
#### 7.Stake on a regular basis to earn income, the following block heights are optional:days(30、90、180、360、720、1080、1800、3600) * 86400 / 2 (block production interval)
```
privKey := "45bcf80a984f4907a1ed88577d9181e96389228e1fdc9b03985b23e65df13e82"
fromAddress := "0x957c9C2EE36D1eE7B07cFf6aC1Cdd465869D6Ef9"
value := 1000000000
data := "1000"
tx, _ := api.TimeLimitedStaking(privKey, fromAddress, value, data)
//0x2372224df2530805f4fdfa35174f648218f66c7284ae94a129c5f59918a0d4c0
```
#### 8.Receive Unstaking amount,delay three days after unstaking of the application.
```
privKey := "16927473f4d24b40529b55cf67ed64de1d2a5edb709b2bcbcdc0b4dee4e69d2c"
fromAddress := "0x952180cc82c09745a6a0dd338cecc9758619dcea"
tx, _ := api.Receive(privKey, fromAddress)
```
#### 9.Receive voting award,when you have voted and the last time you received the award is more than seven days, you can send the transaction.
```
privKey := "16927473f4d24b40529b55cf67ed64de1d2a5edb709b2bcbcdc0b4dee4e69d2c"
fromAddress := "0x952180cc82c09745a6a0dd338cecc9758619dcea"
toAddress := "0x957c9C2EE36D1eE7B07cFf6aC1Cdd465869D6Ef9"
tx, _ := api.ReceiveVoteAward(privKey, fromAddress, toAddress)
//0x9e25f3d6d0701c89e058e8b8fd0322b8518432b5e80a202236f4f125a4981152
```
#### 10.When you have a lock record and have voted ,also the last time you received the award is more than seven days, you can send a transaction with the current lock record hash.
```
privKey := "45bcf80a984f4907a1ed88577d9181e96389228e1fdc9b03985b23e65df13e82"
fromAddress := "0x957c9C2EE36D1eE7B07cFf6aC1Cdd465869D6Ef9"
data:= "0x5c93ba113b2336b6e1f0c1aaf311a1bfd2cdbcead01b80e2e1fe09f9d8bc3dab"
tx, _ := api.ReceiveLockedAward(privKey, fromAddress, data)
//0x2466a1a10363fbf758f0ae0df9dde11e8832a5858d6569a6f1e428b826cbb613
```
#### 11.Send a reset transaction to receive the consumed resources once a day.
```
privKey := "16927473f4d24b40529b55cf67ed64de1d2a5edb709b2bcbcdc0b4dee4e69d2c"
fromAddress := "0x952180cc82c09745a6a0dd338cecc9758619dcea"
tx, _ := api.Reset(privKey, fromAddress)
```
#### 12.Get an account banlance.
```
balance := api.GetBalance("0x95e7f9263b6d51f49da1ca309d04ebc7b4aad94c")
//2000000000
```
#### 13.Query the latest block number.
```
blockNum := api.GetBlockNum()
//16276
```
#### 14.Query all transactions in a block.
```
transactions := api.GetBlockTransactions(994)
for _, tx := range transactions {
    fmt.Println(tx) 
}
//0xba604bbb2cfa34205ef916c286d52c41311258fc4e224220b82f6111a90e7176
//0xd7febcba47bda766a9883937a70309e70e5463cf4225eaf22f16c00effefd30d
//0xf50a6680d13fd352026b103218bc3aedcecb0aca7e50f300d062579da9158b57
//0x3cf98db0283a3f08d727245f89348161e7dea05d271fd566b51a0ca4b55388c9
```
#### 15.Query transaction details by transction hash.
```
tx3,isPending,err:= api.GetTransactionByHash("0xba604bbb2cfa34205ef916c286d52c41311258fc4e224220b82f6111a90e7176")
```
#### 16.Get related information of an account.
```
fromAddress := "0x952180cc82c09745a6a0dd338cecc9758619dcea"
accountInfo, err := api.GetAccountInfo(fromAddress)
if err != nil {
	panic(err)
      }
```
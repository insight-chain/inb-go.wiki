## preparations
```
cd $GOPATH/src
mkdir -p github.com/insight-chain && cd $GOPATH/src/github.com/insight-chain
git clone https://github.com/insight-chain/inb-go.git
git clone https://github.com/insight-chain/inb-sdk-go.git
cd inb-sdk-go
```
## usage examples of inb_sdk_go

#### 0.Input the node address.
```
api.InitClient("http://192.168.1.184:6001")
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
privKeyFile := "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-23T08-38-18.294495121Z--957370d3a7a3ffb3df1afd67f0078dce8f96873c"
password := "1"
toAddress := "0x95e7f9263b6d51f49da1ca309d04ebc7b4aad94c"
value := 1000000000
nonce := api.GetNounce("0x957370d3a7a3ffb3df1afd67f0078dce8f96873c")
tx, err := api.Ordinary(nonce,toAddress, value, privKeyFile, password, "")
//0xff8ca980fdebb724d6b81315a0e7a0c8efbb6843886d9aacc49e2687f06c3bd5
```
#### 4.Send a staking transaction to get resources ,the value must be over 100000.
```
privKeyFile := "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-23T08-38-18.294495121Z--957370d3a7a3ffb3df1afd67f0078dce8f96873c"
password := "1"
value := 100000
nonce := api.GetNounce("0x957370d3a7a3ffb3df1afd67f0078dce8f96873c")
tx, err := api.Staking(nonce,value, privKeyFile, password, "")
//0xa540f1352ace51d6a806d41071d7c7dd3155255199f1bdd0a5d7813d16463878
```
#### 5.Send an unstaking transaction to initiate unstaking resource application,the value must be over 100000.
```
privKeyFile := "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-23T08-38-18.294495121Z--957370d3a7a3ffb3df1afd67f0078dce8f96873c"
password := "1"
value := 100000
nonce := api.GetNounce("0x957370d3a7a3ffb3df1afd67f0078dce8f96873c")
tx, err := api.UnStaking(nonce,value, privKeyFile, password, "")
//0xf59ffa77c0ca97d286da23c35e703cab39148403bbd97fd0f283f803791696c6
```
#### 6.Vote for candidateNodes,auto use all staking in your account,you can vote for at least one node and at most 10 nodes.
```
privKeyFile := "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-23T08-38-18.294495121Z--957370d3a7a3ffb3df1afd67f0078dce8f96873c"
password := "1"
toAddress := "0x957c9C2EE36D1eE7B07cFf6aC1Cdd465869D6Ef9"
nonce := api.GetNounce("0x957370d3a7a3ffb3df1afd67f0078dce8f96873c")
tx, _ := api.Vote(nonce,toAddress, privKeyFile, password, "")
//0x90ccdf6def233f6d1484d46bb856c117cc24986b70f44715ee183269b7ad515a
```
#### 7.Stake on a regular basis to earn income, the following block heights are optional:days(30、90、180、360、720、1080、1800、3600) * 86400 / 2 (block production interval)
```
privKeyFile := "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-23T08-38-18.294495121Z--957370d3a7a3ffb3df1afd67f0078dce8f96873c"
password := "1"
value := 1000000000
data := "1296000"
nonce := api.GetNounce("0x957370d3a7a3ffb3df1afd67f0078dce8f96873c")
tx, _ := api.TimeLimitedStaking(nonce,value, data, privKeyFile, password, "")
//0x2372224df2530805f4fdfa35174f648218f66c7284ae94a129c5f59918a0d4c0
```
#### 8.Receive unstaking amount,delay three days after unstaking of the application.
```
privKeyFile := "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-23T08-38-18.294495121Z--957370d3a7a3ffb3df1afd67f0078dce8f96873c"
password := "1"
nonce := api.GetNounce("0x957370d3a7a3ffb3df1afd67f0078dce8f96873c")
tx, _ := api.Receive(nonce,privKeyFile, password, "")
```
#### 9.Receive voting award,when you have voted and the last time you received the award is more than seven days, you can send the transaction.
```
privKeyFile := "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-23T08-38-18.294495121Z--957370d3a7a3ffb3df1afd67f0078dce8f96873c"
password := "1"
toAddress := "0x957c9C2EE36D1eE7B07cFf6aC1Cdd465869D6Ef9"
nonce := api.GetNounce("0x957370d3a7a3ffb3df1afd67f0078dce8f96873c")
tx, _ := api.ReceiveVoteAward(nonce,toAddress, privKeyFile, password, "")
//0x9e25f3d6d0701c89e058e8b8fd0322b8518432b5e80a202236f4f125a4981152
```
#### 10.When you have a lock record and have voted ,also the last time you received the award is more than seven days, you can send a transaction with the current lock record hash.
```
privKeyFile := "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-23T08-38-18.294495121Z--957370d3a7a3ffb3df1afd67f0078dce8f96873c"
password := "1"
nonce := api.GetNounce("0x957370d3a7a3ffb3df1afd67f0078dce8f96873c")
tx, _ := api.ReceiveLockedAward(nonce,privKeyFile, password,"")
//0x2466a1a10363fbf758f0ae0df9dde11e8832a5858d6569a6f1e428b826cbb613
```
#### 11.Send a reset transaction to receive the consumed resources once a day.
```
privKeyFile := "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-23T08-38-18.294495121Z--957370d3a7a3ffb3df1afd67f0078dce8f96873c"
password := "1"
nonce := api.GetNounce("0x957370d3a7a3ffb3df1afd67f0078dce8f96873c")
tx, _ := api.Reset(nonce,privKeyFile, password,"")
```
#### 12.Create a new raw transaction.
```
privKeyFile := "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-23T08-38-18.294495121Z--957370d3a7a3ffb3df1afd67f0078dce8f96873c"
password := "1"
toAddress := "0x9568dbb7f09c38ee29322ccdedf657ec7e4cdd42"
resPayerAddress := "0x953828E2639097f13e52C91339af771B0D0a2a53"  //Paying account
value := 70000
nonce := api.GetNounce("0x957370d3a7a3ffb3df1afd67f0078dce8f96873c")
rawTx, _ := api.NewRawTransaction(nonce,toAddress, resPayerAddress, value, privKeyFile, password, "")
//f87a0d949568dbb7f09c38ee29322ccdedf657ec7e4cdd428301117080820731a0b5cc6ba08a5b1b327351771cc60342769c2fd2cbae97326a162cec36d2397d86a03d31624e14eda4961956a1e73b4901ef59040cd270995a6a4d42d4bf6cd7e2d501d894953828e2639097f13e52c91339af771b0d0a2a53808080
```
#### 13.Sign the raw transaction.
```
rawTx:="f87a0d949568dbb7f09c38ee29322ccdedf657ec7e4cdd428301117080820731a0b5cc6ba08a5b1b327351771cc60342769c2fd2cbae97326a162cec36d2397d86a03d31624e14eda4961956a1e73b4901ef59040cd270995a6a4d42d4bf6cd7e2d501d894953828e2639097f13e52c91339af771b0d0a2a53808080"
resPayerPrivFile := "$GOPATH/src/github.com/insight-chain/data5/keystore/UTC--2019-10-23T08-38-18.294495121Z--957370d3a7a3ffb3df1afd67f0078dce8f96873c"
password := "1"
signRawTx, _ := api.SignPaymentTransaction(rawTx, resPayerPrivFile, password,"")
//0xf8bd0d949568dbb7f09c38ee29322ccdedf657ec7e4cdd428301117080820731a0b5cc6ba08a5b1b327351771cc60342769c2fd2cbae97326a162cec36d2397d86a03d31624e14eda4961956a1e73b4901ef59040cd270995a6a4d42d4bf6cd7e2d501f85a94953828e2639097f13e52c91339af771b0d0a2a53820731a0ad04d6285e236d7ff0eba1f8d996ea902604f6d3d30973a689f932a45e6f5e59a018bdbf6d4c3f536c52af35b6bba0bae9001b285aedbfbbced3e50ecbe49360a6
```
#### 14.Send the signed raw transaction
```
signRawTx:="0xf8bd0d949568dbb7f09c38ee29322ccdedf657ec7e4cdd428301117080820731a0b5cc6ba08a5b1b327351771cc60342769c2fd2cbae97326a162cec36d2397d86a03d31624e14eda4961956a1e73b4901ef59040cd270995a6a4d42d4bf6cd7e2d501f85a94953828e2639097f13e52c91339af771b0d0a2a53820731a0ad04d6285e236d7ff0eba1f8d996ea902604f6d3d30973a689f932a45e6f5e59a018bdbf6d4c3f536c52af35b6bba0bae9001b285aedbfbbced3e50ecbe49360a6"
txHash, _ := api.SendRawTransaction(signRawTx)
//0x3fe5ef5edfe8629e8e78ba3a1f5a3caf7b1ec5394a61204bbcc87801fcd5f486
```
#### 15.Get an account banlance.
```
balance := api.GetBalance("0x95e7f9263b6d51f49da1ca309d04ebc7b4aad94c")
//2000000000
```
#### 16.Query the latest block number.
```
blockNum := api.GetBlockNum()
//16276
```
#### 17.Query all transactions in a block.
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
#### 18.Query transaction details by transction hash.
```
tx3,isPending,err:= api.GetTransactionByHash("0xba604bbb2cfa34205ef916c286d52c41311258fc4e224220b82f6111a90e7176")
```
#### 19.Get related information of an account.
```
fromAddress := "0x952180cc82c09745a6a0dd338cecc9758619dcea"
accountInfo, err := api.GetAccountInfo(fromAddress)
if err != nil {
	panic(err)
      }
```
#### 20.Get transactionReceipt by transction hash.
```
txHash := "0x9c6ff8901553df714c8702b70bec8e9c901c5b54f874b194f57f59e7b4f29e61"
	txReceipt, _ := api.GetTransactionReceiptByHash(txHash)
```
#### 20.Get nonce of an account.
```
nonce := api.GetNounce("0x954204e369e35950a64b11e717429903b9126bdd")
```
# JSON RPC API

[JSON](http://json.org/) is a lightweight data-interchange format. It can represent numbers, strings, ordered sequences of values, and collections of name/value pairs.

[JSON-RPC](http://www.jsonrpc.org/specification) is a stateless, light-weight remote procedure call (RPC) protocol. Primarily this specification defines several data structures and the rules around their processing. It is transport agnostic in that the concepts can be used within the same process, over sockets, over HTTP, or in many various message passing environments. It uses JSON ([RFC 4627](http://www.ietf.org/rfc/rfc4627.txt)) as data format.

## JSON-RPC Endpoint

Default JSON-RPC endpoints:http://localhost:8545

You can start the HTTP JSON-RPC with the `--rpc` flag
```bash
etrue --rpc
```

## The default block parameter

The following methods have an extra default block parameter:

- [etrue_getBalance](#etrue_getbalance)
- [etrue_getCode](#etrue_getcode)
- [etrue_getTransactionCount](#etrue_gettransactioncount)
- [etrue_getStorageAt](#etrue_getstorageat)
- [etrue_call](#etrue_call)

When requests are made that act on the state of ethereum, the last default block parameter determines the height of the block.

The following options are possible for the defaultBlock parameter:

- `HEX String` - an integer block number
- `String "earliest"` for the earliest/genesis block
- `String "latest"` - for the latest mined block
- `String "pending"` - for the pending state/transactions

## API List

|   [etrue](#etrue)   |   [eth](#eth) |
| :------------------: | :-----------------: |
| [protocolVersion](#etrue_protocolVersion)|[protocolVersion](#eth)|
|  [syncing](#etrue_sycning)|[syncing](#eth)|
|         [coinbase](#etrue_coinbase)   | [coinbase](#eth) |
|          [mining](#etrue_mining)    |[mining](#eth)          |
|         [hashrate](#etrue_hashrate) |[hashrate](#eth)         |
|         [gasPrice](#etrue_gasPrice)     |[gasPrice](#eth)         |
|         [accounts](#etrue_accounts)     |[accounts](#eth)         |
|       [blockNumber](#etrue_blockNumber) |[blockNumber](#eth) |
|    [getBalance](#etrue_getBalance)   | [getBalance](#eth) |
|     [getStorageAt](#etrue_getStorageAt)   |[getStorageAt](#eth) |    
|    [getTransactionCount](#etrue_getTransactionCount)   |   [getTransactionCount](#etrue_getTransactionCount)| 
| [getBlockTransactionCount](#etrue_getBlockTransactionCount) |[getBlockTransactionCount](#eth) |
|         [getCode](#etrue_getCode)          | [getCode](#eth)          |
|           [sign](#etrue_sign)           | [sign](#eth)           |
|     [sendTransaction](#etrue_sendTransaction)      | [sendTransaction](#eth)      |
|    [sendRawTransaction](#etrue_sendRawTransaction)    |[sendRawTransaction](#eth)    |
| [sendTrueRawTransaction](#etrue_sendTrueRawTransaction)   | -|
|           [call](#etrue_call)   | [call](#eth)           |
|       [estimateGas](#etrue_estimateGas)        | [estimateGas](#eth)        |
|         [getBlock](#etrue_getBlock)         | [getBlock](#eth)         |
|      [getTransaction](#etrue_getTransaction)      | [getTransaction](#eth)      |
|  [getTransactionReceipt](#etrue_getTransactionReceipt)   |[getTransactionReceipt](#eth)   |
|         [compile](#etrue_compile)          | [compile](#eth)          |
|         [getWork](#etrue_getWork)          | [getWork](#eth)          |
|       [defaultBlock](#etrue_defaultBlock)       |[defaultBlock](#eth)       |
|   [pendingTransactions](#etrue_pendingTransactions) |[pendingTransactions](#eth)| 
|     [committeeNumber](#etrue_committeeNumber)      |-  |
|       [fruitNumber](#etrue_fruitNumber)        |-      |
|     [rewardSnailBlock](#etrue_rewardSnailBlock)     |-     |
|     [snailBlockNumber](#etrue_snailBlockNumber)     |-    |
|       [getCommittee](#etrue_getCommittee)       | -   |
|    [getCommitteeNumber](#etrue_getCommitteeNumber)    | - |
|     [getCurrentState](#etrue_getCurrentState)      |-      |
|         [getFruit](#etrue_getFruit)         |-|
|      [getRewardBlock](#etrue_getRewardBlock)      |- |
|         [getSnall](#etrue_getSnall)         | -     |
|   [snailBlockNumber](#etrue_snailBlockNumber)   |-|
|                            |



## Eth
In order for more developers to participate in the truechain ecosystem and be friendly to developers, truechain is compatible with ethereum. Please refer to the instructions of [ethereum](https://github.com/ethereum/wiki/wiki/JSON-RPC) for detailed rules of use

## Etrue

### etrue_protocolVersion

Returns the current Truechain protocol version.

| Client  | Method invocation                     |
| ------- | ------------------------------------- |
| Console | `etrue.protocolVersion`               |
| RPC     | `{"method": "etrue_protocolVersion"}` |

### etrue_sycning

Returns an object with data about the sync status or `false`

| Client  | Method invocation                      |
| ------- | -------------------------------------- |
| Go      | `etrue.syncing() (interface{}, error`) |
| Console | `etrue.syncing`                        |
| RPC     | `{"method": "etrue_syncing`"}`         |

#### Example

```
> etrue.syncing
{
  currentBlock: 961,
  highestBlock: 7092,
  knownStates: 0,
  pulledStates: 0,
  startingBlock: 0
}
```

### etrue_coinbase

Returns the client coinbase address.

| Client  | Method invocation              |
| ------- | ------------------------------ |
| Console | `etrue.coinbase`               |
| RPC     | `{"method": "etrue_coinbase"}` |

#### Example

```
> etrue.coinbase
"0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6"
```

### etrue_mining

Returns `true` if client is actively mining new blocks.

| Client  | Method invocation            |
| ------- | ---------------------------- |
| Console | `etrue.mining`               |
| RPC     | `{"method": "etrue_mining"}` |

### etrue_hashrate

Returns the number of hashes per second that the node is mining with.

| Client  | Method invocation              |
| ------- | ------------------------------ |
| Console | `etrue.hashrate`               |
| RPC     | `{"method": "etrue_hashrate"}` |

### etrue_gasPrice

Returns the current price per gas in wei.

| Client  | Method invocation              |
| ------- | ------------------------------ |
| Console | `etrue.gasPrice`               |
| RPC     | `{"method": "etrue_gasPrice"}` |

#### Example

```
> etrue.gasPrice
18000000000

```

### etrue_accounts

Returns a list of addresses owned by client.

| Client  | Method invocation              |
| ------- | ------------------------------ |
| Console | `etrue.accounts`               |
| RPC     | `{"method": "etrue_accounts"}` |

#### Example

```
> etrue.accounts
["0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6", "0xaf1dd3a5135bcdd38079927a80c75ad05cfd140b", "0x4a98debf425a2fd4f56ef6674c72c3606b615e75"]

```

### etrue_blockNumber

Returns the number of most recent block.

| Client  | Method invocation                 |
| ------- | --------------------------------- |
| Console | `etrue.blockNumber`               |
| RPC     | `{"method": "etrue_blockNumber"}` |

#### Example

```
> etrue.blockNumber
82917

```

### etrue_getBalance

Returns the balance of the account of given address.integer of the current balance in wei.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getBalance(address)`              |
| RPC     | `{"method": "etrue_startCPUProfile", "params": [string, latest]}` |

#### Example

```
> etrue.getBalance("0xbE7e39Fa0645F6eaf501Ad02318A7fDa5c4DF6C6")
10000000000000000000

```

### etrue_getStorageAt

GetStorageAt returns the storage from the state at the given address, key and
block number. The rpc.LatestBlockNumber and rpc.PendingBlockNumber meta block
numbers are also allowed.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `etrue.getStorageAt(address,key,blockNr) (hexutil.Bytes, error) |
| Console | `etrue.getStorageAt(address, key)`       |
| RPC     | `{"method": "etrue_getStorageAt", "params": [address, key, latest]}` |

#### Example

```
> etrue.getStorageAt("0x295a70b2de5e3953354a6a8344e616ed314d7251","0x0","latest")
"0x0000000000000000000000000000000000000000000000000000000000000000"

```

### etrue_getTransactionCount

GetTransactionCount returns the number of transactions the given address has sent for the given block number

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getTransactionCount(address)`     |
| RPC     | `{"method": "etrue_getTransactionCount", "params": [address, latest]}` |

#### Example

```
> etrue.getTransactionCount("0x295a70b2de5e3953354a6a8344e616ed314d7251")
12

```

### etrue_getBlockTransactionCount

Returns the number of transactions in a block matching the given block number.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getBlockTransactionCountByNumber(number)` |
| RPC     | `{"method": "etrue_getBlockTransactionCountByNumber", "params": [string]}` |

#### Example

```
> etrue.getBlockTransactionCount(12)
10
> etrue.getBlockTransactionCount("0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238")
10

```

### etrue_getCode

Returns code at a given address.
Divided into ordinary account and contract account address
Ordinary account return "0x"
Where the contract account returns the binary code

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getCode(address)`                 |
| RPC     | `{"method": "etrue_getCode", "params": [address, latest]}` |

#### Example

```
> etrue.getCode("0xB824adf0Bad5E49bB214922F4499bD2cf08ef519")
"0x"

```

### etrue_sign

The sign method calculates an Ethereum specific signature with: sign(keccak256("\x19Ethereum Signed Message:\n" + len(message) + message))).

By adding a prefix to the message makes the calculated signature recognisable as an Truechain specific signature. This prevents misuse where a malicious DApp can sign arbitrary data (e.g. transaction) and use the signature to impersonate the victim.

Note the address to sign with must be unlocked.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.sign(address,message)`            |
| RPC     | `{"method": "etrue_sign", "params": [address, message]}` |

#### Example

```
> personal.unlockAccount("0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6")
Unlock account 0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6
Passphrase: 
true
> etrue.sign("0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6","0xdeadbeaf")
"0x0d7d2150b38dc30ba0aa8db9171abb1bd31b6cf39f4edf2b93de0a2b6ba05a81034aa81b462fb5b8b09c74dba29172c9ad098607d7898a3aa8412b40ef2686841b"

```

### etrue_sendTransaction

Creates new message call transaction or a contract creation, if the data field contains code.

params:

Object - The transaction object
from: DATA, 20 Bytes - The address the transaction is send from.
to: DATA, 20 Bytes - (optional when creating new contract) The address the transaction is directed to.
gas: QUANTITY - (optional, default: 90000) Integer of the gas provided for the transaction execution. It will return unused gas.
gasPrice: QUANTITY - (optional, default: To-Be-Determined) Integer of the gasPrice used for each paid gas
value: QUANTITY - (optional) Integer of the value sent with this transaction
data: DATA - The compiled code of a contract OR the hash of the invoked method signature and encoded parameters. For details see Truechain Contract ABI
nonce: QUANTITY - (optional) Integer of a nonce. This allows to overwrite your own pending transactions that use the same nonce.
fee: QUANTITY - (optional when transaction need fee )  Integer of the fee sent with this transaction.
payment: DATA, 20 Bytes - (optional when someone else pay for transaction gas) The address the transaction is gas payment.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.sendTransaction(params)`          |
| RPC     | `{"method": "etrue_sendTransaction", "params": [params]}` |

#### Example

```
> personal.unlockAccount("0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6")
Unlock account 0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6
Passphrase: 
true
> etrue.sendTransaction({"from":"0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6","to":"0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6","value":"1000000000000000"})
"0xcf3d3adb9a6b875e3adb966bc436a963f689f9dbf2ea18a3955fed263d865dd1"

```

### etrue_sendRawTransaction

SendRawTransaction will add the signed transaction to the transaction pool.
The sender is responsible for signing the transaction and using the correct nonce.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.sendRawTransaction(params)`       |
| RPC     | `{"method": "etrue_sendRawTransaction", "params": [params]}` |

### etrue_sendTrueRawTransaction

SendTrueRawTransaction will add the signed(sender signed and payment signed) transaction to the transaction pool.
The sender and payment all are responsible for signing the transaction and using the correct nonce.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.sendTrueRawTransaction(params)`       |
| RPC     | `{"method": "etrue_sendTrueRawTransaction", "params":[params]}`|

#### Example

```
> etrue.sendTrueRawTransaction({see above})
"0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331"
```

### etrue_call

Call executes the given transaction on the state for the given block number.
It doesn't make and changes in the state/blockchain and is useful to execute and retrieve values.

Parameters
Object - The transaction call object
from: DATA, 20 Bytes - (optional) The address the transaction is sent from.
to: DATA, 20 Bytes - The address the transaction is directed to.
gas: QUANTITY - (optional) Integer of the gas provided for the transaction execution. etrue_call consumes zero gas, but this parameter may be needed by some executions.
gasPrice: QUANTITY - (optional) Integer of the gasPrice used for each paid gas
value: QUANTITY - (optional) Integer of the value sent with this transaction
data: DATA - (optional) Hash of the method signature and encoded parameters. For details see Truechain Contract ABI
QUANTITY|TAG - integer block number, or the string "latest", "earliest" or "pending", see the default block parameter

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.call(params)`                     |
| RPC     | `{"method": "etrue_call", "params": [params]}` |

#### Example

```
> etrue.call({"to":"0x199e7f5314d01c19fa19f220bb19f5b55d26dc33"})
"0x"
```

### etrue_estimateGas

Generates and returns an estimate of how much gas is necessary to allow the transaction to complete. The transaction will not be added to the blockchain. Note that the estimate may be significantly more than the amount of gas actually used by the transaction, for a variety of reasons including EVM mechanics and node performance.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.estimateGas(options)`             |
| RPC     | `{"method": "etrue_estimateGasl", "params": [options]}` |

#### Example

```
> etrue.estimateGas({"from":"0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6"})
53000

```

### etrue_getBlock

Returns information about a block by hash or number

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getBlock(hash/number)`         |
| RPC     | `{"method": "etrue_getBlock", "params": [hash/number]}`|

#### Example

```
> etrue.getBlock(2)
{
  SnailHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
  SnailNumber: "0x0",
  difficulty: 0,
  extraData: "0x",
  gasLimit: 21977111,
  gasUsed: 0,
  hash: "0xe3af910ef0b1e6385f44b03a88bfa91ae2e6c4409e275151a4fb46670db5c798",
  logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  number: 2,
  parentHash: "0x3247a1fff229e6a3b5f9d48e1dd4f534d59bedc83b8c62f034df7e4421da3392",
  receiptsRoot: "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
  signs: [{
      result: 1,
      sign: "0x2575eb8dc39067c35cabc2a803215a93857e5ba63f70b571b188fb5e34c4020863e84ff448ef5cef0bb7a379c50c8a27e30a63ab73714be4ef66ed7402f36f7c01"
  }],
  size: 572,
  stateRoot: "0x47e15682f9a8bad160ae6c983327f7ecf0dc319e35362f7c7a23825f713f9202",
  timestamp: 1544147499,
  transactions: [],
  transactionsRoot: "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421"
}

> etrue.getBlock("0xe3af910ef0b1e6385f44b03a88bfa91ae2e6c4409e275151a4fb46670db5c798")
{
  SnailHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
  SnailNumber: "0x0",
  difficulty: 0,
  extraData: "0x",
  gasLimit: 21977111,
  gasUsed: 0,
  hash: "0xe3af910ef0b1e6385f44b03a88bfa91ae2e6c4409e275151a4fb46670db5c798",
  logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  number: 2,
  parentHash: "0x3247a1fff229e6a3b5f9d48e1dd4f534d59bedc83b8c62f034df7e4421da3392",
  receiptsRoot: "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
  signs: [{
      result: 1,
      sign: "0x2575eb8dc39067c35cabc2a803215a93857e5ba63f70b571b188fb5e34c4020863e84ff448ef5cef0bb7a379c50c8a27e30a63ab73714be4ef66ed7402f36f7c01"
  }],
  size: 572,
  stateRoot: "0x47e15682f9a8bad160ae6c983327f7ecf0dc319e35362f7c7a23825f713f9202",
  timestamp: 1544147499,
  transactions: [],
  transactionsRoot: "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421"
}

```

### etrue_getTransaction

Returns the information about a transaction requested by transaction hash

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getTransaction(hash)`             |
| RPC     | `{"method": "etrue_getTransaction", "params": [hash]}` |

### etrue_getTransactionReceipt

Returns the receipt of a transaction by transaction hash.
Note That the receipt is not available for pending transactions.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getTransactionReceipt(hash)`      |
| RPC     | `{"method": "etrue_getTransactionReceipt", "params": [hash]}` |

#### Example

```
> etrue.getTransactionReceipt("0x389f4ea234928502ab7a3066593a810aa9a03957b806527dfba5c55d67cbf427")
{
  blockHash: "0x5c60cb0ad195b9c35bfb5f4efb2d97bf5d0b91ae05d1072167613e9b1c892454",
  blockNumber: 1022,
  contractAddress: null,
  cumulativeGasUsed: 21000,
  from: "0xb824adf0bad5e49bb214922f4499bd2cf08ef519",
  gasUsed: 21000,
  logs: [],
  logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  status: "0x1",
  to: "0xb42669609d9932f89c16c7c1803cb03130a7b193",
  transactionHash: "0x389f4ea234928502ab7a3066593a810aa9a03957b806527dfba5c55d67cbf427",
  transactionIndex: 0
}
```

### etrue_compile

Returns a list of available compilers in the client.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.compile`                          |
| RPC     | `{"method": "etrue_compile", "params": []}` |

#### Example

```
> etrue.compile
{
  lll: function(),
  serpent: function(),
  solidity: function()
}

```

### etrue_getWork

GetWork returns a work package for external miner. The work package consists of 3 strings
result[0], 32 bytes hex encoded current block header pow-hash
result[1], 32 bytes hex encoded seed hash used for DAG
result[2], 32 bytes hex encoded boundary condition ("target"), 2^256/difficulty

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getWork`                          |
| RPC     | `{"method": "etrue_getWork", "params": []}` |

#### Example

```
> etrue.compile
{
  lll: function(),
  serpent: function(),
  solidity: function()
}

```

### etrue_defaultBlock

Return latest block marking

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.defaultBlock`                     |
| RPC     | `{"method": "etrue_defaultBlock", "params": []}` |

#### Example

```
> etrue.defaultBlock
"latest"

```

### etrue_PendingTransactions

PendingTransactions returns the transactions that are in the transaction pool
and have a from address that is one of the accounts this node manages.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.PendingTransactions`              |
| RPC     | `{"method": "etrue_PendingTransactions", "params": []}` |

#### Example

```
> etrue.pendingTransactions
[]
```

### etrue_committeeNumber

Return the current number of sessions of the committee

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.committeeNumber`                  |
| RPC     | `{"method": "etrue_committeeNumber", "params": []}` |

#### Example

```
> etrue.committeeNumber
41
```

### etrue_fruitNumber

Returns the height of the current fruit

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.fruitNumber`                      |
| RPC     | `{"method": "etrue_fruitNumber", "params": []}` |

#### Example

```
> etrue.fruitNumber
477899
```

### etrue_rewardSnailBlock

RewardSnailBlock return the latest snail block rewarded.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.rewardSnailBlock`                 |
| RPC     | `{"method": "etrue_rewardSnailBlock", "params": []}` |

#### Example

```
> etrue.rewardSnailBlock
{
    beginFruitNumber: "0x312e",
    difficulty: "0x2934",
    endFruitNumber: "0x3169",
    extraData: "0xd98209008667657472756588676f312e31302e34856c696e7578",
    fruitDifficulty: "0x64",
    fruits: ["0xa632b2a2cb8dbea61af5c4061b506013f262c4fcdae6cfcd4539d4fb8d135295", "0x53e280a0f4566a2a9bc12faec2991059ffd993284e1688b563b95845db0d9d49", "0x82282660c6b20d778dd1c1667f4fc6bf6c29a38d17a53fc7ba638f4b950e1da8", "0xcc30df9962ea9cd0184a1a3a4076198b6936d7c79b3025521fc0b787808b9a69", "0xba1645a82012600e80f3d396da15826152e45c23b25386ac9c828855ef879fc8", "0x5ad1f91b6b40a386f2a06d6478c60395c70f484947de0491f4bd7c0e717472da", "0xb93179ddf6004f7f4a7a1a97e278a4c29170f3bb07cf7b41163f16b33d634898", "0xfbbf8ee6385b4102edfa8a539b91c83e7be2c0aa9a1487e465c6c20fe081d94b", "0x2bea7825294cdebf9b593bb9271d6d4c051111f470b7719f0b23f8d75ee450a8", "0x6123b3a6685f0e92f32d05ee437ed0df2f6a3e79a6af43964495c67e8d1f0dd3", "0xaeb33d2c1eca870093bb9f1f99e67c13411fdddaa598ca12ad1ede94c50ed2ad", "0x1df10f96d711eb500d9a2c5377ca5dbf2dbbe16df9f3faac12159e83a4b53847", "0xbbbf861be37e70d07eec9376d30db13c1704d2517d5cc312fe66b0027a27b65e", "0xf8ba7c14737c7bee419614ad7e2c9bb1ede9efe3cbe6f158d88cc8599c5d7a0b", "0x5258d8a47c1bea863b31cca6b3862da2e57fb752868358837a28fb32fb5c7864", "0xc965f1ba667f88a4370f7f40ee9090a1c66a66c2a58136b1e3653521f7892525", "0xe936d14ef8688abc507e147de72a65f83347273dce93dd19f3b2d55a1d9abe8f", "0xa8d6040922b821164902a6a33196802dc94feabcc3f82fe765c1d88bed96d662", "0x30f1f6c414afc24e4ffd1abf7757f583cca31fe187b7184630e8f1ca5dc52f9d", "0x4e5225be5985de4b6f7a64173d79277d725d236d0448d4d75076aa3ed6e7fa56", "0x7bd8b912b1e4bbc3fd4c73bde1767f5fe14f86c6b3cb041b317f6ce6f06cd542", "0xbc77f4d7e1e49f8afc8aa7d596f3d7981b5abe96d4d4a54a7d7a1010244f79b1", "0xde7998ff1ad4f9871b730d0e720d00153a2c93914d9a16acdad39765f384891f", "0xf91977e68d726fa08ded0407e0b5d590a85e1768261a9f952e236ed225dbcc75", "0x81fb25e55f5ccadca129b3b171c31e246aa00fe6bbf296436cfd70fb0e08c1a3", "0x6b49f2bc587371714436ce122cc137aaf750f394ca3bcf73659960a7b4f571f1", "0xfd13f6b303f6c6e756bd565d3ca42528e0c8de3aaa770775bc9a099361b3dfb6", "0x7d5225d125a763a5ae11470025ba9f3b1d68746786ebd384392d0784017be3b9", "0xb00a74429a42fdc7e407ff38c3a41f10e93709592cf244b861d8cef850cc8927", "0x90832895a34142519811238c7c115ac2f82f3e2bdf320f9a89ea3cc1fa16a8b3", "0x093e1df98b9a55add7da1381402adc8658e35e8d883595f3bc569f056af5ce03", "0x0c6c129571db51f9eaeec3bda70bcb817ab6d09367c33fb013fb09b8388b2c6a", "0x136f55cc75bb589a2abd9cb093c372c6c581ab30c89404f5384418caf6c5fabc", "0x6a5b44ad24be50f63e082e3cb64c804450cfd5a9813c5bb86b2daf1596b0db3d", "0x74e2f61da5829be385aaf3446e4e29a9d1269742c69885fc9188e84187e07a9e", "0x651921c1da81d4b0969796910593323c3b0b60ca816f2a938fb0d7bcb562f596", "0xc42a9d609c0bac5b1d91fdca1da86be796902b7be1990bde3a711d720eb0e367", "0x0dc661bf73cbd9b83b56a1122d7edb431993b3271e8d6ed17467130ca432816f", "0xc88d51e6a04362f45f0b8a550b33a468ae958f2018e143a295b6b867707688d9", "0xe0722964ee80138d3d16a7bb13c10b4c472ff6685244b884b6ab906ff38cf6ae", "0x9f46ce3f8d225182b09047d0c0f0e01085bbb51fb1bdd194cd0155e7543ceb2b", "0x46fc7058e2b154740d0c049e6d9730dad9dd1a45a33ddc9d9ef89ac32bbfe1f4", "0xdba7a8c2b4d90c4e2a04c7f500deeacd80670cffab96f4df01574f965a978418", "0xdc72664ddf9fd72554ea3a23bc2ec5c84a9d893a6cec0488ab9a138c30bc3e46", "0x5cdd96b3ea923246887057ededac7e5fd443b7acab2e4969195d6b2b206c80d4", "0xf8b785b944cf4d2ec01b553a9fe6c2821565496aec04601a11e5dbed47eeae6a", "0x788b53e9fb263765c91b539085d15a125649275d82ca5a7f9763039c473492e9", "0x1409fa39b9c5cb2275c53c13caf63551fdb42dfb37016d60459dd119ecbeecd2", "0x84542b65c9e5280f60bac640ce90807abae1a1fcaa66452c6d65035ac73eaf10", "0x4e0b52178228ed76ebeddb207ad8b736a36ae18c04bf2c9bf4658aba7b2e58a6", "0x6b7f21f8f28b99df7019ccf3713d948bd7ad0c333682fe3218cd8040d3f4c6b7", "0x416e7a921069bcd44aa1c9e1e71908ea84b455ba4fe3a780e54ae3d5d9bb75d6", "0x47dabc583d57ad3a76c6f92fcda8ef339809ba3dbb0d8abeff559bf80eaec92a", "0x243db458d30bbf33f8bb363b86373523a53bf6020609c753a88018cbff2cab57", "0xb6c52f12fc0f6d2505e425a7e0800d19ef2bb364f34024a5c3bd004ea37bbe2b", "0xd325781116caef391b51c25b360e8b3d6555277655ed26d9ab7767250304ce54", "0xda3eddfaeda14df7e4b764981aef139e7a89250d24a6bec2451db1615a65678e", "0x160259fc30aabae838bd1ef16f8901caeea8cea856ec60d18b340429d75e02a8", "0x27a87a5f3728a7b96efbc8c4ccbcdd9238b8b35ecdc85f171dcde05f1a244324", "0x21fba42ad5a1f5a45dadb70086485f1c97289d7dc8de49eebf490f53ff230dd7"],
    hash: "0xf81745232836e516bc1b4f6297ea39739b8335d8ac34503cf6378b0d9dcd3426",
    miner: "0x04d2252a3e0ca7c2aa81247ca33060855a34a808",
    mixHash: "0x000046d43e8286cf44b3c3e07c810646dc04c210268800a7ce005218663bf35b",
    nonce: "0x78b361ba385128ed",
    number: "0xd1",
    parentHash: "0x530de9d24cb1c49faac6f70ad6e52119026e6ad5af397895a27e7e68ca302b76",
    sha3Uncles: "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
    size: "0xe3bf",
    timestamp: "0x5be95387",
    uncles: []
}
```

### etrue_snailBlockNumber

SnailBlockNumber returns the block number of the snailchain head.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.snailBlockNumber`                 |
| RPC     | `{"method": "etrue_snailBlockNumber", "params": []}` |

#### Example

```
> etrue.snailBlockNumber
7512
```

### etrue_getCommittee

Returns information about the specified session of the committee

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getCommittee(number)`             |
| RPC     | `{"method": "etrue_getCommittee", "params": [number]}` |

#### Example

```
> etrue.getCommittee(41)
{
  beginNumber: 475537,
  beginSnailNumber: 7189,
  endSnailNumber: 7368,
  id: 41,
  memberCount: 4,
  members: [{
      PKey: "04a3e174523b1054e14f123580bce258745e65591c2a4ee44764e55eb87a3782c9920d306e6121d4f10f8726800497ad9ca5a0bfdfe0832779dbaf7b95b3bf0111",
      coinbase: "0x76ea2f3a002431fede1141b660dbb75c26ba6d97"
  }, {
      PKey: "04f67ab0cd48f626da89c718bcd909a04dea393d632d3191891539ef2f5ff6bb1e5d340ebe94cb6d9126b26e1ec64bb4783e9e8ddf31346b53d651d15eb226142e",
      coinbase: "0x831151b7eb8e650dc442cd623fbc6ae20279df85"
  }, {
      PKey: "04b82f569c74364daf1767b251608950ac49c83256f5dcde771255919c8c8489da550a5c24dcfc8a735b335dff5715ca424672c81bb10e5a55ddac5204f38ab94c",
      coinbase: "0x1074f7deccf8c66efcd0106e034d3356b7db3f2c"
  }, {
      PKey: "0490bc06f4e4e5af179ea599b0793282070b9abd023a283cdda9b4edf3e596996f32843d37dcb1c3ee3dfebfe05d03dc13cfa19abe7b88a259619ea233d63778f8",
      coinbase: "0xd985e9871d1be109af5a7f6407b1d6b686901fff"
  }]
}
```

### etrue_getCommitteeNumber

Return Committees number of blockNumber

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getCommitteeNumber(number)`       |
| RPC     | `{"method": "etrue_getCommitteeNumber", "params": [number]}` |

#### Example

```
> etrue.getCommitteeNumber(2)
```

### etrue_getCurrentState

Returns the current membership of the committee

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getCurrentState()`                |
| RPC     | `{"method": "etrue_getCurrentState", "params": [number]}` |

#### Example

```
> etrue.getCurrentState()
null
```

### etrue_getFruit

Returns the specified fruit information

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getFruit(number)`                 |
| RPC     | `{"method": "etrue_getFruit", "params": [number]}` |

#### Example

```
> etrue.getFruit(6)
{
  difficulty: "0x4e20",
  extraData: "0xd98209008667657472756588676f312e31302e34856c696e7578",
  fastHash: "0x8597125fd0f47fa439120ebe74b4c351f5b7c5cc6a1caafdb4c00c8b75454941",
  fastNumber: 6,
  fruitDifficulty: "0x64",
  hash: "0x2634dd54c2e3a391b986ab8966373d1fe5b9d808244d52e141cf26124d9a2714",
  miner: "0x1074f7deccf8c66efcd0106e034d3356b7db3f2c",
  mixHash: "0x1819250f9a0c71736da23f43c7f25fbd0087bd375bdc83d4dc8a7343e23d2586",
  nonce: "0x049e8f65e6e153ff",
  number: "0x1",
  sha3Uncles: "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
  signs: 3,
  size: "0x3b7",
  timestamp: "0x5be53627"
}
```

### etrue_getRewardBlock

GetRewardBlock return the fast block position where the given snail block is rewarded.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getRewardBlock(number)`           |
| RPC     | `{"method": "etrue_getRewardBlock", "params": [number]}` |

#### Example

```
> etrue.getRewardBlock(11)
```

### etrue_getSnail

Returns the requested snail block. When blockNr is -1 the chain head is returned.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.getSnail(number)`                 |
| RPC     | `{"method": "etrue_getSnail", "params": [number]}` |

#### Example

```
> etrue.getSnail(1)
etrue.getSnail(1)
{
  beginFruitNumber: 1,
  difficulty: 256,
  endFruitNumber: 60,
  extraData: "0xda8209018667657472756588676f312e31302e338664617277696e",
  fruitDifficulty: 50,
  fruits: 60,
  hash: "0xb0c1cd521377ba71784573af8b50192c0319fada9d5d381109ea2467c1e2c6c0",
  miner: "0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6",
  mixHash: "0x00974c04ddfe45ae0519128a5926d478ee16d2556af6013b61b3c2723c8c0b94",
  nonce: "0x7b2d50ad27c3ec29",
  number: 1,
  parentHash: "0x5b445e49ca5b67eeca43a46420d6400a9ba90a3a3520927114d7d734683fa0e2",
  sha3Uncles: "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
  size: 45220,
  timestamp: 1544164238,
  uncles: []
}

```

### etrue_snailBlockNumber

SnailBlockNumber returns the block number of the snailchain head.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `etrue.snailBlockNumber`                 |
| RPC     | `{"method": "etrue_snailBlockNumber", "params": []}` |

#### Example

```
> etrue.snailBlockNumber
227
```


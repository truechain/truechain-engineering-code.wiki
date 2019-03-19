The APIs supported by Truechain are mainly based on function modules: admin, miner, personal, etc. These APIs are provided using JSON-RPC.

## Enabling the management APIs

Getrue comes with a JavaScript console that supports all of the APIs described here. To provide these APIs through Getrue RPC, specify them with the --${interface}api command line argument. Where ${interface} can be HTTP rpc, WebSocket ws and Unix socket ipc or Windows pipe

For example: getrue --ipcapi admin, etrue,miner --rpc api etrue,web3 --rpc

1. Enable administrators, official DApp and miner APIs via IPC interface
2. Enable official DApp and web3 API via HTTP interface

The HTTP RPC interface must be explicitly enabled using the `--rpc` flag.

Please note, offering an API over the HTTP (`rpc`) or WebSocket (`ws`) interfaces will give everyone access to the APIs who can access this interface (DApps, browser tabs, etc). Be careful which APIs you enable. By default Getrue enables all APIs over the IPC (`ipc`) interface and only the `db`, `etrue`, `net` and `web3` APIs over the HTTP and WebSocket interfaces.

To determine which APIs an interface provides, the `modules` JSON-RPC method can be invoked. For example over an `ipc` interface on unix systems:

```
echo '{"jsonrpc":"2.0","method":"rpc_modules","params":[],"id":1}' | nc -U $datadir/getrue.ipc
```

will give all enabled modules including the version number:

```
{  
   "id":1,
   "jsonrpc":"2.0",
   "result":{  
      "admin":"1.0",
      "debug":"1.0",
      "etrue":"1.0",
      "miner":"1.0",
      "net":"1.0",
      "personal":"1.0",
      "rpc":"1.0",
      "txpool":"1.0",
      "web3":"1.0"
   }
}
```

## API List



|  [admin](#admin)   |        [debug](#debug)        |    [miner](#miner)    |   [personal](#personal)    | [Txpool](#Txpool)  | [fruitpool](#fruitpool) |            
| :------: | :-----------------: | :---------: | :-----------: | :-----: | :-------: | 
| [addPeer](#admin_addPeer)  |     [backtraceAt](#debug_backtraceAt)     |  [setExtra](#miner_setExtra)   | [listAccounts](#personal_listAccounts)  | [content](#Txpool_content) |  [content](#fruitpool_content)  |     
| [datadir](#admin_datadir)  |    [blockProfile](#debug_blockProfile)     | [setGasPrice](#miner_setGasPrice) |  [lockAccount](#personal_lockAccount)  | [inspect](#Txpool_inspect) |  [inspect](#fruitpool_inspect)  |         
| [nodeInfo](#admin_nodeInfo) |     [cpuProfile](#debug_cpuProfile)      |    [start](#miner_start)    |  [newAccount](#personal_newAccount)   | [status](#Txpool_status)  |  [status](#fruitpool_status)   |         
|   [peers](#admin_peers)    |      [dumpBlock](#debug_dumpBlock)      |    [stop](#miner_stop)     | [unlockAccount](#personal_unlockAccount) |         |           |          
| [startRPC](#admin_startRPC) |       [gcStats](#debug_gcStats)       | [setCoinbase](#miner_setCoinbase) |     [sign](#personal_sign)      |         |           |         
| [startWS](#admin_startWS)  |     [getBlockRlp](#debug_getBlockRlp)     | [setElection](#miner_setElection) |   [ecRecover](#personal_ecRecover)   |         |           |         
| [stopRPC](#admin_stopRPC)  |       [goTrace](#debug_goTrace)       |             |               |         |           |         
|  [stopWS](#admin_stopWS)  |      [memStats](#debug_memStats)       |             |               |         |           |       
|          |      [seedHash](#debug_seedHash)       |             |               |         |           | 
|          |       [setSnailHead](#debug_setSnailHead)       |             |               |         |           |        
|          |       [setHead](#debug_setHead)       |             |               |         |           |       
|          | [setBlockProfileRate](#debug_setBlockProfileRate) |             |               |         |           |   
|          |       [stacks](#debug_stacks)        |             |               |         |           | 
|          |   [startCPUProfile](#debug_startCPUProfile)   |             |               |         |           |         
|          |    [startGoTrace](#debug_startGoTrace)     |             |               |         |           |           
|          |   [stopCPUProfile](#debug_stopCPUProfile)    |             |               |         |           |     
|          |     [stopGoTrace](#debug_stopGoTrace)     |             |               |         |           |    
|          |     [traceBlock](#debug_traceBlock)     |             |               |         |           |           
|          | [traceBlockByNumber](#debug_traceBlockByNumber)  |             |               |         |           |       
|          |  [traceBlockByHash](#debug_traceBlockByHash)   |             |               |         |           |         
|          | [traceBlockFromFile](#debug_traceBlockFromFile)  |             |               |         |           |      
|          |  [traceTransaction](#debug_traceTransaction)   |             |               |         |           |  
|          |      [verbosity](#debug_verbosity)      |             |               |         |           |         
|          |       [vmodule](#debug_vmodule)       |             |               |         |           |         
|          |  [writeBlockProfile](#debug_writeBlockProfile) |             |               |         |           |       
|          |   [writeMemProfile](#debug_writeMemProfile)   |             |               |         |           |

## Admin

The `admin` API gives you access to several non-standard RPC methods, which will allow you to have a fine grained control over your Getrue instance, including but not limited to network peer and RPC endpoint management.

### admin_addPeer

The `addPeer` administrative method requests adding a new remote node to the list of tracked static nodes. The node will try to maintain connectivity to these nodes at all times, reconnecting every once in a while if the remote connection goes down.

The method accepts a single argument, the enode URL of the remote peer to start tracking and returns a `BOOL` indicating whether the peer was accepted for tracking or some error occurred.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `admin.AddPeer(url string) (bool, error)` |
| Console | `admin.addPeer(url)`                     |
| RPC     | `{"method": "admin_addPeer", "params": [url]}` |

#### Example

```
> admin.addPeer("enode://0adc97d2046e0b96956feed699b92fc34d2e5ba1f7ab411c884786ded213f70c0e78f0acce7a548ab32e1c2a817b63c43d0d7209f3f9050749a0720825631b55@192.168.46.59:30313")
true
```

### admin_datadir

The `datadir` administrative property can be queried for the absolute path the running Getrue node currently uses to store all its databases.

| Client  | Method invocation                 |
| ------- | --------------------------------- |
| Go      | `admin.Datadir() (string, error`) |
| Console | `admin.datadir`                   |
| RPC     | `{"method": "admin_datadir"}`     |

#### Example

```
> admin.datadir
"/home/truechain/truechain-engineering-code/cmd/getrue/data"
```

### admin_nodeInfo

The `nodeInfo` administrative property can be queried for all the information known about the running Getrue  node at the networking granularity. These include general information about the node itself as a participant of the P2P overlay protocol, as well as specialized information added by each of the running application protocols (e.g. `etrue`, `les`, `shh`).

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `admin.NodeInfo() (*p2p.NodeInfo, error`) |
| Console | `admin.nodeInfo`                         |
| RPC     | `{"method": "admin_nodeInfo"}`           |

#### Example

```
> admin.nodeInfo
{
  enode: "enode://44826a5d6a55f88a18298bca4773fca5749cdc3a5c9f308aa7d810e9b31123f3e7c5fba0b1d70aac5308426f47df2a128a6747040a3815cc7dd7167d03be320d@[::]:30303",
  id: "44826a5d6a55f88a18298bca4773fca5749cdc3a5c9f308aa7d810e9b31123f3e7c5fba0b1d70aac5308426f47df2a128a6747040a3815cc7dd7167d03be320d",
  ip: "::",
  listenAddr: "[::]:30303",
  name: "Getrue/v0.7.2-unstable-46f28475/linux-amd64/go1.10.1",
  ports: {
    discovery: 30303,
    listener: 30303
  },
  protocols: {
    etrue: {
      difficulty: null,
      genesis: "0xd4e56740f876aef8c010b86a40d5f56745a118d0906a34e69aec8c0db1cb8fa3",
      head: "0xb83f73fbe6220c111136aefd27b160bf4a34085c65ba89f24246b3162257c36a",
      network: 20
    }
  }
}
```

### admin_peers

You can query the peers property for information about all remote nodes that are connected.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `admin.Peers() ([]*p2p.PeerInfo, error`) |
| Console | `admin.peers`                            |
| RPC     | `{"method": "admin_peers"}`              |

#### Example

```
> admin.peers
[{
    caps: ["etrue/61", "etrue/62", "etrue/63"],
    id: "08a6b39263470c78d3e4f58e3c997cd2e7af623afce64656cfc56480babcea7a9138f3d09d7b9879344c2d2e457679e3655d4b56eaff5fd4fd7f147bdb045124",
    name: "Getrue/v0.7.2-unstable-46f28475/linux-amd64/go1.10.1",
    network: {
      localAddress: "192.168.0.104:51068",
      remoteAddress: "71.62.31.72:30303"
    },
    protocols: {
      etrue: {
        difficulty: null,
        head: "5794b768dae6c6ee5366e6ca7662bdff2882576e09609bf778633e470e0e7852",
        version: 63
      }
    }
}, /* ... */ {
    caps: ["etrue/61", "etrue/62", "etrue/63"],
    id: "fcad9f6d3faf89a0908a11ddae9d4be3a1039108263b06c96171eb3b0f3ba85a7095a03bb65198c35a04829032d198759edfca9b63a8b69dc47a205d94fce7cc",
    name: "Getrue/v0.7.2-unstable-46f28475/linux-amd64/go1.10.1",
    network: {
      localAddress: "192.168.0.104:55968",
      remoteAddress: "121.196.232.205:30303"
    },
    protocols: {
      etrue: {
        difficulty: null,
        head: "5794b768dae6c6ee5366e6ca7662bdff2882576e09609bf778633e470e0e7852",
        version: 63
      }
    }
}]
```

### admin_startRPC

The `startRPC` administrative method starts an HTTP based JSON RPC API webserver to handle client requests. All the parameters are optional:

- `host`: network interface to open the listener socket on (defaults to `"localhost"`)
- `port`: network port to open the listener socket on (defaults to `8545`)
- `cors`: cross-origin resource sharing header to use (defaults to `""`)
- `apis`: API modules to offer over this interface (defaults to `"etrue,net,web3"`)

The method returns a boolean flag specifying whether the HTTP RPC listener was opened or not. Please note, only one HTTP endpoint is allowed to be active at any time.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `admin.StartRPC(host *string, port *rpc.HexNumber, cors *string, apis *string) (bool, error)` |
| Console | `admin.startRPC(host, port, cors, apis)` |
| RPC     | `{"method": "admin_startRPC", "params": [host, port, cors, apis]}` |

#### Example

```
> admin.startRPC("127.0.0.1", 8545)
true
```

### admin_startWS

The `startWS` administrative method starts an WebSocket based  JSON RPC  API webserver to handle client requests. All the parameters are optional:

- `host`: network interface to open the listener socket on (defaults to `"localhost"`)
- `port`: network port to open the listener socket on (defaults to `8546`)
- `cors`: cross-origin resource sharing header to use (defaults to `""`)
- `apis`: API modules to offer over this interface (defaults to `"etrue,net,web3"`)

The method returns a boolean flag specifying whether the WebSocket RPC listener was opened or not. Please note, only one WebSocket endpoint is allowed to be active at any time.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `admin.StartWS(host *string, port *rpc.HexNumber, cors *string, apis *string) (bool, error)` |
| Console | `admin.startWS(host, port, cors, apis)`  |
| RPC     | `{"method": "admin_startWS", "params": [host, port, cors, apis]}` |

#### Example

```
> admin.startWS("127.0.0.1", 8546)
true
```

### admin_stopRPC

The `stopRPC` administrative method closes the currently open HTTP RPC endpoint. As the node can only have a single HTTP endpoint running, this method takes no parameters, returning a boolean whether the endpoint was closed or not.

| Client  | Method invocation               |
| ------- | ------------------------------- |
| Go      | `admin.StopRPC() (bool, error`) |
| Console | `admin.stopRPC()`               |
| RPC     | `{"method": "admin_stopRPC"`    |

#### Example

```
> admin.stopRPC()
true
```

### admin_stopWS

The `stopWS` administrative method closes the currently open WebSocket RPC endpoint. As the node can only have a single WebSocket endpoint running, this method takes no parameters, returning a boolean whether the endpoint was closed or not.

| Client  | Method invocation              |
| ------- | ------------------------------ |
| Go      | `admin.StopWS() (bool, error`) |
| Console | `admin.stopWS()`               |
| RPC     | `{"method": "admin_stopWS"`    |

#### Example

```
> admin.stopWS()
true
```

## Miner

The `miner` API allows you to remote control the node's mining operation and set various mining specific settings.

### miner_setExtra

Sets the extra data string that is included when this miner mines a block.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `miner.setExtra(extra string) (bool, error)` |
| Console | `miner.setExtra(string)`                 |
| RPC     | `{"method": "miner_setExtra", "params": [string]}` |

#### Example

```
> miner.setExtra("it's my block")
true
```

### miner_setGasPrice

Sets the minimal accepted gas price when mining transactions. Any transactions that are below this limit are excluded from the mining process.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `miner.setGasPrice(number *rpc.HexNumber) bool` |
| Console | `miner.setGasPrice(number)`              |
| RPC     | `{"method": "miner_setGasPrice", "params": [number]}` |

#### Example

```
> miner.setGasPrice(10000000)
true
```

### miner_start

Start the CPU mining process with the given number of threads and generate a new DAG if need be.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `miner.Start(threads *rpc.HexNumber) (bool, error)` |
| Console | `miner.start(number)`                    |
| RPC     | `{"method": "miner_start", "params": [number]}` |

#### Example

```
> miner.start(8)
null
```

### miner_stop

Stop the CPU mining operation.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `miner.Stop() bool`                      |
| Console | `miner.stop()`                           |
| RPC     | `{"method": "miner_stop", "params": []}` |

#### Example

```
> miner.stop()
true
```

### miner_setCoinbase

Sets the coinbase, where mining rewards will go.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `miner.Setcoinbase(common.Address) bool` |
| Console | `miner.setCoinbase(address)`             |
| RPC     | `{"method": "miner_setcoinbase", "params": [address]}` |

#### Example

```
> miner.setCoinbase("0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6")
true
```

### miner_setElection

Sets the election,To vote or not to vote

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `miner.SetElection(toElect bool, pubkey []byte) (bool, error)` |
| Console | `miner.setElection(toElect，pubkey)`      |
| RPC     | `{"method": "miner_setElection", "params": [toElect,pubkey]}` |

#### Example

```
> miner.setElection(true,"0x04044308742b61976de7344edb8662d6d10be1c477dd46e8e4c433c1288442a79183480894107299ff7b0706490f1fb9c9b7c9e62ae62d57bd84a1e469460d8ac1")
true
```

## Personal

### personal_listAccounts

Returns all the Truechain account addresses of all keys in the key store.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `personal.listAccounts`                  |
| RPC     | `{"method": "personal_listAccounts", "params": []}` |

#### Example

```
> personal.listAccounts
["0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6", "0xaf1dd3a5135bcdd38079927a80c75ad05cfd140b", "0x4a98debf425a2fd4f56ef6674c72c3606b615e75"]
```

### personal_lockAccount

Removes the private key with given address from memory. The account can no longer be used to send transactions.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `personal.lockAccount(address)`          |
| RPC     | `{"method": "personal_lockAccount", "params": [string]}` |

#### Example

```
> personal.lockAccount("0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6")
true
```

### personal_newAccount

Generates a new private key and stores it in the key store directory. The key file is encrypted with the given passphrase. Returns the address of the new account.

At the Getrue console, `newAccount` will prompt for a passphrase when it is not supplied as the argument.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `personal.newAccount()`                  |
| RPC     | `{"method": "personal_newAccount", "params": [string]}` |

#### Example

```
> personal.newAccount()
Passphrase: 
Repeat passphrase: 
"0x5e97870f263700f46aa00d967821199b9bc5a120"
```

The passphrase can also be supplied as a string.

```
> personal.newAccount("h4ck3r")
"0x3d80b31a78c30fc628f20b2c89d7ddbf6e53cedc"
```

### personal_unlockAccount

Decrypts the key with the given address from the key store.

Both passphrase and unlock duration are optional when using the JavaScript console. If the passphrase is not supplied as an argument, the console will prompt for the passphrase interactively.

The unencrypted key will be held in memory until the unlock duration expires. If the unlock duration defaults to 300 seconds. An explicit duration of zero seconds unlocks the key until Getrue exits.

The account can be used with `etrue_sign` and `etrue_sendTransaction` while it is unlocked.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `personal.unlockAccount(address, passphrase, duration)` |
| RPC     | `{"method": "personal_unlockAccount", "params": [string, string, number]}` |

#### Examples

```
> personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120")
Unlock account 0x5e97870f263700f46aa00d967821199b9bc5a120
Passphrase: 
true
```

Supplying the passphrase and unlock duration as arguments:

```
> personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120", "foo", 30)
true
```

If you want to type in the passphrase and stil override the default unlock duration, pass `null` as the passphrase.

```
> personal.unlockAccount("0x5e97870f263700f46aa00d967821199b9bc5a120", null, 30)
Unlock account 0x5e97870f263700f46aa00d967821199b9bc5a120
Passphrase: 
true
```

### personal_sendTransaction

Validate the given passphrase and submit transaction.

The transaction is the same argument as for `etrue_sendTransaction` and contains the `from`address. If the passphrase can be used to decrypt the private key belogging to `tx.from` the transaction is verified, signed and send onto the network. The account is not unlocked globally in the node and cannot be used in other RPC calls.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `personal.sendTransaction(tx, passphrase)` |
| RPC     | `{"method": "personal_sendTransaction", "params": [tx, string]}` |

#### Examples

```
> var tx = {from: "0x391694e7e0b0cce554cb130d723a9d27458f9298", to: "0xafa3f8684e54059998bc3a7b0d2b0da075154d66", value: web3.toWei(1.23, "ether")}
undefined
> personal.sendTransaction(tx, "passphrase")
0x8474441674cdd47b35b875fd1a530b800b51a5264b9975fb21129eeb8c18582f
```

### personal_sign

The sign method calculates an Truechain specific signature with:`sign(keccack256("\x19Ethereum Signed Message:\n" + len(message) + message)))`.

By adding a prefix to the message makes the calculated signature recognisable as an Truechain specific signature. This prevents misuse where a malicious DApp can sign arbitrary data (e.g. transaction) and use the signature to impersonate the victim.

See ecRecover to verify the signature.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `personal.sign(message, account, [password])` |
| RPC     | `{"method": "personal_sign", "params": [message, account, password]}` |

#### Examples

```
> personal.sign("0xdeadbeaf", "0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6", "")
"0x0d7d2150b38dc30ba0aa8db9171abb1bd31b6cf39f4edf2b93de0a2b6ba05a81034aa81b462fb5b8b09c74dba29172c9ad098607d7898a3aa8412b40ef2686841b"
```

### personal_ecRecover

`ecRecover` returns the address associated with the private key that was used to calculate the signature in `personal_sign`.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `personal.ecRecover(message, signature)` |
| RPC     | `{"method": "personal_ecRecover", "params": [message, signature]}` |

#### Examples

```
> personal.sign("0xdeadbeaf", "0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6", "")
"0x0d7d2150b38dc30ba0aa8db9171abb1bd31b6cf39f4edf2b93de0a2b6ba05a81034aa81b462fb5b8b09c74dba29172c9ad098607d7898a3aa8412b40ef2686841b"
> personal.ecRecover("0xdeadbeaf", "0x0d7d2150b38dc30ba0aa8db9171abb1bd31b6cf39f4edf2b93de0a2b6ba05a81034aa81b462fb5b8b09c74dba29172c9ad098607d7898a3aa8412b40ef2686841b")
"0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6"
```

## Txpool

The `txpool` API gives you access to several non-standard RPC methods to inspect the contents of the transaction pool containing all the currently pending transactions as well as the ones queued for future processing.

### txpool_content

Content returns the transactions contained within the transaction pool.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `txpool.Content() (map[string]map[string]map[string][]*RPCTransaction)` |
| Console | `txpool.content`                         |
| RPC     | `{"method": "txpool_content"}`           |

#### Example

```
> txpool.content
{
  pending: {
    0xbE7e39Fa0645F6eaf501Ad02318A7fDa5c4DF6C6: {
      25421: {
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6",
        gas: "0x15f90",
        gasPrice: "0x430e23400",
        hash: "0xf6d3aefa3bad795a58fbf7afcc82f0cccb4419828c8f4dde5df5c9c2f494affb",
        input: "0x",
        nonce: "0x634d",
        r: "0xf70109404e86563118a585eaf7aa7643549d9bb0e903b7761dac36a1aacb27a3",
        s: "0x74d4091f7c18ab01d8c647090d0e77766578f19690390379fdc86e3fd4e0d8ee",
        to: "0x3216e8c10ad02ebb828aaf3b2dbc47fdbe24d336",
        transactionIndex: "0x0",
        v: "0x37",
        value: "0x2100"
      },
      25465: {
        blockHash: "0x0000000000000000000000000000000000000000000000000000000000000000",
        blockNumber: null,
        from: "0xbe7e39fa0645f6eaf501ad02318a7fda5c4df6c6",
        gas: "0x15f90",
        gasPrice: "0x430e23400",
        hash: "0x80bc09cd8414a6a9b139860709fedbb0a1714ff72c99ca02f3a28b2c3f387f02",
        input: "0x",
        nonce: "0x6379",
        r: "0x78f88d00d391c5087ad8d7d96451545c3e5ad4edb675bb1162f2bb0953b3c53f",
        s: "0x20234bc4790b06863f9d277d5afe4967fc84b9959715fb8b669434a23ac4182a",
        to: "0x95e5478957995d52da5f5e01cf907bbd3a739c51",
        transactionIndex: "0x0",
        v: "0x38",
        value: "0x2100"
      }
    }
  },
  queued: {}
}
```

### txpool_inspect

The `inspect` inspection property can be queried to list a textual summary of all the transactions currently pending for inclusion in the next block(s), as well as the ones that are being scheduled for future execution only. This is a method specifically tailored to developers to quickly see the transactions in the pool and find any potential issues.

The result is an object with two fields `pending` and `queued`. Each of these fields are associative arrays, in which each entry maps an origin-address to a batch of scheduled transactions. These batches themselves are maps associating nonces with transactions summary strings.

Please note, there may be multiple transactions associated with the same account and nonce. This can happen if the user broadcast mutliple ones with varying gas allowances (or even complerely different transactions).

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `txpool.Inspect() (map[string]map[string]map[string][]string)` |
| Console | `txpool.inspect`                         |
| RPC     | `{"method": "txpool_inspect"}`           |

#### Example

```
> txpool.inspect
{
  pending: {},
  queued: {}
}
```

### txpool_status

The `status` inspection property can be queried for the number of transactions currently pending for inclusion in the next block(s), as well as the ones that are being scheduled for future execution only.

The result is an object with two fields `pending` and `queued`, each of which is a counter representing the number of transactions in that particular state.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `txpool.Status() (map[string]*rpc.HexNumber)` |
| Console | `txpool.status`                          |
| RPC     | `{"method": "txpool_status"}`            |

#### Example

```
> txpool.status
{
  pending: 100,
  queued: 0
}
```

## Fruitpool

### fruitpool_content

Content returns the pendingFruits contained within the snail pool.

| Client  | Method invocation                   |
| ------- | ----------------------------------- |
| Go      | `fruitpool.Content() ([]*RPCFruit)` |
| Console | `fruitpool.content`                 |
| RPC     | `{"method": "fruitpool_content"}`   |

#### Example

```
> fruitpool.content

[{
    fastHash: "0xbf847397758ea1280a82c667c1cdda7604d12a15f062a3d82e4b8e3b7f372af8",
    fastNumber: 126,
    fruitDifficulty: 2000,
    fruitHash: "0xbc839c8efd9117a565ba16c0cee9644c83304f7c333be1d28bce282a3a61ae9d",
    number: 2,
    pointerHash: "0x5b445e49ca5b67eeca43a46420d6400a9ba90a3a3520927114d7d734683fa0e2",
    pointerNumber: 0,
    signHash: "0xca046c8d3dfea13c4c5b8224ce3bc2fc4230ea12135483a15de7d11157d40805"
}, {
    fastHash: "0x2558e2ef0d0df2ff11353ecc85fb4ae6982da71f464a0ecbf59ec297443aa259",
    fastNumber: 127,
    fruitDifficulty: 2000,
    fruitHash: "0x608b5237ec8a572c8168ab050981ca840271447a6cae8ac2f9693e7e6680abfc",
    number: 3,
    pointerHash: "0x5b445e49ca5b67eeca43a46420d6400a9ba90a3a3520927114d7d734683fa0e2",
    pointerNumber: 0,
    signHash: "0xe6bd08a4475a566d7e0659697563f7e65d3e6ea633e6908a8f6aa94bdba3632f"
}, {
    fastHash: "0xea22558ecc9c92591f6379bc766fec8af55a0641b22508bf5431d5d499b794ce",
    fastNumber: 128,
    fruitDifficulty: 2000,
    fruitHash: "0xf5e45e78c58061c327782f49fee6cdbf8874d4e20d7082f99cbbb32f06a46bb9",
    number: 3,
    pointerHash: "0x5b445e49ca5b67eeca43a46420d6400a9ba90a3a3520927114d7d734683fa0e2",
    pointerNumber: 0,
    signHash: "0x18e13d804ac9966c48e4d7e70e6ff2d16ac53b0d23d644a54fc3201566ae0857"
}]
```

### fruitpool_inspect

Inspect returns the unVerifiedFruits contained within the snail pool.

| Client  | Method invocation                   |
| ------- | ----------------------------------- |
| Go      | `fruitpool.Inspect() ([]*RPCFruit)` |
| Console | `fruitpool.inspect`                 |
| RPC     | `{"method": "fruitpool_inspect"}`   |

#### Example

```
> fruitpool.inspect
[{
    fastHash: "0xa71cfac04c172f29b6c300758df80d2a238f62918616cfe951dbcbb564e075cd",
    fastNumber: 153632,
    fruitDifficulty: 100,
    fruitHash: "0x0f23c22f5446c696d142a8e582dd255ee622d2f27894305f8fd4ef6ea281c5ee",
    number: 2480,
    pointerHash: "0x0582995b001c00afa5446b6a410b177685fbabb89f69430b5e6a4d9953041377",
    pointerNumber: 2472,
    signHash: "0x7622c3e1c58f83c80565779a5eeeb4d710bd1533d28c130718c8ecb470649856"
}, {
    fastHash: "0xde0b0918bb97c9314ae511d141d05b2bf9ba8727c2a9c9b0989acbecb4e2bdce",
    fastNumber: 153633,
    fruitDifficulty: 100,
    fruitHash: "0xed8890352230a6a9524e090628899a315f7be70f06849d031a48c47cd615b0a9",
    number: 2480,
    pointerHash: "0x0582995b001c00afa5446b6a410b177685fbabb89f69430b5e6a4d9953041377",
    pointerNumber: 2472,
    signHash: "0x54885fc9f07162ecc23e9656f75977e474b41384294b0cc1cfe222a2b1eedede"
}, {
    fastHash: "0x9b5d0dd3b3d1b33daf29d007b7f7525f60e4c254979fc8b4ed81e585390eebc7",
    fastNumber: 155138,
    fruitDifficulty: 100,
    fruitHash: "0xbf25a17ec04585626a6da4ebe6d12dfb26120d99d523bd5a7c199ac6b5fd9af5",
    number: 2504,
    pointerHash: "0xf99a75e82d1ecdb5f55841276aa4708b7425ec9ed93681f20c03392b36b3497b",
    pointerNumber: 2496,
    signHash: "0x4030b0467603334a57bf6b7e76b042dcfb1c06376a214c1c299cb053e48a85c6"
}]
```

### fruitpool_status

Status returns the number of pending and unVerified Fruits in the pool.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `fruitpool.Status() (map[string]hexutil.Uint)` |
| Console | `fruitpool.status`                       |
| RPC     | `{"method": "fruitpool_status"}`         |

#### Example

```
> fruitpool.status
{
  pending: "0x3f",
  unverified: "0x69a"
}
```

## Debug

The `debug` API gives you access to several non-standard RPC methods, which will allow you to inspect, debug and set certain debugging flags during runtime.

### debug_backtraceAt

Sets the logging backtrace location. When a backtrace location is set and a log message is emitted at that location, the stack of the goroutine executing the log statement will be printed to stderr.

The location is specified as `<filename>:<line>`.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.backtraceAt(string)`              |
| RPC     | `{"method": "debug_backtraceAt", "params": [string]}` |

Example:

```
> debug.backtraceAt("server.go:443")
```

### debug_blockProfile

Turns on block profiling for the given duration and writes profile data to disk. It uses a profile rate of 1 for most accurate information. If a different rate is desired, set the rate and write the profile manually using `debug_writeBlockProfile`.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.blockProfile(file, seconds)`      |
| RPC     | `{"method": "debug_blockProfile", "params": [string, number]}` |

### debug_cpuProfile

Turns on CPU profiling for the given duration and writes profile data to disk.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.cpuProfile(file, seconds)`        |
| RPC     | `{"method": "debug_cpuProfile", "params": [string, number]}` |

### debug_dumpBlock

Retrieves the state that corresponds to the block number and returns a list of accounts (including storage and code).

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `debug.DumpBlock(number uint64) (state.World, error)` |
| Console | `debug.traceBlockByHash(number, [options])` |
| RPC     | `{"method": "debug_dumpBlock", "params": [number]}` |

#### Example

```
> debug.dumpBlock("0xa")
{
    fff7ac99c8e4feb60c9750054bdc14ce1857f181: {
      balance: "49358640978154672",
      code: "",
      codeHash: "c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470",
      nonce: 2,
      root: "56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
      storage: {}
    },
    fffbca3a38c3c5fcb3adbb8e63c04c3e629aafce: {
      balance: "3460945928",
      code: "",
      codeHash: "c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470",
      nonce: 657,
      root: "56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
      storage: {}
    }
  },
  root: "19f4ed94e188dd9c7eb04226bd240fa6b449401a6c656d6d2816a87ccaf206f1"
}
```

### debug_gcStats

Returns GC statistics.

See <https://golang.org/pkg/runtime/debug/#GCStats> for information about the fields of the returned object.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.gcStats()`                        |
| RPC     | `{"method": "debug_gcStats", "params": []}` |

### debug_getBlockRlp

Retrieves and returns the RLP encoded block by number.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `debug.GetBlockRlp(number uint64) (string, error)` |
| Console | `debug.getBlockRlp(number, [options])`   |
| RPC     | `{"method": "debug_getBlockRlp", "params": [number]}` |

### debug_goTrace

Turns on Go runtime tracing for the given duration and writes trace data to disk.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.goTrace(file, seconds)`           |
| RPC     | `{"method": "debug_goTrace", "params": [string, number]}` |

### debug_memStats

Returns detailed runtime memory statistics.

See <https://golang.org/pkg/runtime/#MemStats> for information about the fields of the returned object.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.memStats()`                       |
| RPC     | `{"method": "debug_memStats", "params": []}` |

### debug_seedHash

Fetches and retrieves the seed hash of the block by number

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `debug.SeedHash(number uint64) (string, error)` |
| Console | `debug.seedHash(number, [options])`      |
| RPC     | `{"method": "debug_seedHash", "params": [number]}` |

### debug_setSnailHead

Sets the current head of the local snail chain by snailBlock number. **Note**, this is a destructive action and may severely damage your snail chain. Use with *extreme* caution.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `debug.SetSnailHead(number uint64)`      |
| Console | `debug.setSnailHead(number)`             |
| RPC     | `{"method": "debug_setSnailHead", "params": [number]}` |

### debug_setHead

Sets the current head of the local chain by block number. **Note**, this is a destructive action and may severely damage your chain. Use with *extreme* caution.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `debug.SetHead(number uint64)`           |
| Console | `debug.setHead(number)`                  |
| RPC     | `{"method": "debug_setHead", "params": [number]}` |

### debug_setBlockProfileRate

Sets the rate (in samples/sec) of goroutine block profile data collection. A non-zero rate enables block profiling, setting it to zero stops the profile. Collected profile data can be written using `debug_writeBlockProfile`.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.setBlockProfileRate(rate)`        |
| RPC     | `{"method": "debug_setBlockProfileRate", "params": [number]}` |

### debug_stacks

Returns a printed representation of the stacks of all goroutines. Note that the web3 wrapper for this method takes care of the printing and does not return the string.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.stacks()`                         |
| RPC     | `{"method": "debug_stacks", "params": []}` |

### debug_startCPUProfile

Turns on CPU profiling indefinitely, writing to the given file.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.startCPUProfile(file)`            |
| RPC     | `{"method": "debug_startCPUProfile", "params": [string]}` |

### debug_startGoTrace

Starts writing a Go runtime trace to the given file.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.startGoTrace(file)`               |
| RPC     | `{"method": "debug_startGoTrace", "params": [string]}` |

### debug_stopCPUProfile

Stops an ongoing CPU profile.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.stopCPUProfile()`                 |
| RPC     | `{"method": "debug_stopCPUProfile", "params": []}` |

### debug_stopGoTrace

Stops writing the Go runtime trace.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.startGoTrace(file)`               |
| RPC     | `{"method": "debug_stopGoTrace", "params": []}` |

### debug_traceBlock

The `traceBlock` method will return a full stack trace of all invoked opcodes of all transaction that were included included in this block. **Note**, the parent of this block must be present or it will fail.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `debug.TraceBlock(blockRlp []byte, config. *vm.Config) BlockTraceResult` |
| Console | `debug.traceBlock(tblockRlp, [options])` |
| RPC     | `{"method": "debug_traceBlock", "params": [blockRlp, {}]}` |

#### Example

```
> debug.traceBlock("0xblock_rlp")
{
  gas: 85301,
  returnValue: "",
  structLogs: [{
      depth: 1,
      error: "",
      gas: 162106,
      gasCost: 3,
      memory: null,
      op: "PUSH1",
      pc: 0,
      stack: [],
      storage: {}
  },
    /* snip */
  {
      depth: 1,
      error: "",
      gas: 100000,
      gasCost: 0,
      memory: ["0000000000000000000000000000000000000000000000000000000000000006", "0000000000000000000000000000000000000000000000000000000000000000", "0000000000000000000000000000000000000000000000000000000000000060"],
      op: "STOP",
      pc: 120,
      stack: ["00000000000000000000000000000000000000000000000000000000d67cbec9"],
      storage: {
        0000000000000000000000000000000000000000000000000000000000000004: "8241fa522772837f0d05511f20caa6da1d5a3209000000000000000400000001",
        0000000000000000000000000000000000000000000000000000000000000006: "0000000000000000000000000000000000000000000000000000000000000001",
        f652222313e28459528d920b65115c16c04f3efc82aaedc97be59f3f377c0d3f: "00000000000000000000000002e816afc1b5c0f39852131959d946eb3b07b5ad"
      }
  }]
```

### debug_traceBlockByNumber

Similar to debug_traceBlock， `traceBlockByNumber` accepts a block number and will replay the block that is already present in the database.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `debug.TraceBlockByNumber(number uint64, config. *vm.Config) BlockTraceResult` |
| Console | `debug.traceBlockByNumber(number, [options])` |
| RPC     | `{"method": "debug_traceBlockByNumber", "params": [number, {}]}` |

### debug_traceBlockByHash

Similar to debug_traceBlock, `traceBlockByHash` accepts a block hash and will replay the block that is already present in the database.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `debug.TraceBlockByHash(hash common.Hash, config. *vm.Config) BlockTraceResult` |
| Console | `debug.traceBlockByHash(hash, [options])` |
| RPC     | `{"method": "debug_traceBlockByHash", "params": [hash {}]}` |

### debug_traceBlockFromFile

Similar to debug_traceBlock, `traceBlockFromFile` accepts a file containing the RLP of the block.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `debug.TraceBlockFromFile(fileName string, config. *vm.Config) BlockTraceResult` |
| Console | `debug.traceBlockFromFile(fileName, [options])` |
| RPC     | `{"method": "debug_traceBlockFromFile", "params": [fileName, {}]}` |

### debug_traceTransaction

The `traceTransaction` debugging method will attempt to run the transaction in the exact same manner as it was executed on the network. It will replay any transaction that may have been executed prior to this one before it will finally attempt to execute the transaction that corresponds to the given hash.

In addition to the hash of the transaction you may give it a secondary *optional* argument, which specifies the options for this specific call. The possible options are:

- `disableStorage`: `BOOL`. Setting this to true will disable storage capture (default = false).
- `disableMemory`: `BOOL`. Setting this to true will disable memory capture (default = false).
- `disableStack`: `BOOL`. Setting this to true will disable stack capture (default = false).
- `tracer`: `STRING`. Setting this will enable JavaScript-based transaction tracing, described below. If set, the previous four arguments will be ignored.
- `timeout`: `STRING`. Overrides the default timeout of 5 seconds for JavaScript-based tracing calls. Valid values are described [here](https://golang.org/pkg/time/#ParseDuration).

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Go      | `debug.TraceTransaction(txHash common.Hash, logger *vm.LogConfig) (*ExecutionResurt, error)` |
| Console | `debug.traceTransaction(txHash, [options])` |
| RPC     | `{"method": "debug_traceTransaction", "params": [txHash, {}]}` |

#### Example

```
> debug.traceTransaction("0x2059dd53ecac9827faad14d364f9e04b1d5fe5b506e3acc886eff7a6f88a696a")
{
  gas: 85301,
  returnValue: "",
  structLogs: [{
      depth: 1,
      error: "",
      gas: 162106,
      gasCost: 3,
      memory: null,
      op: "PUSH1",
      pc: 0,
      stack: [],
      storage: {}
  },
    /* snip */
  {
      depth: 1,
      error: "",
      gas: 100000,
      gasCost: 0,
      memory: ["0000000000000000000000000000000000000000000000000000000000000006", "0000000000000000000000000000000000000000000000000000000000000000", "0000000000000000000000000000000000000000000000000000000000000060"],
      op: "STOP",
      pc: 120,
      stack: ["00000000000000000000000000000000000000000000000000000000d67cbec9"],
      storage: {
        0000000000000000000000000000000000000000000000000000000000000004: "8241fa522772837f0d05511f20caa6da1d5a3209000000000000000400000001",
        0000000000000000000000000000000000000000000000000000000000000006: "0000000000000000000000000000000000000000000000000000000000000001",
        f652222313e28459528d920b65115c16c04f3efc82aaedc97be59f3f377c0d3f: "00000000000000000000000002e816afc1b5c0f39852131959d946eb3b07b5ad"
      }
  }]
```

#### JavaScript-based tracing

Specifying the `tracer` option in the second argument enables JavaScript-based tracing. In this mode, `tracer` is interpreted as a JavaScript expression that is expected to evaluate to an object with (at least) two methods, named `step` and `result`.

`step`is a function that takes two arguments, log and db, and is called for each step of the EVM, or when an error occurs, as the specified transaction is traced.

`log` has the following fields:

- `pc`: Number, the current program counter
- `op`: Object, an OpCode object representing the current opcode
- `gas`: Number, the amount of gas remaining
- `gasPrice`: Number, the cost in wei of each unit of gas
- `memory`: Object, a structure representing the contract's memory space
- `stack`: array[big.Int], the EVM execution stack
- `depth`: The execution depth
- `account`: The address of the account executing the current operation
- `err`: If an error occured, information about the error

If `err` is non-null, all other fields should be ignored.

For efficiency, the same `log` object is reused on each execution step, updated with current values; make sure to copy values you want to preserve beyond the current call. For instance, this step function will not work:

```
function(log) {
  this.logs.append(log);
}
```

But this step function will:

```
function(log) {
  this.logs.append({gas: log.gas, pc: log.pc, ...});
}
```

`log.op` has the following methods:

- `isPush()` - returns true iff the opcode is a PUSHn
- `toString()` - returns the string representation of the opcode
- `toNumber()` - returns the opcode's number

`log.memory` has the following methods:

- `slice(start, stop)` - returns the specified segment of memory as a byte slice
- `length()` - returns the length of the memory

`log.stack` has the following methods:

- `peek(idx)` - returns the idx-th element from the top of the stack (0 is the topmost element) as a big.Int
- `length()` - returns the number of elements in the stack

`db` has the following methods:

- `getBalance(address)` - returns a `big.Int` with the specified account's balance
- `getNonce(address)` - returns a Number with the specified account's nonce
- `getCode(address)` - returns a byte slice with the code for the specified account
- `getState(address, hash)` - returns the state value for the specified account and the specified hash
- `exists(address)` - returns true if the specified address exists

The second function, 'result', takes no arguments, and is expected to return a JSON-serializable value to return to the RPC caller.

If the step function throws an exception or executes an illegal operation at any point, it will not be called on any further VM steps, and the error will be returned to the caller.

Note that several values are Golang big.Int objects, not JavaScript numbers or JS bigints. As such, they have the same interface as described in the godocs. Their default serialization to JSON is as a Javascript number; to serialize large numbers accurately call `.String()` on them. For convenience, `big.NewInt(x)` is provided, and will convert a uint to a Go BigInt.

Usage example, returns the top element of the stack at each CALL opcode only:

```
debug.traceTransaction(txhash, {tracer: '{data: [], step: function(log) { if(log.op.toString() == "CALL") this.data.push(log.stack.peek(0)); }, result: function() { return this.data; }}'});
```

### debug_verbosity

Sets the logging verbosity ceiling. Log messages with level up to and including the given level will be printed.

The verbosity of individual packages and source files can be raised using `debug_vmodule`.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.verbosity(level)`                 |
| RPC     | `{"method": "debug_vmodule", "params": [number]}` |

### debug_vmodule

Sets the logging verbosity pattern.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.vmodule(string)`                  |
| RPC     | `{"method": "debug_vmodule", "params": [string]}` |

#### Examples

If you want to see messages from a particular Go package (directory) and all subdirectories, use:

```
> debug.vmodule("etrue/*=6")
```

If you want to restrict messages to a particular package (e.g. p2p) but exclude subdirectories, use:

```
> debug.vmodule("p2p=6")
```

If you want to see log messages from a particular source file, use

```
> debug.vmodule("server.go=6")
```

You can compose these basic patterns. If you want to see all output from peer.go in a package below etrue (etrue/peer.go, etrue/downloader/peer.go) as well as output from package p2p at level <= 5, use:

```
debug.vmodule("etrue/*/peer.go=6,p2p=5")
```

### debug_writeBlockProfile

Writes a goroutine blocking profile to the given file.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.writeBlockProfile(file)`          |
| RPC     | `{"method": "debug_writeBlockProfile", "params": [string]}` |

### debug_writeMemProfile

Writes an allocation profile to the given file. Note that the profiling rate cannot be set through the API, it must be set on the command line using the `--memprofilerate` flag.

| Client  | Method invocation                        |
| ------- | ---------------------------------------- |
| Console | `debug.writeMemProfile(file string)`     |
| RPC     | `{"method": "debug_writeBlockProfile", "params": [string]}` |




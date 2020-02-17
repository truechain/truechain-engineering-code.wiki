## Building-Truechain

Follow the appropriate link below to find installation instructions for
your platform.

* [Installation Instructions for Mac OS X](https://github.com/truechain/truechain-engineering-code/wiki/Installation-Instructions-for-Mac-OS-X)
* [Installation Instructions for Windows](https://github.com/truechain/truechain-engineering-code/wiki/Installation-Instructions-for-Windows)
* Installation Instructions for Linux/Unix
  * [Ubuntu](https://github.com/truechain/truechain-engineering-code/wiki/Installation-Instructions-for-Ubuntu)
  * [Centos](https://github.com/truechain/truechain-engineering-code/wiki/Installation-Instructions-for-Centos)
* Usage instructions for Docker
  * [Docker](https://github.com/truechain/truechain-engineering-code/wiki/Running-in-Docker)

## Building Impawn-CLI

`TrueChain Impawn CLI` is a tool, which can call deposit contract participate in POS. See [this](https://github.com/truechain/truechain-engineering-code/wiki/Impawn-CLI) page for more information.

### Validator Config

* `4 CPU`
* `RAM 16G  200G ROM`
* `Public IP  4Mbps`

### PrePare
**start `getrue` to support `rpc`**

```
./getrue  --xxxx xxxx  --rpc --rpcaddr 0.0.0.0 --rpcport 8545 --rpcapi "etrue,net,web3,impawn"  console
```

`getrue` will listen all ip address when giving `--rpcaddr 0.0.0.0`, you can give the exact ip address that want to connect, or `--rpcaddr 127.0.01` only allow running on the host to connect `getrue`.

## Building the source

Building `impawn` requires both a Go and a C compiler. You can install them using your favourite package manager.
Once the dependencies are installed, run

```shell
    cd truechain-engineering-code/cmd/impawn
    go build -o impawn  main.go query_stake.go impawn.go
```

## Running CLI

### Impawn

```bash
$ tree
.
├── impawn
├── impawn.go
├── main.go
├── query_stake.go
├── README.md
└── UTC--2018-09-07T07-45-16.954721700Z--xxxxxxxxxx

$ impawn --keystore UTC--2018-09-07T07-45-16.954721700Z--xxxxxxxxxx --rpcaddr 39.100.97.*** --rpcport 8545 --value 50000 --fee 5000
```

This command explain:

 * `--keystore` flag show load private key in UTC--2018-09-07T07-45-16.954721700Z--xxxxxxxxxx file.
 * `--rpcaddr` `--rpcport` flag show connect node ip + port,this node should you run validator node, because of it will use your local bft pk to election.
 * `--value`  deposit **>=50000** true to staking address, the validator can be selected as a candidate.
 * `--fee`  fee(0-10000) set to 5000,percent of reward charged for delegate, the rate = fee / 10000.

**Output Log**
 ```shell
Please enter the password for 'UTC--2018-09-07T07-45-16.954721700Z--xxxxxxxxxxx': 
Connect url  http://39.100.97.***:8545  current number  4467994  address  0x7C357530174275Dd30E46319B89f71186256E4f7
Your wallet balance is  1.7779439190971997852e+07 'true   current Total Stake  700401
Fee 5000  Pubkey  04f7a84c02fd576545c102d73cee71097813c255d5791cdcb600b82aedbf6f05dfda801e88985b3bfecc21592a7211ad4b551071f0bed8b357ea949e53fc9c5e8c  value  50000000000000000000000
TX data nonce  17  transfer value  50000000000000000000000  gasLimit  826392  gasPrice  1000000  chainID  18928
Please waiting   txHash  0xf1532026e8ffe44a1ea85c5e0772ffb7e6210d2f4bceed15c07078ddb48043a4
Transaction Success  block Number 4467996  block txs 3 blockhash 0xab6af69d64ff17affa2460a7bd39552463611c09eab2cf5a769889d25e5afb96
Staked  50000000000000000000000 wei = 50000 true Locked  0  wei = 0 true Unlocked  0  wei = 0 true
```
  
### Cancel

```
$ impawn --keystore UTC--2018-09-07T07-45-16.954721700Z--xxxxxxxxxx --rpcaddr 39.100.97.xxx --rpcport 8545 --value 10  cancel

```

This command explain:

 * `--keystore` flag show load private key in UTC--2018-09-07T07-45-16.954721700Z--xxxxxxxxxx file.
 * `--rpcaddr` `--rpcport` flag show connect node ip + port,this node should you run validator node, because of it will use your local bft pk to election.
 * `--value`  want cancel count true.
 * `--cancel`  withdraw must call cancel first, sub command cancel represent you want cancel 10 true to locked state, next epoch can withdraw. .

**Output Log**
```shell
Please enter the password for 'UTC--2018-09-07T07-45-16.954721700Z--xxxxxxxxxxx': 
Connect url  http://39.100.97.xxx:8545  current number  4468624  address  0x7C357530174275Dd30E46319B89f71186256E4f7
TX data nonce  19  transfer value  0  gasLimit  821784  gasPrice  1000000  chainID  18928
Please waiting   txHash  0x1bd50e4755cac0b2ae69f080d645c7a78a24c51ad31570f6afcc6f853a820b10
Transaction Success  block Number 4468626  block txs 3 blockhash 0x0248f6467a7d50962115a210e815737bb1d0be5012adc96212cf9b458dc65f05
Staked  4999000000000000000000 wei = 49990 true Locked  10000000000000000000  wei = 10 true Unlocked  0  wei = 0 true
```

### QueryStaking

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.xxx --rpcport 8545 querystaking

```

This command will:

 * `--keystore` flag show load private key in UTC--2018-09-07T07-45-16.954721700Z--xxxxxxxxxx file.
 * `--rpcaddr` `--rpcport` flag show connect node ip + port,this node should you run validator node, because of it will use your local bft pk to election.
 * `--querystaking`  print in staking count(`Staked`), already cancel count(`Locked`), can withdraw count(`Unlocked`)..
 * Print `withdraw height`, after this, you can call withdraw, if `lock` equal `false`, can instant withdraw . 

```shell
Please enter the password for 'UTC--2018-09-07T07-45-16.954721700Z--xxxxxxxxxxx': 
Connect url  http://39.100.97.xxx:8545  current number  4468689  address  0x7C357530174275Dd30E46319B89f71186256E4f7
Staked  49990000000000000000000 wei = 49990 true Locked  10000000000000000000  wei = 10 true Unlocked  0  wei = 0 true
Your can withdraw after height 4471006  count value  10  true  index 0  lock  true
```

### withdraw

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.xxx --rpcport 8545 --value 10 withdraw

```

This command explain:
 * `--keystore` flag show load private key in UTC--2018-09-07T07-45-16.954721700Z--xxxxxxxxxx file.
 * `--rpcaddr` `--rpcport` flag show connect node ip + port,this node should you run validator node, because of it will use your local bft pk to election.
 * `--value`  want withdraw count true.
 * `--withdraw`  Sub command append represent you want withdraw 10 true to your address .

### Append

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.xxx --rpcport 8545 --value 10 append

```

This command will:

 * Load private key in key/bftkey file, connect http://39.100.97.xxx:8545 node, and deposit 10 true to staking address.
 * Sub command append represent you want continue staking after already having deposit.  

### UpdateFee

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.xxx --rpcport 8545 --fee 10 updatefee

```

This command will:

 * Load private key in key/bftkey file, connect http://39.100.97.xxx:8545 node.
 * Sub command only update validator fee(0-10000), which will influence delegator benefit.

### Send

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.xxx --rpcport 8545 --value 10 --address 0x3f944d3f12e904e1A647E5FF9f531B8deE2346B2 send 

```

This command will:

 * Load private key in key/bftkey file, connect http://39.100.97.xxx:8545 node.
 * Sub command send is send normal transaction not contract,value is transfer value, address is To address.

### QueryTx

```
$ impawn  --rpcaddr 39.100.97.xxx --rpcport 8545 --txhash 0x40c78769add225421c45fa2e9dc206c1d9a03199f78c34644f3c0bf274f3066b querytx

```

This command will:

 * Connect http://39.100.97.xxx:8545 node, and use querytx command specify txhash to query.
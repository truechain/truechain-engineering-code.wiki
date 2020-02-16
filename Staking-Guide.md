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

TrueChain Impawn CLI is a tool, which can call deposit contract participate in POS.

[Impawn CLI](https://github.com/truechain/truechain-engineering-code/wiki/Impawn-CLI)
## Building the source

Building impawn requires both a Go and a C compiler. You can install them using your favourite package manager.
Once the dependencies are installed, run

```shell
    cd truechain-engineering-code/cmd/impawn
    go build -o impawn  main.go query_stake.go impawn.go
```

## Running CLI

### Impawn

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.129 --rpcport 8545 --value 50000 --fee 100

```

This command will:

 * Load private key in key/bftkey file, connect http://39.100.97.129:8545 node, this node should you run validator node, because of it will use your local bft pk to election.
 * Deposit 50000 true to staking address, fee(0-10000) set to 100, feeRate = fee / 10000.
 * If you want become a validator candidate, you must deposit balance > 50000(true). 
 
### Cancel

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.129 --rpcport 8545 --value 10  cancel

```

This command will:

 * Load private key in key/bftkey file, connect http://39.100.97.129:8545 node.
 * Due to withdraw must call cancel first, sub command cancel represent you will cancel 10 true to locked state, next epoch you can withdraw. 

### withdraw

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.129 --rpcport 8545 --value 10 withdraw

```

This command will:

 * Load private key in key/bftkey file, connect http://39.100.97.129:8545 node.
 * Sub command append represent you want withdraw 10 true to your address. 

### Append

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.129 --rpcport 8545 --value 10 append

```

This command will:

 * Load private key in key/bftkey file, connect http://39.100.97.129:8545 node, and deposit 10 true to staking address.
 * Sub command append represent you want continue staking after already having deposit.  

### UpdateFee

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.129 --rpcport 8545 --fee 10 updatefee

```

This command will:

 * Load private key in key/bftkey file, connect http://39.100.97.129:8545 node.
 * Sub command only update validator fee(0-10000), which will influence delegator benefit.

### Send

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.129 --rpcport 8545 --value 10 --address 0x3f944d3f12e904e1A647E5FF9f531B8deE2346B2 send 

```

This command will:

 * Load private key in key/bftkey file, connect http://39.100.97.129:8545 node.
 * Sub command send is send normal transaction not contract,value is transfer value, address is To address.

### QueryStaking

```
$ impawn --key key/bftkey --rpcaddr 39.100.97.129 --rpcport 8545 querystaking

```

This command will:

 * Load private key in key/bftkey file, connect http://39.100.97.129:8545 node.
 * querystaking will print in staking count(Staked), already cancel count(Locked), can withdraw count(Unlocked).
 * Print withdraw height, after this, you can call withdraw. 

### QueryTx

```
$ impawn  --rpcaddr 39.100.97.129 --rpcport 8545 --txhash 0x40c78769add225421c45fa2e9dc206c1d9a03199f78c34644f3c0bf274f3066b querytx

```

This command will:

 * Connect http://39.100.97.129:8545 node, and use querytx command specify txhash to query.
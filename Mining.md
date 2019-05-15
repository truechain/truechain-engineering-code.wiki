# CPU Mining with Getrue

To mine at truechain, you'll just need truechain client, Getrue. 


_**NOTE:** Ensure your blockchain is fully synchronised with the main chain before starting to mine, otherwise you will not be mining on the main chain._

When you start up your truechain node with `getrue` it is not mining by default. To start it in mining mode, you use the `--mine` [command line option](https://github.com/truechain/truechain-engineering-code/wiki/Command-Line-Options). The `-minerthreads` parameter can be used to set the number parallel mining threads (defaulting to the total number of processor cores). 

`Getrue --mine --minerthreads=4`

only mine fruit

`Getrue --minefruit --minerthreads=4`

You can also start and stop CPU mining at runtime using the console. `miner.start` takes an optional parameter for the number of miner threads.

```
> miner.start(8)
null
> miner.stop()
true
```
or

```
> miner.startFruit(8)
null
> miner.stop()
true
```

Note that mining for real TRUE only makes sense if you are in sync with the network (since you mine on top of the consensus block). Therefore the truechain downloader/synchroniser will delay mining until syncing is complete, and after that mining automatically starts unless you cancel your intention with `miner.stop()`.

In order to earn TRUE you must have your **coinbase** address set. This coinbase defaults to your [primary account](https://github.com/truechain/truechain-engineering-code/wiki/Managing-your-accounts). If you don't have an coinbase address, then `Getrue --mine` or `Getrue --minefruit`will not start up.

You can set your coinbase on the command line:

```
getrue --coinbase 1 --mine  2>> getrue.log // 1 is index: second account by creation order OR
getrue --coinbase '0xa4d8e9cae4d04b093aac82e6cd355b6b963fb7ff' --mine 2>> getrue.log
```

or

```
getrue --coinbase 1 --minefruit  2>> getrue.log // 1 is index: second account by creation order OR
getrue --coinbase '0xa4d8e9cae4d04b093aac82e6cd355b6b963fb7ff' --minefruit 2>> getrue.log
```

You can reset your coinbase on the console too:
```
miner.setCoinbase(etrue.accounts[2])
```

Note that your coinbase does not need to be an address of a local account, just an existing one. 

There is an option to add extra Data (32 bytes only) to your mined blocks. By convention this is interpreted as a unicode string, so you can set your short vanity tag.

```
miner.setExtra("trueminer")
...
debug.printBlock(131805)
BLOCK(be465b020fdbedc4063756f0912b5a89bbb4735bd1d1df84363e05ade0195cb1): Size: 531.00 B TD: 643485290485 {
NoNonce: ee48752c3a0bfe3d85339451a5f3f411c21c8170353e450985e1faab0a9ac4cc
Header:
[
...
        Coinbase:           a4d8e9cae4d04b093aac82e6cd355b6b963fb7ff
        Number:             131805
        Extra:              trueminer
...
}
```

You can check your hashrate with miner.getHashRate(), the result is in H/s (Hash operations per second).

```
> miner.getHashRate()
30
```

After you successfully mined some blocks, you can check the true balance of your coinbase account. Now assuming your coinbase is a local account:

```
> etrue.getBalance(etrue.coinbase).toNumber();
'34698870000000' 
```

In order to spend your earnings you will need to have this account unlocked.

```
> personal.unlockAccount(etrue.coinbase)
Password
true
```

You can check which blocks are mined by a particular miner (address) with the following code snippet on the console:

```
function minedBlocks(lastn, addr) {
  addrs = [];
  if (!addr) {
    addr = etrue.coinbase
  }
  limit = etrue.blockNumber - lastn
  for (i = etrue.blockNumber; i >= limit; i--) {
    if (etrue.getBlock(i).miner == addr) {
      addrs.push(i)
    }
  }
  return addrs
}
// scans the last 1000 blocks and returns the blocknumbers of blocks mined by your coinbase 
// (more precisely blocks the mining reward for which is sent to your coinbase).   
minedBlocks(1000, etrue.coinbase);
//[352708, 352655, 352559]
```

Note that it will happen often that you find a block yet it never makes it to the canonical chain. This means when you locally include your mined block, the current state will show the mining reward credited to your account, however, after a while, the better chain is discovered and we switch to a chain in which your block is not included and therefore no mining reward is credited. Therefore it is quite possible that as a miner monitoring their coinbase balance will find that it may fluctuate quite a bit. 

Mining success depends on the set block difficulty. Block difficulty dynamically adjusts each block in order to regulate the network hashing power to produce a 10 minute blocktime. Your chances of finding a block therefore follows from your hashrate relative to difficulty. The time you need to wait you are expected to find a block can be estimated with the following code:

**INCORRECT...CHECKING**
```
etrue = etrue.getBlock("latest").difficulty/miner.getHashRate(); // estimated time in seconds
Math.floor(etrue / 3600.) + "h " + Math.floor((etrue % 3600)/60) + "m " +  Math.floor(etrue % 60) + "s";
// 1h 3m 30s
```


# GPU mining

***

## Hardware

The algorithm is memory hard and in order to fit the DAG into memory, it needs 1-2GB of RAM on each GPU. If you get ` Error GPU mining. GPU memory fragmentation?` you havent got enough memory.

The GPU miner is implemented in OpenCL

not suport ASICs and FPGAs  therefore discouraged. 

To get openCL for your chipset and platform, try:
* [AMD SDK openCL](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk)
* [NVIDIA CUDA openCL](https://developer.nvidia.com/cuda-downloads)

## On Ubuntu
### NVIDIA

```
add-apt-repository ppa:graphics-drivers/ppa
apt-get install nvidia-418 nvidia-418-dev nvidia-opencl-dev nvidia-opencl-icd-418
```

## Mining  Software

The official Frontier release of `getrue` only supports a CPU miner natively. We are working on a [GPU miner](https://github.com/truechain/trueminer), Getrue however can be used in conjunction with `trueminer`, using the standalone miner as workers and `getrue` as scheduler communicating via [JSON-RPC](https://github.com/truechain/truechain-engineering-code/wiki/RPC-API). 

On Linux:
```
git clone https://github.com/truechain/trueminer.git
```

## GPU mining with trueminer 
To  miner with `getrue`:

```
wget https://github.com/truechain/truechain-engineering-code/releases/download/v1.0.1/getrue-linux-amd64-1.0.1-c617168.tar.gz
tar -zxvf getrue-linux-amd64-1.0.1-c617168.tar.gz

```

To install and build GPU `trueminer` from source:

```
cd trueminer
mkdir build
cd build
cmake ..
cmake -budid .
make install
```


To install and build CPU `trueminer` from source:

```
cd trueminer
mkdir build
cd build
cmake .. -DETHASHCL=OFF -DBINKERN=OFF -DETHASHCUDA=OFF -DAPICORE=ON -DETHASHCPU=ON
cmake -budid .
make install
```


The detail `trueminer` install  [trueminer readme.md](https://github.com/truechain/trueminer/blob/master/README.md)

To set up GPU mining you need a coinbase account. It can be an account created locally or remotely. 

### Using trueminer with getrue 

* trueminer solo CPU mode

```
./getrue  --datadir ./data --config ./data/config  --rpc --rpcaddr 127.0.0.1 --rpcport 8888 --rpcapi "etrue,net,web3,personal,admin,miner" --mine --remote -etherbase<coinbase> ----gcmode "archive" console
trueminer --cpu -P http://hostname:port

```

* trueminer solo GPU mode 

```
./getrue  --datadir ./data --config ./data/config  --rpc --rpcaddr 127.0.0.1 --rpcport 8888 --rpcapi "etrue,net,web3,personal,admin,miner" --mine --remote -etherbase<coinbase> ----gcmode "archive" console
trueminer -G -P http://hostname:port

```

* trueminer stratum  CPU mode
```
./getrue  --datadir ./data --config ./data/config  --rpc --rpcaddr 127.0.0.1 --rpcport 8888 --rpcapi "etrue,net,web3,personal,admin,miner" --mine --remote -etherbase<coinbase> ----gcmode "archive" console
trueminer --cpu -P stratum+tcp://WALLET.WORKER@hostname:port

```

* trueminer stratum GPU mode
```
./getrue  --datadir ./data --config ./data/config  --rpc --rpcaddr 127.0.0.1 --rpcport 8888 --rpcapi "etrue,net,web3,personal,admin,miner" --mine --remote -etherbase<coinbase> ----gcmode "archive" console
trueminer -G -P stratum+tcp://WALLET.WORKER@hostname:port

```


`gtrue` communicates with getrue on port 8888 (the default RPC port in geth). You can change this by giving the [`--rpcport` option](https://github.com/truechain/truechain-engineering-code/wiki/Command-Line-Options) to `getrue`.
trueminer will find get on any port. Note that you need to set the CORS header with `hostname:port`. 

Also note that you do **not** need to give `getrue` the `--mine` option or start the miner , and also need use  `--remote` to suport remote getwork . 

Use `trueminer -H ` get trueminer  a full list of available command

If the default for `trueminer` does not work try to specify the OpenCL device with: `--opencl-device X` where X is 0, 1, 2, etc.
When running `trueminer` with `-M` (benchmark), you should see something like:

    Benchmarking on platform: { "platform": "NVIDIA CUDA", "device": "GeForce GTX 750 Ti", "version": "OpenCL 1.1 CUDA" }


    Benchmarking on platform: { "platform": "Apple", "device": "Intel(R) Xeon(R) CPU E5-1620 v2 @ 3.70GHz", "version": "OpenCL 1.2 " }


**Note** hashrate info is not available in `getrue` when GPU mining. Check your hashrate with `trueminer`, `miner.hashrate` will always report 0 , so the  `trueminer`need add params  `-R`. 


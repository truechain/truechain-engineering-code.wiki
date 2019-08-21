## Building from source

### Building Getrue (command line client)

Clone the repository to a directory of your choosing:

```shell
git clone https://github.com/truechain/truechain-engineering-code
```

Checkout the lasted release branch: 
```shell
git checkout release/1.1
```

Install latest distribution of [Go](https://golang.org/) if you don't have it already.

Building `getrue` requires Go and C compilers to be installed:

```shell
sudo apt-get install -y build-essential
```

Finally, build the `getrue` program using the following command.
```shell
cd truechain-engineering-code
make getrue
```

You can now run `build/bin/getrue` to start your node.
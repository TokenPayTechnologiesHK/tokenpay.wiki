### Introduction

These are instructions and notes for developers who want to integrate TokenPay for listing the coin on an exchange.

Assuming a Linux-based system (instructions are Ubuntu specific, but for other Linux distributions or Unix-based systems it should be similar), the next steps are to be followed:

### Download the source code

`sudo apt-get install git`

`mkdir $HOME/build`

`cd $HOME/build`

`git clone --recurse-submodules https://github.com/TokenPayTechnologiesHK/tokenpay`

`cd $HOME/build/tokenpay`

### Install the libraries TokenPay depends on

`sudo install -y -q --no-install-recommends --no-upgrade libtool autotools-dev automake pkg-config zlib1g-dev libevent-dev bsdmainutils libboost-all-dev libseccomp-dev libcap-dev libminiupnpc-dev libqt5gui5 libqt5core5a libqt5webkit5-dev libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev libssl-dev qt5-default`

### Configure the build system

`./autogen.sh`

`./configure`

### Build the binaries

`make -j8`

After the build process completes, you should have the following binary:

`$HOME/build/tokenpay/src/tokenpayd`

That is the TokenPay daemon.

### Set-up data directory, config file and RPC credentials

`mkdir $HOME/.tokenpay`

`touch $HOME/.tokenpay/tokenpay.conf`

`echo rpcuser=$(cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 32 | head -n 1) >> $HOME/.tokenpay/tokenpay.conf`

`echo rpcpassword=$(cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 32 | head -n 1) >> $HOME/.tokenpay/tokenpay.conf`

### Launch the TokenPay daemon

Execute the freshly built binary:

`$HOME/build/tokenpay/src/tokenpayd`

You can give additional arguments to the daemon when launching it, depending on your needs. Options you might find useful include:

`-datadir=<dir>` if you created the data directory at a different location than `$HOME/.tokenpay`

`-printtoconsole` if you want traces to be printed to the console

See the full list of options with the following:

`$HOME/build/tokenpay/src/tokenpayd -?`

### Use the TokenPay blockchain RPC API

After having started the daemon (you have it running either in the background or in another terminal window, so if you were to look for it with `ps aux`, you would definitely see `tokenpayd` running), you can start using the RPC API.

If you don't have yet a RPC client setup in your own project, you can start testing the TokenPay RPC API using the very daemon binary you used for launching the blockchain client. So while `tokenpayd` is running, try calling an endpoint like this (probably from another terminal window):

`$HOME/build/tokenpay/src/tokenpayd getinfo`

You can get a list of all the API endpoints supported with the following:

`$HOME/build/tokenpay/src/tokenpayd help`

### Generate addresses

Generating a simple P2PKH address can be done via the `getnewaddress` RPC endpoint, for example:

`hello-world@hello-world:~/Desktop/tokenpay$ ./src/tokenpayd getnewaddress`

`TM17usURccu9y3k6ako5gFJz9xHDX2q527`

Keep in mind that for the TokenPay Mainnet, P2PKH addresses will always start with a capital `T`.

If you'd like to generate a multisignature address instead, like it is frequently the case for exchanges, this can be done using the `addmultisigaddress` RPC endpoint.

For example, to generate a multisignature address where 3 out of 5  signatures are required for spending, we can use something like below. Note that we provide the minimum number required (3) and the full list of addresses (5 addresses in this case).

`hello-world@hello-world:~/Desktop/tokenpay$ ./src/tokenpayd addmultisigaddress 3 "[\"TX43ozaMKztaiwfZN9QfXUyYk9xphb4H9G\", \"TMzgmPaa31GAuHSca7LtBZBRPJGgvijj8a\", \"TT7oo1BWr9iUwyJ1WykWg7FLWfWzkhTXW2\", \"TX5x7BsoFDoyaysETW9ohXq8ZfLGWDBpNb\", \"TYmwHDCwsncS1G2TuLRFGeuctqJJA1dcKq\"]"`

`t158682qNHpxPnH4LYCikgqJBKoVsPyhhg`

The same API call made with an actual raw JSON-RPC request using the `curl` client looks like this:

`hello-world@hello-world:~/Desktop/tokenpay$ curl --data-binary '{"jsonrpc":"2.0","id":"0","method":"addmultisigaddress","params":[3, ["TX43ozaMKztaiwfZN9QfXUyYk9xphb4H9G", "TMzgmPaa31GAuHSca7LtBZBRPJGgvijj8a", "TT7oo1BWr9iUwyJ1WykWg7FLWfWzkhTXW2", "TX5x7BsoFDoyaysETW9ohXq8ZfLGWDBpNb", "TF4GKyLfH7Bzq8Yr5QBPmXtsZKtxsQP57c"]]}' -H 'content-type:text/plain;' http://rpcusername:rpcpassword@localhost:8800`

`{"result":"shkWtdJLrD2HdznL7vyaracZMS7XnJGnVF","error":null,"id":"0"}`

Keep in mind that for the TokenPay Mainnet, P2SH addresses (like multisignature addresses or any other type of smart contract address) may start with either a lowercase `t` OR with a lowercase `s`. So both are possible, as you can see from the examples above.

Do not mistake Mainnet P2SH addresses with Testnet P2PKH addresses (which always start with lowercase `t`) or with Mainnet/Testnet stealth addresses (which always start with lowercase `s`, but are nearly three times as long as normal P2PKH/P2SH addresses).

The Testnet is only accessible when the daemon is launched with `-testnet` option (and if you're calling RPC endpoints via the daemon then you need to specify `-testnet` there as well like `./tokenpayd -testnet getinfo`), so unless you have been using the `-testnet` option purposefully, there should not be any confusions and `t`/`s` addresses that are 25-35 characters long will indeed be Mainnet P2SH ones.

### Use the correct amount of fee when sending transactions

In Progress -- TODO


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

### Create transactions without using the wallet software and determine the correct fee

You can use the RPC API for sending funds via endpoints like `sendtoaddress` or `sendmany`. In this case the wallet software will know exactly how to build the transaction and what fees are necessary. Everything will work like a charm without any intervention from your side besides calling the right endpoints with the expected parameters.

However, as it is usually the case with exchanges, you have your own infrastructure and software for sending out payments so most likely you would rather create the transaction yourself. Maybe you are using libraries like [bitcoinjs-lib](https://github.com/bitcoinjs/bitcoinjs-lib), [libbitcoin](https://github.com/libbitcoin/libbitcoin-system) or [bitcoinj](https://github.com/bitcoinj/bitcoinj) or maybe you are building the raw transaction yourself without any library -- this is all depending on your specific needs, environment and techstack.

There are two things you need to take into account when creating transactions with software other than the official TokenPay client:
- the structure of a TPAY transaction is a tiny bit different from an ordinary Bitcoin-based-blockchain one
- the fee needed for successfully broadcasting the transaction might not be the usual 0.0001 TPAY

Let's tackle these two issues one by one. Firstly, the difference in the data format and structure of the transaction.

A TokenPay transaction respects the same format of a [Bitcoin transaction](https://en.bitcoin.it/wiki/Protocol_documentation#tx), except that there is no witness data (so no 2-byte flag after the `version` field and no `tx_witnesses` field) and, additionally, there is an extra field after the `version` field called `nTime` which is an unsigned 32-bit integer and represents the Unix timestamp when the transaction has been created. You can take a look at [how we customized bitcoinjs-lib](https://github.com/devalexn/bitcoinjs-lib/commit/a3de0396df0020678fd9574bb3334130c33d5870) to include this extra `nTime` field in the transactions it produces. Similar easy modifications can be done to any library that knows how to build Bitcoin transactions.

Secondly, let's see how you can figure out what amount of fee you need to include for the successful broadcast and acceptance of your transaction.

When creating the transaction, include first a basic, default fee of 0.0001 TPAY. Build the transaction (completely with signatures and everything) and then get the raw hex output. Then use the RPC API endpoint `estimatesmartfee` like this:

`hello-world@hello-world:~/Desktop/tokenpay$ ./src/tokenpayd estimatesmartfee 0100000080b9c35c012eb9a04d0e8985c5a45feb425aeeba18d97d71d493d419097fbbae8183db28390100000049483045022100e4a6134e85362a226417bff48e6128cc9edbef5e97de9f1a0a88afb4342062f00220473e8b565f8405312b4ec4a18f569fb8c17fc930a0f7e0d61db2ea46b79d5c0301ffffffff02000000000000000000a08ecb771900000023210300f7d2773a529cebea627600e6f2e6722eb338d8991cb6053d1a6d0f13da9504ac00000000`

`{`
`"fee" : 10000`
`}`

The response you get will be in satoshis. So 10000 satoshis is the default 0.0001 TPAY fee.

If the response was a larger amount, just update the fee and rebuild the transaction. Most of the time this will be enough and the updated value will be sufficient for the transaction.

However, if you want to be absolutely bullet-proof, a 100% correct algorithm would keep calling `estimatesmartfee` until the response will be the exact same amount that had been used when creating the transaction that was passed to `estimatesmartfee`.

In other words, if you got a response other than the amount you just used, you would need to update the value and repeat the process until the response you get is the amount you use. I really cannot imagine more than a handful of cases where this might be required, but as I said, for bullet-proof implementation this algorithm should run as a loop.

Finally, when you have the correct hex, just call the `sendrawtransaction` endpoint with that hex and that's it, your transaction will now be propagated across the network.

`hello-world@hello-world:~/Desktop/tokenpay$ ./src/tokenpayd sendrawtransaction 0100000080b9c35c012eb9a04d0e8985c5a45feb425aeeba18d97d71d493d419097fbbae8183db28390100000049483045022100e4a6134e85362a226417bff48e6128cc9edbef5e97de9f1a0a88afb4342062f00220473e8b565f8405312b4ec4a18f569fb8c17fc930a0f7e0d61db2ea46b79d5c0301ffffffff02000000000000000000a08ecb771900000023210300f7d2773a529cebea627600e6f2e6722eb338d8991cb6053d1a6d0f13da9504ac00000000`

`da4083869283f6dac73a93737fe86473622b762ca1023af4b3db40d45c5ac5d7`

The API will respond with the ID of your freshly broadcasted transaction if the process was successful or otherwise it will indicate what errors occurred.

### Final notes

This wiki does not aim to be an exhaustive tutorial so there might be corner cases that have not been described or build issues or other kind of other problems.

Shall you have any issue with integrating TokenPay into your exchange, please feel free to e-mail the lead developer directly at tserbana@tokenpay.com.
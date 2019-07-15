These are instructions and notes for developers who want to integrate TokenPay for listing the coin on an exchange.

Assuming a Linux-based system (instructions are Ubuntu specific, but for other distributions it should be very similar), the next steps should be followed:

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

You can give additional arguments to the daemon when launching it depending on your needs. Options you might find useful include:

`-datadir=<dir>` if you created the data directory at a different location than `$HOME/.tokenpay`

`-printtoconsole` if you want traces to be printed to the console

See the full list of options with the following:

`$HOME/build/tokenpay/src/tokenpayd -?`

### Use the TokenPay blockchain RPC API

After having started the daemon (you have it running either in the background or in another terminal window, so if I were to look for it with `ps aux` I would definitely see `tokenpayd` running), you can start using the RPC API.

If you don't have yet a RPC client setup in your own project, you can start testing the TokenPay RPC API using the very daemon binary you used for launching the blockchain client. So while `tokenpayd` is running, try calling an endpoint like this (probably from another terminal window):

`$HOME/build/tokenpay/src/tokenpayd getinfo`

You can get a list of all the API endpoints supported by this:

`$HOME/build/tokenpay/src/tokenpayd help`

### Generating addresses

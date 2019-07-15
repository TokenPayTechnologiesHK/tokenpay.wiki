These are instructions and notes for developers who want to integrate TokenPay for listing the coin on an exchange.

Assuming a Linux-based system (instructions are Ubuntu specific, but for other distributions it should be very similar), the next steps should be followed:

Install git

`sudo apt-get install git`

Clone the repository:

`mkdir $HOME/build`
`cd $HOME/build`
`git clone --recurse-submodules https://github.com/TokenPayTechnologiesHK/tokenpay`
`cd $HOME/build/tokenpay`

Install dependencies

`sudo install -y -q --no-install-recommends --no-upgrade libtool \`
                                                        `autotools-dev \`
                                                        `automake \`
                                                        `pkg-config \`
                                                        `zlib1g-dev \`
                                                        `libevent-dev \`
                                                        `bsdmainutils \`
                                                        `libboost-all-dev \`
                                                        `libseccomp-dev \`
                                                        `libcap-dev \`
                                                        `libminiupnpc-dev \`
                                                        `libqt5gui5 \`
                                                        `libqt5core5a \`
                                                        `libqt5webkit5-dev \`
                                                        `libqt5dbus5 \`
                                                        `qttools5-dev \`
                                                        `qttools5-dev-tools \`
                                                        `libprotobuf-dev \`
                                                        `protobuf-compiler \`
                                                        `libqrencode-dev \`
                                                        `libssl-dev \'
                                                        `qt5-default`

Compile Tokenpay
Configure the toolchain:

./autogen.sh
./configure --enable-gui
Compile the code:

make -j8
The -j option specifies the number of compile jobs to run in parallel. I usually run 2 jobs per CPU core. So if you are sporting a quad core CPU, feel free to use -j8. Otherwise, adapt this value to whatever works best for your setup.

After the build process completes, you should have two binaries in the src folder:

tokenpayd - just the daemon, no GUI
tokenpay - GUI version
Simply copy any one of these in your $PATH.
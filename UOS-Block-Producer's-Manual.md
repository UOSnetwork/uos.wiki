# Intent

The intent of this document is to provide guidance and best practices around the setup and configuration of a UOS block producing “node”. This is intended for a technical audience, such as system administrators, as a certain level of experience, and fundamental understanding of the concepts described herein is expected.

# System requirements
Ubuntu 16.04 LTS that has been fully updated and rebooted (Ubuntu 18.x.x LTS has also been reported to work but everything below is built on v.16)


`sudo apt update`

`sudo apt upgrade`


Install the additional libs:

`Debian/Ubuntu: apt -y install libboost-all-dev`

`CentOS7: yum -y install boost-devel`

# Best Practices
You never want to run anything with root access. If all you have is a root account, create a new account with sudo privileges. (Sudo privileges can be removed after your first build)

`adduser <username>`

`usermod -aG sudo <username>`

`usermod -m -d /uosdata <username>`

Exit your root session, and login as the newly created user.
## Time sync
Its essential that all BP instances are set to sync with a time server. Here's an excellent article on setting up NTP on Linux: https://www.digitalocean.com/community/tutorials/how-to-set-up-time-synchronization-on-ubuntu-16-04

# Building UOS
Note: The paths shown here are only examples, feel free to specify paths that work for your environment.
Create a working directory for the UOS software, and change to that directory. In our example, we're using the existing home directory for our newly created (non-root) user located at /uosdata.

`cd /uosdata/`

Clone the UOS code repository:
`git clone https://github.com/UOSnetwork/uos`

`cd uos`

`git submodule update --init --recursive`

`./eosio_build.sh -s UOS`

If you have never run the build script before, it will install all the prerequisites (this is where sudo privileges are required) and build the UOS software. You do not need to run this script as sudo as it will ask you for a sudoers password during the install process. Depending on your instance's cpu power, this script will take some time to run, so be patient.
Finally, run the install script:

`sudo ./eosio_install.sh`

Once installation is complete, verify the compiled version of nodeos:

`nodeos --version`

# Key Management
Create the multiple keys pairs to run a BP node.

_Note: if you added the "cleos" command to your path, you can call cleos from anywhere. If not, you'll need to specify the entire path as below:_

`/uosdata/src/build/programs/cleos/cleos`

Create 3 different keys for owner, active and producer, using this command:

`cleos create key --to-console`

Label ("owner", "active", "producer") and securely record (ie: encrypt) the resulting public and private key pairs. KEEP THESE KEYS SAFE!

# Accounts
To create an account contact one of the launch group member on telegram channel.

# Working with Nodeos
The nodeos program is one of the core components of UOS. To see all the available options for nodeos, consult the docs (https://developers.eos.io/eosio-nodeos/docs) or simply use the help command:

`nodeos --help`

Create a working directory for UOS data (ie: /uosdata/data/), and change to that directory. The paths shown here are only examples, so feel free to specify paths that work for your environment. However, it is critical that this is a separate directory from the directory where the UOS software was built (/uosdata/src/). In our example, we're using the home directory for our newly created (non-root) user located at /uosdata.

`mkdir data`

`cd data`

Create a config.ini file in the /uosdata/data/ directory.
You'll need to change/update the following values:

`agent-name = "{producer_name}"`

`producer-name = {producer_name}`

`signature-provider = {Public_key}=KEY:{private_key}`

replace the list of p2p peers at the end of the file with the current list:

`p2p-peer-address = node-1.uos.network:9876`

`p2p-peer-address = node-2.uos.network:9876`

`p2p-peer-address = node-3.uos.network:9876`

`p2p-peer-address = node-4.uos.network:9876`

`p2p-peer-address = node-5.uos.network:9876`

Download the **[genesis.json](https://github.com/UOSnetwork/uos.docs/blob/master/testnetv1/genesis.json)** file to the /uosdata/data/ directory.
You can now start nodeos. For the first time, you will need to reference the **genesis.json** file. In the case you tried to start nodeos prematurely, you'll need to delete all blocks using the following command:

`nodeos --delete-all-blocks --data-dir /uosdata/data/ --genesis-json /uosdata/data/genesis.json --config-dir /uosdata/data "$@" > /uosdata/data/stdout.txt 2> /uosdata/data/stderr.txt &`

You can verify whether nodeos is running by checking:

`ps -elf | grep nodeos`

With nodeos running, you should now be able to run:

`tail -f /uosdata/data/stderr.txt`

After being fully synced, you can start nodeos in the future with:

`nodeos --data-dir /uosdata/data --config-dir /uosdata/data "$@" > /uosdata/data/stdout.txt 2> /uosdata/data/stderr.txt &`

When your node is fully synced, you will see a block every .5 seconds in stderr.txt.
nodeos can be gracefully stopped with:

`pkill nodeos`

# Registration
Finally, you must register your node on the chain as a block producer. To register, issue the following command:

`cleos system regproducer <producer name> <producer public key> <producer website> <three digit ISO location code>`

Your account is now registered as a producer on the testnet.

# Maintenance
BPs are expected to perform regular maintenance. Prior to initiating maintenance, you must unregister your producing instance, you can use the following command:

`cleos system unregprod <producer name>`

# Resources
EOSIO Wiki: 
https://developers.eos.io/

Tools and scripts to monitor EOS BP:

https://github.com/eossv/bp-tools

https://uptimerobot.com/

https://github.com/cypherglassdotcom/windshield

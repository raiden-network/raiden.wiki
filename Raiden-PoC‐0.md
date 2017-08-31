# First Raiden Transaction

## 31-09-2017: THIS IS VERY OUTDATED. Please see the [documentation](http://raiden-network.readthedocs.io/en/stable/index.html) for latest release notes.

[Raiden](http://raiden.network) is a payment channel implementation which provides scalable, low latency, and cheap token transfers for Ethereum.

Our team has just finished the [first proof of concept version](https://github.com/raiden-network/raiden/milestone/1) which implements a working core of Raiden. It enables off-chain transfers of any [ERC-20](https://github.com/ethereum/EIPs/issues/20) based token using a network of payment channels. The opening, closing and settlement of channels take place on the Ethereum blockchain.

The first transaction was sending tokens from a Raiden client in Copenhagen to one in Mumbai mediated by a node in Florianópolis. The opening, closing, and settlement of channels took place on the Ethereum testnet, while the actual transfers happened off-chain. You can see the involved on-chain transactions here:

![First raiden transaction animated](https://github.com/raiden-network/raiden/raw/master/docs/pics/raiden_tx_0.gif)

- [Transaction creating the token](http://testnet.etherscan.io/tx/0x89075620b034f21b0ce4431e143093fae217627f06055912707066aaccff7b0b)

- [Transaction opening and funding channel between the Copenhagen and Florianópolis nodes](http://testnet.etherscan.io/tx/0x72be1a1f903a0a31c0ab9841ff31ab0330c44681fde06548095d53446eaaa505)

- [Transaction opening and funding channel between the Florianópolis and Mumbai nodes](http://testnet.etherscan.io/tx/0x57887f4fc77b482d07d8f8c6cf0d82a9de39a1a5bd349a8a62de6552ae56b710)

- [Transaction from Florianópolis depositing to Copenhagen channel](http://testnet.etherscan.io/tx/0x3c30cb06c054242126ab29cf64e98f5ba26873ec2f1cf71d15239692b2a720e1)

- [Transaction from Florianópolis depositing to Mumbai channel](http://testnet.etherscan.io/tx/0x69854018691eb4431dc7b98ad42a343b950ef94d48de1b6be521595cfa791cbb)

- [Transaction closing the Copenhagen <--> Florianópolis channel after mediated transfers were made](http://testnet.etherscan.io/tx/0x7831fd9fff1f471816b044253d6f40d38ba84cb5404388d681d90ff66b312129)

- [Transaction closing the Mumbai <--> Florianópolis channel after mediated transfers were made](http://testnet.etherscan.io/tx/0xad08fe2c47e0152332a093ac2cacbf355a75651a5b769a3cb4c94e778e341205)

- [Transaction settling the balances of the Copenhagen <--> Florianópolis channel and paying out the tokens representing the mediated transfers](http://testnet.etherscan.io/tx/0x2dee7855eaeb86ad84a5e492a4bb2b3ae69f0f0d8aed0f3075003bb7c8e1de28)

- [Transaction settling the balances of the Mumbai <--> Florianópolis channel and paying out the tokens representing the mediated transfers](http://testnet.etherscan.io/tx/0xffe76214ca636bf0df65f092e30e841e2cdab271359d627ba47439e51b21c332)

This PoC was the first in a series of [milestones](https://github.com/raiden-network/raiden/milestones) leading to a beta version scheduled for Q4/2016.

We would like to thank [Omise](http://omise.co), our partners in the Asia-Pacific region, for their support in enabling the development of Raiden at its earliest stage. We would also like to thank [Wanxiang Blockchain Labs](http://www.blockchainlabs.org/) for their generous grant which further aided the process. [brainbot technologies](http://brainbot.com) would also like to thank its development team for their hard work to deliver this milestone.

If you have any questions, please join our [gitter channel](https://gitter.im/raiden-network/raiden).

## Getting started with Raiden

**06/2017: Please note that this is outdated. Newer instructions are to be expected with the upcoming Developer Preview release.**

Even though the current milestone implements the core features of the system, it is still in its infancy, i.e., not production ready. 
Nonetheless, below we describe how to setup Raiden and facilitate transfers as a starting point for curious developers.

#### System dependencies

You will need to have some system dependencies installed:

- the [`solc` compiler](http://solidity.readthedocs.io/en/latest/installing-solidity.html)

- the [system dependencies for pyethapp](https://github.com/ethereum/pyethapp/#installation-on-ubuntudebian)

#### Install
If you want to try out Raiden you can follow these steps:

```
git clone https://github.com/raiden-network/raiden.git
```

```
cd raiden
```

As always it's advised to create a new `virtualenv` to run Raiden in.

Install the requirements:

```
pip install -e .
```

From here tests can be found in `raiden/tests/`.

#### Run
After you have cloned Raiden you can start it with the following command:

Note: you need to have an [ethereum node](http://ethdocs.org/en/latest/ethereum-clients/) running on the ["Morden" testnet](https://github.com/ethereum/wiki/wiki/Morden) with `rpc` enabled.

```
raiden --external-listen-address <yourExternalIP>:<yourForwardingPORT>
```
[`[0]`](#0) [`[1]`](#1)

Note: there will be some other parameters set per default, such as:
- `--eth-rpc-endpoint 127.0.0.1:8545` the rpc-endpoint of your ethereum client 
- `--listen-address 0.0.0.0:40001` the local listen address for your raiden node
- `--registry-contract-address 07d153249abe665be6ca49999952c7023abb5169` points to the deployed contract on the morden testnet
- `--discovery-contract-adress 1376c0c3e876ed042df42320d8a554a51c8c8a87` points to the deployed contract on the morden testnet

This will prompt for the private key corresponding to the account you are using on the test net. Provide it, and you are ready to go [`[2]`](#2). 

#### The Raiden console
When you're in the Raiden console, to open a channel and make a transfer, complete the following steps:

1. Add the token you want to transfer in the payment channel [`[3]`](#3)

    ```python
    token_address = 'address of the token you want to add without leading 0x'
    ```

    or if you want to create your own token

    ```python
    token_address = tools.create_token(initial_alloc=1000, name="mytoken", symbol="MT", decimals=2)
    ```

2. Specify the address of the node you want to interact with. This could be a second local node of your own or a fellow Ethereum enthusiast. Let's assume, for the sake of simplicity, that your name is Alice and your channel partner's name is Bob (if you're short of a partner to play around with, you can ask for peers in [our gitter channel](https://gitter.im/raiden-network/raiden)!)

    ```python
    bob = 'address of partner without leading 0x'
    ```
3. Make sure, you and your peer are able to ping each other:

    ```python
    tools.ping(bob)
    ```
If the network settings are correct, this should return `True`. Bob should do the same. [`[0]`](#0)

4. Open a channel with Bob (your account must have at least the `amount` as balance of the transferred token)

    ```python
    tools.open_channel_with_funding(token_address, bob, amount)
    ```

5. (optional) Bob can deposit to the channel. He must have some tokens in order to deposit. Alice represents your address.

    ```python
    raiden.api.deposit(token_address, alice, amount)
    ```

6. Make a transfer(s). Feel free to make as many as you want, and in both directions.

    Alice -> Bob
    ```python
    raiden.api.transfer(token_address, 73, bob)
    ```

    ```python
    raiden.api.transfer(token_address, 42, bob)
    ```

    optional:
    Bob -> Alice
    ```python
    raiden.api.transfer(token_address, 50, alice)
    ```

7. Check the state of the channel. This will give you an excellent overview of the channel, where you can see funding, balances, etc.

    ```python
    tools.channel_stats_for(token_address, bob, pretty=True)
    ```

8. Once you're satisfied with the amount of transfers you've carried out, you can close the channel

    ```python
    raiden.api.close(token_address, bob)
    ```

9. In order for the channel to pay out, it must be settled. This can be done ten blocks after the channel has been closed. This timeout exists so that nodes can provide more up to date transfers if a partner node tries to cheat.

    ```python
    raiden.api.settle(token_address, bob)
    ```

10. You will now see that your balance of the token has changed or check that Bob's balance changed. [`[3]`](#3)

    ```python
    asset.balance_of(raiden.address)
    ```

    ```python
    asset.balance_of(bob)
    ```

### Further Experiments 
You've now performed your first Raiden transfer. Congratulations!
Albeit a pretty boring direct transfer. Raiden really gets interesting when doing mediated transfers. This is possible with node channels in the system that form a connected graph. An example of this could be if Alice had a channel with Bob, and Bob had a channel with Charlie. Both channels handle the same token. Alice could then create a transfer to Charlie without having an open channel to Charlie. This is possible since the transfer is mediated through Bob, which both, Alice and Charlie, have a channel with.

Feel free to play around, create more transfers, etc., but be advised that this version of the smart contract does not allow you to open a [channel with the same partner and asset](https://github.com/raiden-network/raiden/issues/93) after it's been closed.

#### Fineprint
##### [0]
At this point, there is no battle tested NAT-punching mechanism implemented. That means that you need to [open up and forward a port](http://portforward.com/english/routers/port_forwarding/) for your raiden node manually. The forwarding should point to your `listen_address` which is your computers LAN-IP and the port 40001 per default.

However, there is an experimental UPnP NAT-port mapper. If you don't have access to your router, and you're lucky, you can use these steps to request a NAT port mapping via UPnP and update the `discovery` manually, once you are in the Raiden console:

```python
# install requirement
%sx pip install miniupnpc
from raiden.network import nat
external_ip, external_port = nat.open_port(40001)  # the portnumber from `--listen-address`
# if this doesn't throw an error:
print external_ip, external_port  # see if this looks reasonable
# now update the discovery contract:
discovery.register(raiden.address.encode('hex'), external_ip, external_port)
```

Now ask your peer to `tools.ping(<your raiden address>)`.

##### [1]
`external-listen-address` should point to your public IP address and the external port you forwarded. A quick way to get your public IP-address is the command: 
```
curl http://myexternalip.com/raw
```

##### [2]
If you don't know how to retrieve your private key here's one way to do it:
```python
# ipython
...
In [1]: import json

In [2]: from pyethapp.accounts import Account

In [3]: with open('<path/to/keystore/and/keyfile>') as f:
    keyfile = json.load(f)

In [4]: account = Account(keyfile)

In [5]: account.unlock('yourpassword')

In [6]: account._privkey.encode('hex')
Out[6]: '0123........abcdef'  # your privatekey, paste this on the `raiden` prompt when asked for 'Privatekey'
```


##### [3]
There is the `tool` object in the `raiden` client, that helps you to mint a new token for yourself and your peers:
    `tools.create_token?` will show you the parameters for token creation. E.g.:
```python
token_address = tools.create_token(initial_alloc=1000, name="mytoken", symbol="MT", decimals=2)
asset = raiden.chain.asset(token_address.decode('hex'))
asset.proxy.transfer(bob, 100)
```
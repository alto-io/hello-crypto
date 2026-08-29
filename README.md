# Hello Crypto


The "Hello World" of blockchain and cryptogames! (ノ ˘_˘)ノ 。゜。ﾟ

Live demo here: <https://polats.github.io/hello-crypto>

## Quickstart

To just run the project, install [Node and npm](https://nodejs.org/en/), and then run lite-server:

```
npm install -g lite-server
lite-server

```
## Creating It From Scratch
If we want to learn how the pieces come together, it helps to go through the process of creating the Hello Crypto app ourselves.

We can break it down into 3 parts:

* (1) interacting with the Ethereum blockchain in your app,
* (2) creating our own ERC20 token, and
* (3) deploying it on the blockchain.

----

### Interacting with the Ethereum Blockchain in Your App

#### 1. Install Metamask

If you haven't yet, install the [Metamask Extension](https://metamask.io/) on your browser.

In order to interact with the blockchain, we will need a wallet address from which to call transactions from. Currently the easiest way to create one is by using Metamask. And since we're making a web app, Metamask also conveniently provides us helper functions that we'll be using later.

#### 2. Create a new project directory and copy starter files

Create a new directory, and then copy the following files from the Hello Crypto project onto that directory:

```
index-2.html
js/web3.min.js
js/truffle-contract.min.js
```

Rename index-2.html to index.html:

```
mv index-2.html index.html
```

The javascript libraries we copied over are [web3.js, the Ethereum Javascript API](https://github.com/ethereum/web3.js) and [truffle-contract](https://github.com/trufflesuite/truffle-contract), a library to help us call Blockchain contracts.

#### 3. Use lite-server to run the app

Install lite-server and run the app:

```
npm install -g lite-server
lite-server
```

The browser should automatically start the web app from index.html and you should see a screen similar to the one below:

![Alt text](ss/1.png?raw=true "First Run")

The app uses our wallet account in Metamask and the web3.js library to interact with the blockchain-- it queries the account's ETH balance, and uses Javascript to display them on the page. If your wallet has ETH it should show the current amount here.

**Note:** The SIM Balance error is expected, it appears since we don't have that custom token's smart contract deployed on the blockchain. We will fix that in the next section.

----

### Creating Our Own ERC20 Token

Creating a custom ERC20 Token is usually the first use case for those learning how to deploy smart contracts. We'll see how to do this using a simple workflow, and then integrate the ERC20 Token it with our web app.

#### 1. Set up Truffle then truffle init

[Truffle](http://truffleframework.com/) is the easiest Ethereum development framework to learn, and is a good fit for us since we've already started using Node and NPM for our web app. Install it via the terminal:

```
npm install -g truffle
```
And then initialize our project by typing:

```
truffle init
```

Once done you'll see a bunch of new files and directories created in our project directory. These are Truffle's deployment scripts and config files.

#### 2. Install OpenZeppelin

We will be using the example token smart contract from [OpenZeppelin](https://github.com/OpenZeppelin/zeppelin-solidity). This is a good starting point as they're peer-reviewed smart contracts that follow standards defined by the community. We can use them by simply downloading them also from npm:

```
npm install @openzeppelin/contracts
```

You should see a node_modules/@openzeppelin folder once the command completes.

#### 3. Open StandardToken.sol

This is almost a copy of `@openzeppelin/contracts/token/ERC20/ERC20.sol` which implements the IERC20.sol contract interface but instead of having private member variables we will leave them as public.

#### 4. Open SimpleToken.sol

This is our own ERC-20 custom token which inherits from StandardToken.

![Alt text](ss/2.png?raw=true "Change Import")

#### 4. Add Deployment Script

We then need to add a deployment script to the migrations folder so that truffle can deploy our SimpleToken to a blockchain. Create a **2_deploy_token.js** file in the migrations directory, and add the following lines:

```
var SimpleToken = artifacts.require("SimpleToken");

module.exports = function(deployer) {
  deployer.deploy(SimpleToken);
};
```

![Alt text](ss/3.png?raw=true "Deployment Script")

#### 5. Create local blockchain with truffle develop

We now setup a local test blockchain by using Truffle, which can be done simply by typing:

```
truffle develop
```
![Alt text](ss/4.png?raw=true "Truffle Develop")

Once successful we should see the same screen, with us entering the truffle develop console.

#### 6. Deploy the smart contract via truffle migrate

Now that we have a local test blockchain, we can try deploying the SimpleToken contract that we copied from OpenZeppelin. We can do this from within the truffle develop console by typing in:

```
migrate
```

This will compile our smart contracts into JSON under the build folder, and also deploy the smart contracts unto the local blockchain. A successful run would look similar to the screen below.

![Alt text](ss/5.png?raw=true "Truffle Migrate")

Congratulations, you have just deployed an ERC20 Token onto a blockchain! (It's on a local development blockchain for now, we'll see how to deploy to live blockchains in the next section)

#### 7. Connect to the local blockchain from Metamask

Now that we've deployed our contract on a local blockchain, let's see it in action on our web app. Go back to our running web app on the browser (if you closed it, open a new tab and start **lite-server** again).

In Metamask, change the network that we're connecting to by clicking the dropdown on the upper left of the extension's page. Select **Custom RPC**, and input the default host used by truffle develop: **http://localhost:9545/**

You should see the error we had previously is now gone, as our web app is now successfully querying the custom token balance from the local blockchain.

![Alt text](ss/6.png?raw=true "Local Blockchain")

**Note:** Truffle uses the first account in Truffle develop as the contract creator. In the screenshot above, we imported that account in Metamask using its private key. As the OpenZeppelin SimpleToken sets the contract creator as the holder of all the initial supply of our custom token, we see that the Truffle Account's Sim balance contains exactly that.

We now have a working web app that can read balances from your wallet. In this next part we'll actually move things around: first by sending transactions from the Truffle console, then from the web app itself, and finally by deploying everything to a public testnet so anyone with a wallet can use it.

Since Truffle develop (v5+) forks web3 1.x, the console exposes a modern, promise-based web3 API. The examples below reflect that.

## Part II: Interacting with Your Contract

### Send ETH from the Truffle console

From within the truffle develop console (the one we opened in the previous section), we can move ETH between the accounts that Truffle generated for us. When you ran `truffle develop`, it printed 10 accounts; the first one is the contract creator and starts with all the ETH.

First, take a look at the accounts Truffle set up for us:

```
web3.eth.getAccounts().then(accounts => console.log(accounts))
```

The contract creator is the first account. Let's give ourselves a short-hand name for the sender and the recipient, then check their balances:

```
const sender = (await web3.eth.getAccounts())[0];
const recipient = (await web3.eth.getAccounts())[1];
```

Check both balances (they're returned in wei, the smallest unit, so the numbers are large):

```
web3.eth.getBalance(sender).then(b => console.log(web3.utils.fromWei(b, 'ether')))
web3.eth.getBalance(recipient).then(b => console.log(web3.utils.fromWei(b, 'ether')))
```

Now send 1 ETH from the sender to the recipient. We say `value` in wei, so `web3.utils.toWei('1', 'ether')` is 1 ETH:

```
web3.eth.sendTransaction({ from: sender, to: recipient, value: web3.utils.toWei('1', 'ether') })
  .then(tx => console.log(tx.transactionHash))
```

Re-check the balances (with `fromWei`) and you'll see the sender's went down and the recipient's went up.

### Send SIM (our custom token) from the Truffle console

ETH is the platform currency, but SIM is our own ERC20 token deployed as a smart contract. ETH transfers are built into the chain; SIM transfers are calls to our contract. Let's interact with it through truffle-contract.

Grab a reference to the deployed contract and to the recipient account:

```
const simpleToken = await SimpleToken.deployed();
const sender = (await web3.eth.getAccounts())[0];
const recipient = (await web3.eth.getAccounts())[1];
```

Check the total supply and both balances. The creator was assigned the full initial supply, so `balanceOf(sender)` should equal `totalSupply`:

```
simpleToken.totalSupply().then(t => console.log(t.toString()))
simpleToken.balanceOf(sender).then(b => console.log(b.toString()))
simpleToken.balanceOf(recipient).then(b => console.log(b.toString()))
```

Notice the balances are returned as Big Numbers. That's because a uint256 can be far larger than Javascript's safe integer range, so web3 returns a BN object. Use `.toString()` to see the actual number.

Now transfer 5000 SIM to the recipient:

```
simpleToken.transfer(recipient, 5000).then(tx => console.log(tx.tx))
```

Check `balanceOf` again for both accounts. The recipient now has 5000 SIM and the sender has 5000 less.

## Part III: Sending SIM from the Web App

Doing this on the console is great for learning, but our web app should let anyone with the contract interact from the browser. The way you wire this up:

1. `index.html` already loads `js/web3.min.js` and `js/truffle-contract.min.js`, which give the page the web3 and truffle-contract APIs it needs to talk to the chain.
2. In **js/app.js**, after instantiating `simpleTokenContract`, expose it globally so we can call transfer from the page:

```
simpleTokenContract.deployed().then(function(instance) {
  window.simpleTokenInstance = instance;
});
```

3. Add a button in **index.html** (next to the rain button) and wire it up in **js/app.js**:

```
document.getElementById('send-sim').onclick = function() {
  var recipient = document.getElementById('recipient').value;
  window.simpleTokenInstance.transfer(recipient, 5000)
    .then(function(tx) { console.log('Transferred!', tx.tx); })
    .catch(function(err) { console.error(err); });
};
```

Because Metamask is injected into the page, it will prompt you to confirm each transfer, and the transaction gets signed with your wallet and broadcast to whatever network the page is pointed at. That's the key difference from the console version: the signing happens in your browser.

## Part IV: Deploy on the Blockchain

Everything so far ran on a local test blockchain. To deploy to a public testnet so the app works for anyone, we need a wallet account of our own, some free test ETH, and a way to sign transactions off-chain.

### 1. Install Metamask and get some test ETH

If you haven't already, install the [Metamask extension](https://metamask.io/). Create a wallet and write down the twelve-word **mnemonic** — this is what generates and controls your account, so keep it secret. Use the built-in faucet (or a public Ropsten faucet) to send some free test ETH to your Metamask account.

### 2. Set up the HDWallet provider to connect to Ropsten

Live networks require you to sign transactions yourself; Truffle does this with a wallet provider. Install it:

```
npm install truffle-hdwallet-provider
```

Then configure the **ropsten** network in **truffle-config.js**. Load the mnemonic from a file instead of pasting it into code, so it doesn't get committed to GitHub:

```
var HDWalletProvider = require("truffle-hdwallet-provider");
var mnemonic = require("fs").readFileSync(".secret").toString().trim();

networks: {
  ropsten: {
    provider: function() {
      return new HDWalletProvider(mnemonic, "https://ropsten.infura.io/v3/YOUR-PROJECT-ID");
    },
    network_id: 3,
    gas: 4600000
  }
}
```

Add a **.secret** file containing your mnemonic, and make sure it's listed in **.gitignore** so it never gets pushed:

```
echo "your twelve word mnemonic here" > .secret
```

> **Security note:** Never commit a mnemonic or API key. Earlier versions of this repo committed one in `truffle.js`; always load these from a gitignored file.

### 3. Deploy

With some test ETH in your account, run the migration against the Ropsten network:

```
truffle migrate --network ropsten
```

This compiles your contracts and sends the deployment transactions to Ropsten, paying gas with the test ETH you funded earlier. Wait for the confirmations, and you'll see the deployed contract address printed in the output.

### 4. Point the app at Ropsten

In Metamask, switch networks (dropdown, upper left) to **Ropsten Test Network**. Now reload the web app: it reads your wallet's ETH and, once deployed, the SIM balance from the live testnet instead of your local chain.

You've now deployed an ERC20 token to a blockchain and made it rain SIM from the cloud. ☔

## Further Reading

* [The Cryptogame "Hello World": Make It Rain ERC20 Tokens](https://medium.com/cryptogamegroup/the-cryptogame-hello-world-make-it-rain-erc20-tokens-74454993ed49)
* [Truffle documentation](https://trufflesuite.com/docs/truffle/)
* [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/)
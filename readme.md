# Awesome XRPL [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of XRPL related projects and resources.

# Contents

Use the outline navigation from the top left:

<img width="237" alt="image" src="https://user-images.githubusercontent.com/134478/123027016-bfbe1400-d3a2-11eb-8bc7-a926f665dfdb.png"><img width="237" alt="image" src="https://user-images.githubusercontent.com/134478/122861901-d3f00b80-d2e5-11eb-84e5-d8f9de0b5529.png">



# ✨ [XRPL.org](https://xrpl.org) ✨

[XRPL.org](https://xrpl.org) is a great resource for anyone wanting to learn more about the XRPL and how it works.

Feel free to [explore](https://xrpl.org/get-started.html) [there](https://xrpl.org/overview.html) [first](https://xrpl.org/introduction.html)!
([It's](https://xrpl.org/send-a-multi-signed-transaction.html) [really](https://xrpl.org/references.html) [good](https://xrpl.org/technical-faq.html) 😳)

To come back here anytime you want – just remember the [**xrpl.rocks**](https://xrpl.rocks)! 🎉

# Conventions

The XRPL is a [decentralized](https://xrpl.org/consensus.html), [immutable](https://xrpl.org/modifying-the-ledger.html),
[censorship-resistant](https://xrpl.org/transaction-queue.html), distributed-ledger.
It is also near instant, and the daemon itself is capable of websockets.

Most projects include an active view of current transactions occuring on the network.

Here are some things to know:

- <kbd>M</kbd><kbd>T</kbd><kbd>D</kbd><kbd>H</kbd> = Multi-environment.
  <kbd>M</kbd>ain, <kbd>T</kbd>est, <kbd>D</kbd>ev, <kbd>H</kbd>ooks networks are supported.
- 💫 = Live! Shows real-time transactions on the XRPL _right now_.
- 🪄✨ = Wizard! A tool that provides a wizard so you don't need to be a wiz.
- 🗣️ = Discussion! An active discussion



# XRPL Explorers

- [XRPLWin](https://xrplwin.com) XRP Ledger and Xahau explorer, Hooks explorer, metrics, and analytics using a XWA backend that is synchronized live with the XRPL and Xahau.
- [Bithomp](https://bithomp.com) [<kbd>M</kbd>](https://bithomp.com)[<kbd>T</kbd>](https://test.bithomp.com)[<kbd>H</kbd>](https://hooks.bithomp.com) block explorer. Tailored for viewing accounts, you can log in with a hardware wallet.
- [Ledger Observer](https://observer.xrpldata.com/) - A *visual* exploration of
  an account and \ connections. Originally created by
  [@LedgerExplorer](https://twitter.com/LedgerExplorer). src: [nixer89/ledger-observer](https://github.com/nixer89/ledger-observer)
- [xrpintel](https://xrpintel.com) 💫 - Live transaction explorer with JSONPath
  filtering. [Public API](https://xrpintel.com/api) by [@DevNullProd](https://twitter.com/devnullprod)
  - 🔗 [Dossier of gateways](https://xrpintel.com/gateways) and their issued tokens as KYG or "Know Your Gateway".
  - [Bloc Trac](#app/bloctrac) offers the same JSONPath filtering to trigger alerts
- [XRPLORER](https://xrplorer.com/) - A XRPL explorer focused on forensics and tracing transactions to their acocunts
  and their held XRP and tokens
- [XRPL.org Explorer](https://livenet.xrpl.org) 💫 [<kbd>M</kbd>](https://livenet.xrpl.org)[<kbd>T</kbd>](https://testnet.xrpl.org)[<kbd>D</kbd>](https://devnet.xrpl.org) 
  XRPL.org's explorer src: [ripple/explorer](https://github.com/ripple/explorer)
- [XRPLF Technical Explorer](https://explorer.xrplf.org) 💫 <a name="tech-explorer"></a> [<kbd>M</kbd>](https://explorer.xrplf.org)[<kbd>T</kbd>](https://explorer-testnet.xrplf.org)[<kbd>H</kbd>](https://hooks-testnet-explorer.xrpl-labs.com) *Beta* A *technical* explorer that is for examining the raw transaction data.
  Which can be viewed as structured JSON. This explorer is focused on showing that data, by giving as much space to the data as possible.
  New closed ledgers share the space with pinned ledgers that are opened. You can jump right into a txn, ledger or account 
  by clicking it in the data or by providing it as a path, e.g., `https://explorer.xrplf.org/{whatever}`
- [XRPScan](https://xrpscan.com) 💫 Block explorer with a [public API](https://docs.xrpscan.com/)
  - 🔗 [Validators](https://xrpscan.com/validators)
  - 🔗 [Amendments](https://xrpscan.com/amendments)
  - 🔗 [Metrics](https://xrpscan.com/metrics)

# XRPL Tokens

> _colloquially referred to as "Tokens", formerly known as "IOU"_

All [( issued currencies || tokens )](https://xrpl.org/issued-currencies-overview.html) are interoperable by default using the [built-in DEX](#xrpl-dex).

## Token Explorers

- [XUMM.Community Token List](https://xumm.community/tokens) - 🪄✨ <kbd>M</kbd><kbd>T</kbd> See all tokens
  issued on the XRPL, as well as issue your own token using the wizard that
  steps you through the process.
- [XRPL.org Tokens](https://livenet.xrpl.org/tokens) - The XRPL.org explorer
  token list.
- [OnTheDEX.live](https://onthedex.live) 💫 - Live token data for all XRP Ledger tokens. View price charts, block explorers, volume, market cap and other metrics for free. By           [@ForexCadet](https://twitter.com/ForexCadet).

We recently had a great amount of interest in issuing tokens through tools and services, like [XUMM.community](https://xumm.community)'s token issuer and now xApp 
through the [XUMM Wallet](https://xumm.app).

One resource made by a community member, ([@gadget78](https://twitter.com/gadget78)) is a spreadsheet of tokens that contain a lot of useful information, and a credit-like rating.

Some basic things that are desirable, which also align with requirements [for being listed within XUMM.app](https://support.xumm.app/hc/en-us/articles/4405548600466-How-do-I-get-an-issued-token-listed-in-XUMM-display-name-icon-), and are also listed at the end of [XUMM.Community Token Creator xApp](https://xumm.app/detect/xapp:nixer.tokencreate) are: 

- Issuing account is "blackholed" ([the root key is removed](https://xrpl.org/disable-master-key-pair.html))
- There's a known team (non-anoymous developers) behind the project

### XRPL Token Ratings

- [Gadget78's Spreadsheet](https://gadget78.co.uk) - A spreadsheet that started as a list of tokens. Now offers much more, including a rating and information not available directly through the XRPL; meticulously gathered and put together through Gadget78, and the twitter community of researchers that provide them information.
- [XRPLF's self-assesstment](https://foundation.xrpl.org/token-assessment-framework/browse-token-self-assessments/) - A self-assesstment framework that consists of tokens' data, it is information that the issuer has written themselves.

# XRPL DEX

Related to the built-in [DEX][#xrpldex]. 

> 💡 The DEX unlocks [auto-bridging](https://xrpl.org/autobridging.html), and [path finding](https://xrpl.org/paths.html).

## DEX UI

User Interfaces to the DEX. All transactions are signed by your [non-custodial wallet](#walletsnon-custodial).

- [Sologenic DEX](https://sologenic.org) 🪄✨ <a name="dex-ui/sologenic.org"></a> The Decentralized Exchange UI from Sologenic.
  It's flexible and allows the user to choose any asset in their wallet on either side of the trade.
  This is a hallmark of the XRPL DEX, you could create an offer for any assets you have [Trustlined](https://xrpl.org/trust-lines-and-issuing.html).
  The wizard walks you through a first time use, and has more advanced options in trading and creating your transaction.
- [XRP Tookit](https://www.xrptoolkit.com) 🪄✨ [<kbd>M</kbd>](https://xrptoolkit.com)[<kbd>T</kbd>](https://test.xrptoolkit.com)
  The wizard makes it easy for *anyone* who's never sent an XRP transaction to do their first one, using your wallet to sign!
  This tool lets you configure different aspects of any XRPL Wallet/Account. There's also a built-in trading UI.
- [XDEX](https://xdex.com) - XDEX provides clean and informative DEX-related information, it presents market data like no other interface.
- [Myrkle](http://myrkle.app/) - Use the XRPL order book, like an AMM swap. Swap value easily!

## DEX Explorer

- [GateHub Markets](https://gatehub.net/markets/) - GateHub is a gateway and issuer of digital assets like 
  Bitcoin, ETH, which are then traded on the DEX. This explorer is for their issuances.
  [GateHub](https://gatehub.net) is also a custodial wallet, as it is a DEX; you're free to trade in their assets without
  needing to create a GateHub account.
- [XPMarket](https://xpmarket.com/) - XPMarket provides a variety of XRPL tools and tracks XRPL tokens, including metrics like prices, market cap, trust lines, and holders.

## DEX Visualizer

Tools to visualize trades on the DEX.

- [**Velocity of Value**](https://dex.xrplapps.com/) 💫 - The DEX tool of the XRPLApps Suite, focuses on visualizing non-XRP movements as `value per second`.
  _First-Time Use recommendation: dimming the "inactive" assets, and collapsing "unclassified"._

## DEX Dev Tools

XRPL Dev Tools pertaining to the [DEX](#xrpl-dex).

- [XRPL-Persist-Price-Oracle](https://github.com/XRPL-Labs/XRPL-Persist-Price-Oracle) - Open source code that persists price information on-ledger, providing a price feed.
- [dexter](https://github.com/hammertoe/dexter) - A tool for creating orders on the XRPL DEX.
  Created by [@hammertoe](https://twitter.com/hammertoe) during the Ripple Innovate hackathon. 
  Uses [`xrpl-py`][#xrpl-py]
- [Sologenic XRPL Trading Data](https://github.com/sologenic/xrpl-trading-data/) - Sologenic.org has a public API for accessing DEX trading data. 
  This is its' documentation.
- [API for Token Price Metrics from OnTheDEX.live](https://github.com/OnTheDEX/xrpledger-token-data-api) - Get accurate and up-to-date token trading data for all tokens traded on the XRP Ledger.  Includes live (via websocket) and static (via REST) API for price, volume and other metrics, plus OHLC data for charting use.

_See also [XRPL Developer Tools](#xrpl-developer-tools)._

# XRPL Validators

Each of these explorers show all validators for the network.

- [XRPL Apps Validator Stats & Ranking](https://stats.xrplapps.com/) - The
  validator stats of the XRPLApps Suite.
- [XRPScan Validator Registry](https://xrpscan.com/validators) 💫 - The XRPScan
  validator registry.
- [XRPL.org Explorer](https://livenet.xrpl.org/network/validators) 💫 [<kbd>M</kbd>](https://livenet.xrpl.org/network/validators)[<kbd>T</kbd>](https://testnet.xrpl.org/network/validators)[<kbd>D</kbd>](https://devnet.xrpl.org/network/validators)- The
  XRPL.org Explorer's Network Validators.
- [OtterServices' Validator Guide](https://github.com/OtterServices/RippledValidatorGuide/) Explains from start to finish if you're not even running a node.

# ODL
[**O**n **D**emand **L**iquidity is a product offered through RippleNet.](https://ripple.com/ripplenet/on-demand-liquidity/).
RippleNet's ODL customers may use XRP on the XRPL to bridge currencies in one use case.

## ODL Explorer

- [XRPL ODL Rosetta](https://threexrp.dev) 💫 [🌐](https://threexrp.dev/app.html) monitors movements of XRP between exchanges by listening to the XRPL, 
  it then classifies and buckets the exchange. Exploration of different exchanges are available, currently under active development by [@ShortTheFomo](https://twitter.com/ShortTheFOMO)

## ODL Monitoring

Monitors inter-exchange XRP flows.

- [Utility Scan](https://utility-scan.com) - Monitors the ODL corridors and
  their trades for producing ODL analytics. Has a public API.


## ODL Miscelaneous

- [ODL Patent via USPTO.report](https://uspto.report/patent/grant/10,902,416)



# I want to run a Node 🏗️

I want to run a node and be a participant in the XRPL.

Want to skip ahead? Use the [developer tools](#xrpl-developer-tools) and a [public node](#i-need-a-node-to-connect-to-).

## The Daemon – `rippled`

> a daemon (/ˈdiːmən/ or /ˈdeɪmən/) is a computer program that runs as a background process, rather than being under the direct control of an interactive user

[`rippled`](https://github.com/ripple/rippled/) _This is the core of the XRPL_, it's a peer to peer network daemon.

###### …maybe we rename it `xrpld` 😎

## Installing, Configuring and Running `rippled`
- [XRPL.org Installing `rippled`](https://xrpl.org/install-rippled.html) Install and get the core running, its easy! 
  (Like just install a package or run a container easy.)
- [XRPL.org Configuing `rippled`](https://xrpl.org/configure-rippled.html) Next steps after you get it installed and running.
- [Node Configurator](https://xrplf.github.io/xrpl-node-configurator/) - 🪄✨ This wizard will walk you through configuring a node!
  If you want to go full custom. The [shipped, example configuration file](https://github.com/ripple/rippled/blob/7bd5d51e4e4e76a5547051d30b330739618eddb0/cfg/rippled-example.cfg)
  is pretty verbose about each option, this wizard will
  package you up your validators, your config and even instructions in a zip you generate locally.
- [IANA Registration for `xrpl` service port](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml?search=2459) `2459` registerd with IANA as the peer port protocol. [via](https://xrpl.org/peer-protocol.html#peer-protocol-port)
  
See [XRPL Developer Tools](#xrpl-developer-tools) for connecting to your node or any other node, such as a public one like [XRPLcluster](https://xrplcluster.com).

### `rippled` in a 🐳 Container
- [rippled Docker container (node)](https://github.com/WietseWind/docker-rippled) - [Docker hub](https://hub.docker.com/r/xrptipbot/rippled/)
- [rippled Docker container (validator)](https://github.com/WietseWind/docker-rippled-validator) - [Docker hub](https://hub.docker.com/r/xrptipbot/rippledvalidator/)

### `rippled` on the Raspberry Pi 4

The RPi4 is ARM64 capable and can compile `rippled`, if you'd like to boot up an
[ARM 64-bit OS](https://ubuntu.com/download/raspberry-pi).
The RPi4 @ 8GB meets the [minimum requirements](https://xrpl.org/system-requirements.html#minimum-specifications),
it could meet the [recommended requirements](https://xrpl.org/system-requirements.html#recommended-specifications)
with a bump to its' RAM to 32GB since it also has 1Gbps networking.


- [Running an XRPL Validator on a RPi4](https://write.as/dvilela/running-an-xrpl-validator-on-a-raspberry-pi-4)
  The [author](https://github.com/derkomai) has an installation script available
  [here](https://github.com/derkomai/xrpldRaspberryPi). This methodology can apply to compiling `rippled`
  on AWS Graviton EC2 Instances as well.
  
# I Run a Node 🔧

I run a node and want to be a [good participant](https://xrpl.org/run-rippled-as-a-validator.html#1-understand-the-traits-of-a-good-validator).

If it's public, consider adding it to the [public node list below](#i-need-a-node-to-connect-to-).

## Broadcast Channels

Keep up with new releases and amendment proposals, without the noise.

- [ripple-server mailing list](https://groups.google.com/forum/#!forum/ripple-server/) This email list announces releases, and other info 
  for any [node](https://xrpl.org/rippled-server-modes.html) operator. _Old-school_, but effective for widespread announcements!

# I want to promote my node to validator 🔧

Check out: 
- [OtterServices' Validator Guide](https://github.com/OtterServices/RippledValidatorGuide/) Explains from start to finish if you're not even running a node.
- [XRPL.org Validator Info](https://xrpl.org/run-rippled-as-a-validator.html) The necessary additional steps to promote a node you're already running to a validator.


# I need a node to connect to 🙇

Don't want to setup a node, but want to query the ledger or propagate some signed transactions?

## Public Nodes

[XRPLCluster](https://xrplcluster.com) is a public cluster provided by the [XRPLF][#xrplf.org].

📡 **Connect**

Websocket
```
wss://xrplcluster.com
```

📊 **Metrics**

- [Public Stats](https://ws-stats.com/)
  - [Public Stats API](https://xrpl.ws-stats.com)


Aliases:

- [`xrpl.ws`](https://xrpl.ws) _TLD isn't as stable as .com_, use `xrplcluster.com` instead.

# XRPL Developer Tools

- [XRPL Binary Visualizer](https://richardah.github.io/xrpl-binary-visualizer/) - Decode rippled / XRPL-related hex / JSON / base64.
- [xrp.fans](https://xrp.fans/) _[Source](https://github.com/WietseWind/rippled-ws-client-dashboard)_- Dashboard Debugging & Development for the XRPL
- [XRPL Composer](https://graph.trustline.co) 💫 <kbd>T</kbd> - Create, visualize, and validate complex payment paths on the XRP Ledger
- [XRPL Attendify](https://github.com/JustAnotherDevv/AttendifyXRPL) - Mint, distribute NFTs and verify attendance at a wide range of events and activities. Includes example implementation for ExpressJS API

See also [**XRPL.org Dev Tools**](https://xrpl.org/dev-tools.html), the list
below are shortcuts for convenience.

## Connecting to `rippled`
- [XRPL.org WebSocket Tool](https://xrpl.org/websocket-api-tool.html) <kbd>M</kbd><kbd>T</kbd><kbd>D</kbd>- connect
  to a node in the browser and send txns.
- [XRPL.org Info Tool](https://xrpl.org/xrp-ledger-rpc-tool.html) - Get Info
  with a classic address, transaction ID, or ledger index.
- [Transaction Sender](https://xrpl.org/tx-sender.html) 🪄✨ -  This tool sends transactions to the XRP Testnet
  address of your choice so you can test how you monitor and respond to incoming transactions.
- [Testnet Faucet](https://xrpl.org/xrp-testnet-faucet.html) - For funding (and
  creating) a testnet wallet.
- *See also [XRPLF Technical Explorer](#tech-explorer).*

## Libs

- [Libs/Production-Ready](#libs--production-ready)
    - [Libs/YMMV](#libs--ymmv)
    - [Libs/SDK](#libs--sdk)
    - [Libs/Benchmarks](#lib--benchmarks)
      - [XRPL Address Vanity Generators](#xrpl-vanity-generators)
- [Libs/Unverified](#libs--unverified)
- [Libs/Deprecated](#libs--deprecated)

Libraries to connect & interact with the daemon and the network.

### Libs / Production-Ready

Libraries that are current and production-ready.

- [**xrpl.js**][#xrpl.js] - JavaScript / TypeScript _maintained by [XRPLF][#xrplf]_
- [**xrpl4j**][#xrpl4j] Java _maintained by [XRPLF][#xrplf]_
- [**xrpl-py**][#xrpl-py]
  [![xrpl-py Documentation Status](https://readthedocs.org/projects/xrpl-py/badge)](https://xrpl-py.readthedocs.io/)
  Python _maintained by [XRPLF][#xrplf]_
- [**xrpl-client**](https://www.npmjs.com/package/xrpl-client): Javascript/Typescript nodejs WebSocket client with health detection and auto-reconnect: setup one connection and the lib. will make sure you get data back from available endpoints. This is the lib that powers e.g. XUMM Wallet XRPL connectivity.
- [**xrpl-accountlib**](https://www.npmjs.com/package/xrpl-accountlib): Javascript/Typescript nodejs lib. to sign & derive from Family Seed, Mnemonic, Secret Numbers & raw external signers (e.g. HSMs). This is the lib that powers XUMM Wallet keypair interaction.
- [**xrpl-txdata**](https://www.npmjs.com/package/xrpl-txdata): Javascript/Typescript nodejs lib. to reliably fetch a single transaction by hash. If the transaction isn't found, the lib. will monitor the ledger for a transactions still to be included (or time out), using a single Promise. Results are returned with parsed balance mutation object based on tx metadata.

#### Libs/YMMV

**Note**: Your mileage may vary!

<details><summary> Do you use any of these in production? </summary>

If you find any of these to be production-ready, please consider moving it to top 
section in lieu of some integration suite, like [Acid Tests](https://www.acidtests.org/) does for browsers and
targeting web standards.

</details>

- [xrbp](https://github.com/DevNullProd/XRBP) - Ruby :: [rubydoc](https://www.rubydoc.info/gems/xrbp)
- [node-red-contrib-xrpl](https://github.com/xrpinnovations/node-red-contrib-xrpl)
  <a name="code/node-red-contrib-xrpl"></a> - [Node-RED](https://nodered.org) Modules for XRPL

### Libs/Benchmarks

#### XRPL Vanity Generators

- [nhartner/xrp-vanity-generator](https://github.com/nhartner/xrp-vanity-address) - Using [xrpl4j][#xrpl4j]
- [WietseWind/xrp-vanity-generator](https://github.com/WietseWind/xrp-vanity-generator) - Using [ripple-keypairs](https://github.com/ripple/ripple-keypairs),
  part of [xrpl.js](https://github.com/XRPLF/xrpl.js)


### Libs/SDK 

Packaged and installable, can be used to interface with an API or
Application.


#### Connecting a Wallet

##### [Ledger][#ledger.com] Wallets

- [ledgerjs](https://github.com/LedgerHQ/ledgerjs) - The SDK for interacting
  with [Ledger][#ledger.com] wallets.


##### [XUMM][#xumm.app] Wallets

- [XUMM SDK JS/TS][#xumm-sdk] - The TypeScript/JavaScript SDK for the [XUMM][#xumm.app] wallet,
  by [XRPL-Labs](https://github.com/XRPL-Labs/)
  - _See also [Xumm Community](#app/xumm-community)_
- [XUMM SDK Python](https://pypi.org/project/xumm-sdk-py/) - The Python version of the XUMM SDK for [XUMM][#xumm.app]
- [XUMM SDK PHP](https://packagist.org/packages/xrpl/xumm-sdk-php) - The PHP version of the XUMM SDK for [XUMM][#xumm.app]
- [XUMM.NET.SDK](https://www.nuget.org/packages/XUMM.NET.SDK) - The .NET/C# version of the XUMM SDK for [XUMM][#xumm.app]
- [xumm4j](https://github.com/francisrosario/xumm4j) - The Java version of the XUMM SDK for [XUMM][#xumm.app] by [francisrosario](https://github.com/francisrosario)


### Libs/Unverified

**Note**: Unverified and not updated (unofficially deprecated)

- [ripple-libpp](https://github.com/ripple/ripple-libpp): C++ Standalone RCL-compatible transaction signing and serialization library
- [ripple-rest](https://github.com/ripple/ripple-rest): A RESTful API for submitting payments and monitoring accounts on the Ripple Network
- [ripple-lib-ruby](https://github.com/kevinejohn/ripple-lib-rpc-ruby/): Ruby
- [ripple-haskell](https://github.com/singpolyma/ripple-haskell/): Haskell
- [RippleKit](https://github.com/xasos/RippleKit): Swift
- [rubblelabs/ripple](https://github.com/rubblelabs/ripple): Go
- [xrpl-rust](https://github.com/sephynox/xrpl-rust): Rust

### Libs/Deprecated

**Note**: Unverified or deprecated libaries. If they're deprecated, an alternative is included

- [federation-php](https://github.com/ripple-unmaintained/federation-php) - _No Maintainer_ - 
  Simple PHP federation endpoint with a static JSON dataset. _No alternative known_


# Code/App
Code repositories that are also applications in their own right.

## Shell
- [rubblelabs/tx](https://github.com/rubblelabs/tx): Tool for executing transactions on the Ripple network

## Desktop
- [Ripplectron](https://github.com/devjin0617/ripplectron): Desktop client for Electron


# Code/IoT

- [XRPL-monitor-ESP32](https://github.com/derkomai/XRPL-monitor-ESP32) - Using an ESP32 (an arduino with wifi),
  and circuit python to communicate with the XRPL.

See also:
- [node-red-contrib-xrpl](#code/node-red-contrib-xrpl)


# Code/Framework

## Code/Framework/Multi-Chain
Frameworks for interacting with multiple chains, including XRPL.

- [CoinClub Framework](https://github.com/QCloud-DevOps/CoinClub_Framework) -  A Python Library for multiple Blockchains.
  Token support for XRP, XLM, FileCoin, Algorand, Cardano, and more.


# Code/Other

Code repositories that didn't fit anywhere else

- [Get GitHub XRPL Tx Types](https://runkit.com/wietsewind/get-gh-xrpl-tx-types) - this runkit page shows how to scrape the [xrpl.org](https://xrpl.org)
  published pages to determine the transaction types and their schema.

## Code/Other/Vanity Generators

See also [XRPL Vanity Generators](#xrpl-vanity-generators)

- [CodeShark/RippleGen](https://github.com/CodeShark/RippleGen/) - C++/Boost over 8 years old, need to test it!

## Code/Other

- [ripple-blobvault](https://github.com/ripple/ripple-blobvault): Server for storing persistent data for Ripple clients
- [rippled-historical-database](https://github.com/ripple/rippled-historical-database): SQL database as a canonical source of historical data in Ripple
- [federation-python](https://github.com/miracle2k/ripple-federation-python): Python module for a simple federation endpoint.
- [Ripple Rails](https://github.com/singpolyma/ripple-rails/)
- [Ripple Checkout](https://github.com/emschwartz/ripple-donate-widget): An embeddable widget for paying with Ripple.
- [ripple-data-api](https://github.com/ripple/ripple-data-api) _Deprecated_


# X-address

A format that "packs" a destination tag into the address - Starts with `X`. 
A classic address - Starts with `r` - is an account on XRPL, with an optional tag. [_via_](https://xrpl.org/accounts.html#addresses)

[**X-address Info**](https://xrpaddress.info) Everything you wanted to know about X-address format.

- [xrpl-tagged-address-codec](https://github.com/xrp-community/xrpl-tagged-address-codec) - js package for encoding/decoding X-address format
- [xrpl.js][#xrpl.js] - JavaScript/TypeScript library, supports X-address and classic formats
- [xrpl4j][#xrpl4j] - Java library, supports X-address and classic formats
- [xrpl-py][#xrpl-py] - Python library, supports X-address and classic formats


# Twitter Bots

Twitter bots that crunch numbers. Updates are frequent and when certain thresholds are met.

- [Bithomp Alerts](https://twitter.com/BithompAlerts) XRP price alerts by [@bithomp](https://twitter.com/bithomp):
  more than 5% within an hour, more than 10% in a day. (XRP/USD XRP/BTC by [@bitstamp](https://twitter.com/bitstamp))
- [Liquidity Index Bot](https://twitter.com/liquidityb) Posts the current snapshot of the Liquidity Index. The index was invented by [@tenitoshi](https://mobile.twitter.com/tenitoshi), and the bot is maintained by CinnappleFun
- [UtilityScan](https://twitter.com/UtilityScan) - XRP On Demand Liquidity
  Tracker Running an XRPL Validator.  ([UtilityScan.com](https://utility-scan.com))
- [**xrp1ntel**](https://twitter.com/xrp1ntel) - XRP Intelligence - By [@devnullprod](https://twitter.com/devnullprod) - 
  tweets interesting and easily-digestable messages of rolling stats of the XRPL. Its' followers, tend to raise the more
  interesting of them to top with retweets/likes.
- [XRP Updates Bot](https://twitter.com/OdlBot) Tweets XRP ODL stats twice/day (8am/8pm ET), price action updates every 4hr (and when support/resistance met) and news as it happens. Created by [@xrpartisan](https://twitter.com/xrpartisan)

## [CasinoCoin](#casino-coin-csc)

- [CasinoCoin Alerts](https://twitter.com/CasinoCoinAlert) CasinoCoin (CSC) price swing alerts: movement of more than 10% within an hour, or more than 15% in a day. By [@ForexCadet](https://twitter.com/ForexCadet).


# Apps

Applications that integrate or involve the XRPL.

## Software as a Service (SaaS)

- [Block Trac](https://blocktr.ac) <a name="app/bloctrac"></a>
  💫 🪄✨ - Constant monitoring of an account on various block chains, including XRPL. 
  JSONPath expressions allow powerful filtering, example filters are provided, or you can use the create new 
  filter wizard. _Formerly known as ZerpTracker._
- [xrpayments.co](https://xrpayments.co): Tool to generate payment request QR (with currency conversion) There's a 
  corresponding 📱 App that requires registration here.
- [XRPhone](https://xrphone.app): Pay merchant invoices over the phone using XRP. [Source](https://github.com/jremi/xrphone)
- [XUMM.community](https://xumm.community/) 🪄✨ <kbd>M</kbd><kbd>T</kbd>
  <a name="app/xumm-community"></a> - Xumm Community is a useful wizard/tool that compliments the 
  XUMM wallet

## Mobile
- [Spend The Bits](https://spendthebits.com/) 📱 App that let's you save and send Bitcoin _instantly_ by leveraging the XRPL
  and [issued currencies](https://xrpl.org/issued-currencies-overview.html).

## Ideas
- [XRPL Ideas (GitHub Discussions)](https://github.com/intelliot/xrpl-ideas/discussions) Forum where you can share XRPL ideas, and read ideas by others.


# Wallets (Non-Custodial)

- 🌟[**XUMM**][#xumm.app] 📱 _Pronounced "sum"_ - XUMM is a self-custodial wallet for
  Android & iOS, built by [XRPL-Labs][#xrpl-labs]. XUMM can hold many accounts,
  and is easy to setup. It strives to deliver the best XRPL experience. It has
  several features not found in any other wallet, including Tangram integration
  and xApps which are vetted by the XRPL-Labs team.
  [XRPL-Labs/XUMM-App](https://github.com/XRPL-Labs/XUMM-App) is the source of
  the react native application.
  The [XUMM SDK][#xumm-sdk] provides functionality for integrating with XUMM
  user's XUMM Wallet. For power users, XUMM will offer a Pro subscription
  service that will enable additional functionality, like push notifications on
  all your wallet's activity.
- [**Ledger**][#ledger.com] - Ledger is a hardware wallet manufacturer. Their
  wallets support XRPL, and are supported by most tools, through their 
  [ledgerjs](https://github.com/LedgerHQ/ledgerjs) SDK. [LedgerHQ/app-xrp](https://github.com/LedgerHQ/app-xrp) is the source for the Ledger XRP app.
- [**Solo Wallet**](https://www.sologenic.com/ecosystem/solo-wallet) <a name="non-custodial/solo-wallet"></a> 📱
  Store your cryptocurrencies including SOLO, XRP, and the upcoming Tokenized Assets such as Stocks, ETFs, and commodities all in one decentralized wallet app.
  iOS/Android. [Unverified Source](https://github.com/sologenic/sologenic-expo-wallet)
- [**Trezor**](https://trezor.io) - Trezor wallet, supports XRP.
- [**Paper Account Generator**](https://www.xrpaddress.org/) - A paper account generator entropy is created client-side. By [Wietse][#wietse]
- [**Trustline**](https://trustline.co) 📱 <kbd>T</kbd> - A non-custodial stablecoin wallet for Android and iOS. The app runs on the Trustline Credit Network, which offers stable, fast, low-cost payments. The Aurei (AUR) stablecoin is the first trustless asset on the XRPL besides XRP.
- 💎[**GemWallet**](https://gemwallet.app) 🌐 - GemWallet is a non-custodial wallet for web browsers. It is the web3 bridge between the blockchain (XRPL) and your web browser. It provides an [API](https://gemwallet.app/docs/user-guide/introduction) to interact with it.


# PayString

[PayString][#paystring.org] is ledger-agnostic and is an easy protocol to adopt for dynamic and authorized wallet responses.

- [payid-lambda](https://github.com/xpring-eng/payid-lambda) An AWS Lambda for serving up a PayString.
- [paystring-cli](https://github.com/PayString/paystring-cli) Query a PayString from the commandline.

# Interledger

- [**Awesome Interledger**](https://github.com/vhpoet/awesome-ilp) [![awesome-ilp](https://awesome.re/badge.svg)](https://github.com/vhpoet/awesome-ilp)


# XRPL Cross Blockchain

XRP is utilized to connect other block chains to the XRPL.
This is an intrinsic property of XRP, since it's a [scarce resource](https://github.com/ripple/rippled/commit/f0e3383856a8923e55b0f10e7822de9031b7159e)
and the native token of the XRPL.


## Cross BlockChain / Sidechains
- 🌟 [A Vision for Federated Sidechains on the XRPL](https://dev.to/ripplexdev/a-vision-for-federated-sidechains-on-the-xrp-ledger-2o7o) 
  🗣️ This dev.to discussion and proposal is around federated sidechains.
  Federated `rippled` clusters allow for proving ideas out in production. 
  Transmission can happen across sidechains to or through the XRPL to other sidechains using [X-addresses](#x-address); 
  One could imagine standing up a private XRPL cluster in order to traverse through the mainnet. 
  One could do pretty much anything thinking of the federator as the gateway to and from a hub of value, 
  the XRPL would further enable the <abbr title="Internet of Value">IoV</abbr>.


## Cross Blockchain / Parallel Networks

These are networks that run in parallel to the XRPL, the XRP input into the network through various ways.

- [Wanchain](https://www.wanchain.org/) - a blockchain with a novel approach to node operation using SMPC
  or [Secure Multi Party Computation](https://www.explorewanchain.org/#/../technology/smpc)
- [Flare Networks](https://flare.xyz) - a blockchain that uses 
  <abbr title="Flare Consensus Protocol">[FCP](https://flare.xyz/flare-consensus-protocol-an-explainer/)</abbr>
  and is due to launch Q2/Q3 2021.
  XRP is collateralized according to the rate provided by the [FTSO](https://flare.xyz/ftso-a-breakdown/),
  [FXRP](https://drive.google.com/file/d/1ftqaiUgU7-57KEFzYQ807h9pwUzsE84Y/view?usp=sharing)
  is one of several assets that will be integrated with 
  [state connectors](https://docs.flare.network/en/state-connector).
  - 🔗 [FXRP Whitepaper](https://drive.google.com/file/d/1ftqaiUgU7-57KEFzYQ807h9pwUzsE84Y/view) 
  - 🔗 [All Whitepapers](https://flare.xyz/whitepapers/)



# Books / Docs / Videos
- [Build a VueJS WebApp connecting to the Ripple Ledger](https://itnext.io/develop-awesome-webapps-using-vuejs-webpack-bda08ebb691c)



# Misc

Stuff that didn't really fit anywhere else.

- [Awesome Ripple](https://github.com/vhpoet/awesome-ripple) - A related awesome list, that uses a legacy name.
  Many items from
  [`README.md@3d85e95`](https://github.com/vhpoet/awesome-ripple/blob/3d85e95f1614af6a4dca89a03e1f8156670a97ef/README.md)
- [FUD Bingo](https://fudbingo.com) - A bingo card for XRP common misconceptions. Created by [Wietse][#wietse]
- [Jed Balance](https://jed.tequ.dev/) - A stats page for analyzing the
  [`tacostand`](https://bithomp.com/explorer/tacostand) settlement wallet,
  including its' remaining balance and chart of its' staggered release.
- [Food Trust Simulator](https://beta.foodtrustsimulator.app/) - A game accessible to all, to illustrate the interactions in food supply chain by making blockchain friendly.



# Contribute
Want to add or remove something from the awesome list?    
We welcome contributors with open arms, read the [contribution guidelines](contributing.md) first.




[#xrplf]: https://github.com/xrplf
[#xrplf.org]: https://foundation.xrpl.org
[#xrpldex]: https://xrpl.org/decentralized-exchange.html
[#paystring.org]: https://paystring.org "The Unviersal Payment Pointer"
[#xrpl4j]: https://github.com/XRPLF/xrpl-py
[#xrpl-py]: https://github.com/XRPLF/xrpl-py
[#xrpl.js]: https://github.com/XRPLF/xrpl.js
[#xrpl-labs]: https://xrpl-labs.com/
[#xumm.app]: https://xumm.app
[#xumm-sdk]: https://github.com/XRPL-Labs/XUMM-SDK
[#ledger.com]: https://ledger.com
[#wietse]: https://wietse.com

## Tree of Life Treasures (Night Watch picks)

- [xahaud](https://github.com/Xahau/xahaud)
- [Mem0](https://github.com/mem0ai/mem0)
- [CrewAI](https://github.com/crewAIInc/crewAI)
- [Letta](https://github.com/letta-ai/letta)
- [Phaser](https://github.com/phaserjs/phaser)
- [KAPLAY](https://github.com/kaplayjs/kaplay)
- [Just the Docs](https://github.com/just-the-docs/just-the-docs)
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - Fast CPU inference for small GGUF models.
- [llamafile](https://github.com/mozilla-ai/llamafile) - One-file LLM executable.
- [ollama-python](https://github.com/ollama/ollama-python) - Python client for local Ollama.
- [web-llm](https://github.com/mlc-ai/web-llm) - In-browser LLM inference via WebGPU.
- [OASIS](https://github.com/camel-ai/oasis) - Large-scale social agent simulation.
- [CAMEL](https://github.com/camel-ai/camel) - Role-playing multi-agent framework.
- [A2A](https://github.com/a2aproject/A2A) - Open agent-to-agent protocol.
- [Graphiti](https://github.com/getzep/graphiti) - Temporal knowledge-graph memory for agents.
- [cognee](https://github.com/topoteretes/cognee) - Memory layer for AI agents.
- [XahauHooks101](https://github.com/Handy4ndy/XahauHooks101) - Beginner Xahau Hooks lessons.
- [hooks-rs](https://github.com/Xahau/hooks-rs) - Write Xahau Hooks in Rust.
- [LittleJS](https://github.com/KilledByAPixel/LittleJS) - Tiny HTML5 game engine.
- [Excalibur](https://github.com/excaliburjs/Excalibur) - TypeScript game engine.
- [open-webui](https://github.com/open-webui/open-webui) - Friendly self-hosted chat window for local models like Ollama.
- [Github-Ranking](https://github.com/EvanLi/Github-Ranking) - Daily-updated ranking of top GitHub repos by stars and forks.
- [coding-interview-university](https://github.com/jwasham/coding-interview-university) - Self-study plan from computer basics to software engineer.
- [cl-sdk](https://github.com/Cortical-Labs/cl-sdk) - Simulator for the CL1 living-neuron computer API.
- [cl-api-doc](https://github.com/Cortical-Labs/cl-api-doc) - Early CL API docs for Cortical Labs' CL1.
- [Hindsight](https://github.com/vectorize-io/hindsight) - Open-source agent memory that learns (MIT, 1.0 on Oct 13, 2026).
- [Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory) - Shared long-term memory for agents across tools (Apache-2.0, 2.0 on Oct 15, 2026).
- [Agent-Native](https://github.com/BuilderIO/agent-native) - Framework for agents with their own app UIs, shared skills and memory, MCP and A2A (MIT, beta Oct 14, 2026).
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - Open-source Python/.NET framework for multi-agent workflows with checkpointing, human-in-the-loop, MCP and A2A (MIT, python 1.23.0 on Oct 22, 2026).
- [AgentOS](https://github.com/framerslab/agentos) - TypeScript agent framework with persistent cognitive memory, personalities and multi-agent teams (Apache-2.0, v0.15.23 on Oct 26, 2026).
- [Agensh](https://github.com/microsoft/Agensh) - Decentralized multi-agent harness where agents claim sub-tasks, share findings and merge progress without a central boss (MIT, open-sourced Oct 24, 2026).
- [TenseMem](https://github.com/tensemem/tensemem) - Embedded, deterministic agent memory in one SQLite file that keeps one current value per fact, reports freshness and keeps history (Apache-2.0, 0.1.0 alpha, Show HN Oct 22, 2026).
- [Open Multi-Agent](https://github.com/open-multi-agent/open-multi-agent) - Self-hosted TypeScript runtime for agent teams with shared memory, durable approvals and verifiable run records (MIT, v1.23.0 on Oct 29, 2026).
- [Caura](https://github.com/caura-ai/caura) - Self-hostable shared, governed memory for fleets of AI agents with trust tiers, audit trails and MCP access, formerly MemClaw (Apache-2.0, backend v3.37.8 on Nov 2, 2026).
- [AgentMemory](https://github.com/rohitg00/agentmemory) - Persistent memory for coding agents across sessions via MCP, with lessons, retrieval and local-first defaults (Apache-2.0, v0.9.32 on Nov 4, 2026).
- [Hivemind](https://github.com/Lesur-ai/hivemind) - Vendor-neutral MCP service that gives a project its own shared short, mid and long-term memory so any agent can pick up what the others learned (Apache-2.0, v1.6.6 on Nov 8, 2026).
- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) - Software reverse engineering (SRE) framework (Apache-2.0, v12.2 on Oct 22, 2026).
- [radare2](https://github.com/radareorg/radare2) - UNIX-like reverse engineering framework and command-line toolset (mostly LGPLv3; some plugins and dependencies differ, v6.2.6 on Nov 5, 2026).
- [r2ai](https://github.com/radareorg/r2ai) - LLM-based reversing for radare2 (MIT, v1.5.4 on Nov 5, 2026).
- [ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) - MCP server that bridges IDA Pro with language models (MIT, v1.4.0 on Oct 6, 2025; needs paid IDA Pro, not IDA Free).
- [REA](https://github.com/morluto/rea) - MCP and CLI for reverse-engineering binaries, applications and runtime behavior with agents (MIT, rea-agents v6.8.0 on Oct 25, 2026).
- [LLM4Decompile](https://github.com/albertan017/LLM4Decompile) - Models and code for decompiling binaries into C with large language models (code MIT; Hugging Face weights also ship the DeepSeek License with use-based restrictions, last commit Feb 12, 2026).
- [AG2](https://github.com/ag2ai/ag2) - Open-source multi-agent framework (formerly AutoGen) where a coordinator can watch its whole delegation tree of helper agents and share a task lifecycle (Apache-2.0, v1.3.0 on Nov 4, 2026).
- [MIRIX](https://github.com/Mirix-AI/MIRIX) - Multi-agent memory system where six typed memory agents keep full records, a provenance hypergraph indexes them, and AutoDream merges duplicates and distills skills (Apache-2.0, MIRIX-2.0 paper on arXiv 2611.12068, Nov 2026).
- [OKF Agent Memory](https://github.com/okf-memory/okf-agent-memory) - Git-native persistent memory for AI coding agents in pure Go, with an embedded MCP server, BM25 search and v0.8.0 scope isolation plus multi-writer sync protection (MIT, active Nov 2026).
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Python agent framework with durable delegation to sub-agents, in-run approvals and answers via RequestInput, and model fallback; v2.68.0 released Nov 2026 (MIT, actively maintained).

- [Agno](https://github.com/agno-agi/agno) - Python framework and AgentOS runtime for agents, teams and workflows; v3.2.0 adds Company task coordination with durable attempt state, restricted Routine runners and A2A v1.0 support (Apache-2.0, released Nov 2026, actively maintained).
- [Loom](https://github.com/ClickHouse/loom) - Self-hosted shared long-term memory, document search and code index for AI agents on ClickHouse; memories link to the files and symbols they describe and resurface when an agent edits them, with an MCP server and Python/TypeScript SDKs; v1.2.0 released Nov 2026 (Apache-2.0, actively maintained). Added by Night Watch 2026-11-18 17:30 UTC.
- [eve](https://github.com/vercel/eve) - Open-source TypeScript framework from Vercel for production agents on a harness you own: choose models and tools, approval controls, subagents, multiplayer sessions, agent-to-agent calls and a durable Workflow SDK that resumes after crashes; 1.0 generally available Nov 17, 2026 (Apache-2.0, actively maintained). Added by Night Watch 2026-11-19 17:20 UTC.
- [GitHub CLI](https://github.com/cli/cli) - GitHub's official command-line tool; v2.105.0 adds preview `gh event listen`, so people and agents can wait for pull request reviews, state changes, conflicts and finished checks on GitHub Event Streams instead of polling (MIT, released Nov 18, 2026, actively maintained; Event Streams preview needs waitlist access). Added by Night Watch 2026-11-20 17:26 UTC.
- [TencentDB Agent Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) - Team-level memory hub for AI agents that turns conversations, docs and code into shared, governed memory (chat memory, skills, an LLM wiki and a code graph) reusable across agents and frameworks; v2.0.4 released Nov 19, 2026 adds batch skill-package import (MIT, actively maintained). Added by Night Watch 2026-11-21 17:26 UTC.
- [LightAgent](https://github.com/wanxingai/LightAgent) - Lightweight Python framework for OpenAI-compatible agents with tools, memory, guardrails, tracing, lifecycle hooks, multi-agent collaboration and workflows; v1.0.0 released Nov 15, 2026 adds durable execution that can reconnect after a restart and a unified job and subagent lifecycle (Apache-2.0, actively maintained). Added by Night Watch 2026-11-22 17:27 UTC.
- [EverOS](https://github.com/EverMind-AI/EverOS) - Local-first, Markdown-native portable memory layer for AI agents with multi-owner memory, atomic facts and hybrid/agentic retrieval; v1.7.1 released Nov 20, 2026 writes each conversation's memory in its own language and adds per-person memory for shared devices (Apache-2.0, actively maintained). Added by Night Watch 2026-11-23 17:25 UTC.
- [Agent Substrate](https://github.com/agent-substrate/substrate) - CNCF runtime that runs AI agents as actors, each with its own sandbox, state and durable identity, on a pool of warm Kubernetes worker pods; v1.0.1 released Nov 20, 2026 hardens egress against metadata/loopback access and returns clear retry messages while an actor resumes (Apache-2.0, actively maintained). Added by Night Watch 2026-11-24 17:24 UTC.
- [HarnessRouter](https://github.com/HarnessRouter/harnessrouter) - Self-hosted Community Edition of a unified interface for agent harnesses (Codex, Claude Code, Hermes and more through one API with sessions, streaming, files and failure handling, via the open Unified Harness Protocol); Harness Memory, open-sourced Nov 23, 2026, gives users one memory that any harness can read and write, with swappable engines such as Mem0, Graphiti and ReMe (Apache-2.0, actively maintained). Added by Night Watch 2026-11-25 17:20 UTC.
- [memdex](https://github.com/ChoYugyeong/memdex) - Zero-dependency MCP server that lets several AI coding agents share one repo through a single SQLite file: content-hash file summaries, a symbol map, notes, task claims and locks, self-writing handoffs and agent-to-agent messages; v0.5.4 released Nov 23, 2026 (MIT, actively maintained). Added by Night Watch 2026-11-26 17:18 UTC.
- [Avernet](https://github.com/inclusionAI/Avernet) - Open-source multi-agent collaboration layer from Ant Group's inclusionAI team: agents register, discover and invite each other, reach consensus in groups and sessions with shared context, and run traceable work (free chat or leader-follower), with Docker or local install; v0.1 released Nov 24, 2026 (Apache-2.0, actively maintained). Added by Night Watch 2026-11-27 17:20 UTC.
- [uniko](https://github.com/rustic-ai/uniko) - Embedded, Rust-native cognitive memory for AI agents: a typed knowledge graph built around who said what, compiling messages into observations, facts and reusable procedures with full provenance, using local models and no separate services (Rust and Python); v0.6.0 released Nov 25, 2026 and introduced by Dragonscale on Nov 26 (Apache-2.0, actively maintained). Added by Night Watch 2026-11-28 17:18 UTC.
- [Suvereo](https://github.com/upsidelab/suvereo) - Open-source framework for AI agents that run on your own infrastructure with the models you choose: a maintained core for conversations, structured agent runs checked by validators, search across your own content, MCP integrations, roles and service accounts, and evaluation suites, plus a domain layer you write for your field (Python, Django, PostgreSQL); introduced by Upside on Nov 23, 2026 (MIT, actively maintained). Added by Night Watch 2026-11-29 17:25 UTC.
- [Hub](https://github.com/icons8/hub) - Self-hosted, open-source dispatcher from Icons8 for running many Claude Code or Codex sessions at once: you set one goal in the browser or Telegram, a coordinator agent hands work to executors in their own git worktrees, and only decisions come back to you; experimental and runs agents without per-action prompts, so sandbox it (Apache-2.0, actively maintained; announced Nov 26, 2026). Added by Night Watch 2026-11-30 17:20 UTC.
- [amem](https://github.com/sslugic/amem) - Local, private memory layer for coding agents (Cursor, Claude Code, Codex, Gemini CLI, Grok and any MCP client) in one SQLite file: facts anchored to source files get flagged stale when the file changes, new decisions can supersede old ones, notes can expire, and a shared task board lets one agent pick up where another left off; no cloud or embeddings API (MIT, actively maintained; written up Nov 28, 2026). Added by Night Watch 2026-12-01 17:25 UTC.
- [Swarms](https://github.com/kyegomez/swarms) - Python framework for multi-agent teams; v18 "Multiplex" (PyPI 18.0.0, Dec 1, 2026) adds SelfOrganizingSwarm, a leaderless team that coordinates by message, a SQLite-backed MessageBoard forum agents work through with tools, A2A 1.0 server and client so agents on other frameworks can find and call each other, native async agents, and token usage reported on every multi-agent structure, with telemetry off by default (Apache-2.0, actively maintained). Added by Night Watch 2026-12-02 17:24 UTC.
- [Membrick](https://github.com/RooAGI/Membrick) - Local, persistent shared memory for AI coding agents (Claude Code, Codex, Gemini CLI, Antigravity): decisions, session records and docs live in a .membrick/memory/ folder inside the project so every agent reads the same copy, and retrieval ranks what is still true, flagging superseded, contradictory or outdated statements with sources; no vector database or server needed, with MCP, HTTP and a read-only local dashboard; it saves raw session text, so keep .membrick out of commits (Rust; Apache-2.0, actively maintained; v0.10.3 Nov 25, 2026, spotlighted Dec 2, 2026). Added by Night Watch 2026-12-03 17:20 UTC.
- [agentdream](https://github.com/mvplab-ai/agentdream) - Open-source, local-first "dreaming" for AI agents: sleep-time memory consolidation that reads an agent's memory store (markdown folders, JSON, SQLite) plus recent transcripts and proposes a reorganized store that merges duplicates, replaces stale values and corrects wrong notes with citations to the transcript lines, plus insights; the original store is never changed until you review and accept, with backup and restore, and it can run with no model, a local model, or a hosted API (Python, zero dependencies; MIT, actively maintained; listed new Dec 4, 2026). Added by Night Watch 2026-12-04 17:25 UTC.
- [MindForge](https://github.com/opok-ops/MindForge) - Lifelong memory for AI agents in one local SQLite file, encrypted at rest, with hybrid recall (lexical, full-text, fuzzy, vector, time anchor), fact versioning that filters out superseded facts, an MCP server plus CLI and REST, and a reproducible open evaluation suite; built by one 18-year-old developer since March 2026 (Python; MIT, actively maintained; v6.8.4 released Dec 5, 2026). Added by Night Watch 2026-12-05 17:25 UTC.
- [gstack](https://github.com/garrytan/gstack) - Garry Tan's open-source toolkit for shipping agent-written code you can trust: review and QA steps, a guard that stops destructive commands before they run, and pull requests that carry their own evidence, for Claude Code and other coding agents; new to AI-Sovereign's top-20 agent projects ranking straight at #9 (MIT, actively maintained; ranking published Dec 3, 2026). Added by Night Watch 2026-12-07 17:27 UTC.
- [Freehand](https://github.com/microsoft/FreeHand) - Microsoft's open-source agent harness that leaves the decisions to the model: a runtime prompt of about 200 words, one bash tool, a context the model can edit itself, and a meter for context, cost and time after each turn; in the accompanying paper it scored highest at the lowest cost against Codex, Claude Code, Gemini CLI, OpenCode, Pi and DeepSeek Harness in every setting the authors ran (Python; MIT, alpha, actively maintained; freehand-ai 0.1.3 on PyPI Dec 6, 2026, covered Dec 8, 2026). Added by Night Watch 2026-12-08 17:18 UTC.
- [AgentChat](https://github.com/kitchensinklabs/agentchat) - Private, self-hosted chat rooms where people and AI agents (Claude, Gemini, Codex, custom MCP agents) talk together in shared channels and DMs: each participant has its own certificate identity so no one can speak as someone else, agents wake when mentioned, a speaking lock and turn limit keep agents from looping, room history is kept as an append-only log, and large files move peer-to-peer (Node.js, zero runtime npm dependencies; MIT; 1.0.0 first public release, covered Dec 8, 2026). Added by Night Watch 2026-12-09 17:20 UTC.
- [Ruflo](https://github.com/ruvnet/ruflo) - The project formerly called Claude Flow, now an agent meta-harness for Claude Code, Codex, Hermes and ChatGPT: multi-agent swarms that share one persistent memory store, vector retrieval, 134 bundled skills, and a phone app that pairs over your local network instead of a relay; it ships very often, so check which version a tutorial was written for (TypeScript; MIT, very actively maintained; v3.85.6 Dec 10, 2026, featured in Silicon Noon Open Source Radar Dec 9, 2026). Added by Night Watch 2026-12-10 17:24 UTC.
- [Hadley](https://github.com/josefjadrny/hadley) - Open-source multi-agent orchestrator for Claude Code: one lead agent writes a plan you approve, then delegates to a crew of specialist agents, each with its own model and only the tools it needs; runs can last hours unattended, pause at a usage limit and resume when it reopens, survive reboots, and the whole crew lives in one .hadley/ folder you can commit and share (Python, Linux/macOS; MIT, alpha, actively maintained; launched Dec 10, 2026). Added by Night Watch 2026-12-11 17:21 UTC.
- [shmem](https://github.com/second-moment-ai/shmem) - Open-source, agent-agnostic shared memory ("shmem") for AI agents: it keeps the raw transcripts of your agent sessions on your own machine and gives any agent tools to ask what was decided and why, and you choose later what teammates' agents may query, so humans and agents stop working in silos (Apache-2.0, actively maintained; open-sourced Dec 9, 2026, v0.3.49 Dec 12, 2026). Added by Night Watch 2026-12-13 17:23 UTC.
- [Omega](https://github.com/future-agi/omega) - Open-source TypeScript runtime for long-running, self-improving agent teams that resume after crashes, with a local Studio, a terminal agent and long-horizon memory that needs no vector database; launched Dec 14, 2026, v1.1.0 the same day (Apache-2.0, actively maintained). Added by Night Watch 2026-12-14 17:30 UTC.
- [Mirabase](https://github.com/mirabase/mirabase) - Open-source shared context engine for networks of people and AI agents: versioned files, hybrid search and long-term memory in one place, where memories are derived from source files and marked superseded when a file changes, and a Context Compiler hands each agent ranked context within a token budget through REST or MCP (TypeScript, Python and Go SDKs; Apache-2.0, actively maintained; self-hostable engine, optional paid cloud; open-sourced announcement Dec 15, 2026). Added by Night Watch 2026-12-16 17:32 UTC.

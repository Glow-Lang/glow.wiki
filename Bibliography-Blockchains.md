# Blockchain technologies

## General Concepts

### Blockchain 101
* [A Beginner's Guide To Blockchain](https://blockchaingirls.org/beginners-guide) (also at [she256](https://she256.org/guide/))
* Adversariality: [Ethereum is a Dark Forest, by Dan Robinson and Georgios Konstantopoulos](https://medium.com/@danrobinson/ethereum-is-a-dark-forest-ecc5f0505dff)

### Consensus Algorithms
* Byzantine Fault Tolerance:
 [Papers selected by Rick Dudley](https://medium.com/@AFDudley/byzantine-fault-tolerant-consensus-papers-1b4b47d27463) (2015);
 [A Guide to 99% Fault Tolerant Consensus, by Vitalik Buterin](https://vitalik.ca/general/2018/08/07/99_fault_tolerant.html);
 [Recycling the Agreement: Distributed Consensus on DAGs, by Aleph Zero's Adam Gagol](https://medium.com/aleph-zero-foundation/recycling-the-agreement-distributed-consensus-on-dags-b415e4ebc6d)
* Improve performance with [Compartmentalization](https://mwhittaker.github.io/publications/compartmentalized_paxos.html) (see [this summary](https://twitter.com/judofyr/status/1288929031816204294))
* [Self-Healing](https://eprint.iacr.org/2020/1021.pdf)
* [Ledger Design Language: Designing and Deploying Formally Verified Public Ledgers](https://eprint.iacr.org/2018/416.pdf) --- a meta-language to develop proven-by-construction consensus.


### Scaling
* [Ethereum wiki Sharding FAQ](https://github.com/ethereum/wiki/wiki/Sharding-FAQ)
* [Ethereum Sharding introduction and implementations](https://github.com/ethereum/wiki/wiki/Sharding-introduction-and-implementations).

### Proofs for Blockchain
* [A Survey of Smart Contract Formal Specification and Verification](https://arxiv.org/pdf/2008.02712.pdf)

### Humor
* ["Common Knowledge vs Mutual Knowledge", as illustrated by Friends](https://youtu.be/AksTw43U998)

## Layer 1 Solutions

### Bitcoin, its forks and clones
* Contracts on BCH:
  [New Bitcoin Cash Opcode Shows an Onchain Game of Chess is Possible](https://news.bitcoin.com/new-bitcoin-cash-opcode-shows-an-onchain-game-of-chess-is-possible/)

### Ethereum
* EVM 101:
  [Deconstructing a solidity contract](https://blog.zeppelin.solutions/deconstructing-a-solidity-contract-part-ii-creation-vs-runtime-6b9d60ecb44c),
  [EVM illustrated](https://takenobu-hs.github.io/downloads/ethereum_evm_illustrated.pdf).
* Specifications:
  [Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf),
  [KEVM: Semantics of EVM in K](https://github.com/kframework/evm-semantics),
  [Jello Paper](https://jellopaper.org/evm/),
  [EVM reference (opcodes, contract behaviour, memory layout)](https://ethervm.io/),
  [opcodes / memory layout cheatlist](https://ethereum.stackexchange.com/questions/119/what-opcodes-are-available-for-the-ethereum-evm),
  [memory layout](https://docs.soliditylang.org/en/v0.8.4/internals/layout_in_storage.html).
* Tooling:
  [Remix debugger](https://remix.ethereum.org/),
  [EVM decompiler by EtherVM](https://ethervm.io/decompile),
  [Consensys Labs' Ethereum developer tools list](https://github.com/ConsenSysLabs/ethereum-developer-tools-list),
  [Solium, linter and formatter for Solidity](https://github.com/duaraghav8/solium),
  [Ethertrust, analysis tool for smart contracts](https://www.netidee.at/ethertrust),
* Formal Verification and Correctness in Smart Contracts: [pirapira's efforts](https://github.com/pirapira/ethereum-formal-verification-overview/blob/master/README.md) including
  [eth-isabelle](https://github.com/pirapira/eth-isabelle) and
  [Bamboo](https://github.com/cornellblockchain/bamboo),
  [Towards verifying ethereum smart contract bytecode in Isabelle/HOL](https://dl.acm.org/citation.cfm?doid=3176245.3167084).
* Proxying:
  [Proxy libraries](https://blog.zeppelin.solutions/proxy-libraries-in-solidity-79fbe4b970fd),
  [DelegateProxy](https://blog.gnosis.pm/solidity-delegateproxy-contracts-e09957d0f201).
* Security:
  [Security Audit by QuantStamp](https://quantstamp.com/start).
* Infra / Production:
  [The Challenges of Building Ethereum Infrastructure](https://blog.lopp.net/the-challenges-of-building-ethereum-infrastructure/).
* Protocols:
  [Light Ethereum Subprotocol (LES)](https://github.com/ethereum/devp2p/blob/master/caps/les.md),
  [the Parity Light Protocol](https://github.com/ethereum/devp2p/blob/master/caps/pip.md),
  (PR for similar light client functionality [in geth](https://github.com/ethereum/go-ethereum/pull/16534/files)).
* Interactive help for Ethereum:
  [Go Ethereum gitter](https://gitter.im/ethereum/go-ethereum),
  [Ethereum Magicians](https://ethereum-magicians.org/top/all).
* Misc:
  [old Ethereum block hashes](https://github.com/amiller/ethereum-blockhashes).

### Algorand
* See the original whitepaper,
  [Vault](https://eprint.iacr.org/2018/269.pdf),
  and their bibliography...
* Algorand proof of correctness and controversy:
  [announce by runtime verification](https://runtimeverification.com/blog/formally-verifying-algorand-reinforcing-a-chain-of-steel-modeling-and-safety/),
  [medium article](https://medium.com/algorand/formal-verification-of-the-algorand-protocol-bbde5a52b830).
  [Counter-example](https://arxiv.org/abs/1905.04463),
  [also this](https://arxiv.org/pdf/1907.05523.pdf),
  [flaws?](https://hackernoon.com/a-fatal-flaw-in-algorand-professor-yongge-wang-takes-apart-their-renown-consensus-agreement-4c111286cdbb).

### Tezos
* AB tweet about [Learning Tezos](https://twitter.com/ArthurB/status/1365642482919301122)
* Contracts in Tezos:
  [Michelson: the language of Smart Contracts in Tezos (PDF)](https://www.tezos.com/static/papers/language.pdf),
  [Michelson-lang.com](https://www.michelson-lang.com/),
  [Tezos Forum on Smart contracts](https://forums.tezos.community/c/smart-contracts),
  [Michelson contracts need access to blockchain state](https://gitlab.com/tezos/tezos/issues/158),
  [Watching the Tezos blockchain](https://github.com/MiloDavis/Hacky-OCaml-to-connect-to-Tezos-node).
* [Taquito](https://tezostaquito.io/), a Tezos wallet, automatically generates Michelson + JavaScript from various languages.

### Kadena
* [Public Chain Interaction](https://kadena-io.github.io/kadena-docs/Public-Chain-Docs/)
* [wallet signing api](https://kadena-io.github.io/signing-api/)
* [nodes](https://github.com/kadena-io/chainweb-node)

### Storage
* Storage: [Swarm](https://swarm.ethereum.org) ([Book](https://gateway.ethswarm.org/bzz/latest.bookofswarm.eth/)), LBRY, SIA, FileCoin (IPFS), Swarm, NeoFS, Storj...
* Anti-Storage: [Chia](https://www.chia.net)

## Smart Contracts
See [Competition](Competition) for Smart Contract languages. See particularly: [Plutus](Competiton-Plutus), [Marlowe](Competition-Marlowe), ...

### Smart Contract Background Information
* [Smart Contracts History](https://infominer.id/bitcoin-history/smart-contracts/#smart-contract-history)
  is a resource with lots of information about the design of languages to specify "smart contracts",
  not all of them backed by a blockchain (indeed, going back to the 1960s).
* Works by [Fritz Henglein](http://hjemmesider.diku.dk/~henglein/).

### Smart Contract Vulnerabilities
* [Smart Contract Weakness Classification and Test Cases](https://swcregistry.io/)
* [Consensys: known attacks](https://consensys.github.io/smart-contract-best-practices/known_attacks/)
* [Solidity Recommendations](https://consensys.github.io/smart-contract-best-practices/recommendations/).
* [Ethereum Smart Contract Best Practices](https://consensys.github.io/smart-contract-best-practices/) including
* [ERC20: Missing return value bug](https://medium.com/coinmonks/missing-return-value-bug-at-least-130-tokens-affected-d67bf08521ca)

### Interoperability
* [Efficiently Bridging EVM Blockchains Relay Networks V2](https://blog.gridplus.io/efficiently-bridging-evm-blockchains-8421504e9ced) by Alex Miller,
* [Dogethereum: Retrofitting a two-way peg between blockchains](http://people.cs.uchicago.edu/~teutsch/papers/dogethereum.pdf),
* [Cosmos Inter-Blockchain Communication (IBC) Protocol](https://cosmos.network/docs/spec/ibc/).

## Layer 2

### Cardano
* [Plutus Haddocks](https://playground.plutus.iohkdev.io/tutorial/haddock/index.html)

### Atomic swaps
* [Ethereum atomic swaps with Bitcoin and most other coins, about to hit release](https://www.reddit.com/r/ethereum/comments/865e0l/ethereum_atomic_swaps_with_bitcoin_and_most_other/),
  [AltCoin](https://github.com/AltCoinExchange/ethatomicswap/),
  [RepublicProtocol](https://github.com/republicprotocol/eth-atomic-swap),

### Oracles
* Chainlink
* [Truthcoin on Oracles vs Contracts](http://www.truthcoin.info/blog/contracts-oracles-sidechains/)
  (lots of great ideas, lots of more dubious ideas; great food for thought).
* [Kleros](https://kleros.io)

### State Channels
* Cardano's Hydra
* [Connext](https://github.com/connext/vector/tree/main/modules/contracts/src.sol)
* [Ant Routing scalability for the Lightning Network](https://arxiv.org/pdf/2002.01374.pdf)

### Side-Chains Bound by Contracts
* [Plasma](https://plasma.io/),
  [Plasma Group](https://plasma.group/) ([RIP](https://medium.com/plasma-group/on-to-new-beginnings-e9d76b170752)),
  [ETH Research on Plasma](https://ethresear.ch/search?q=plasma),
  [Construction of a Plasma Chain 0x1](https://blog.omisego.network/construction-of-a-plasma-chain-0x1-614f6ebd1612) ([MVP git](https://github.com/omisego/plasma-mvp.git)),
  [Joseph Poon's talk at Deconomy 2018: "Consensus and Cryptoeconomic Incentive Mechanisms"](https://youtu.be/nZKdy7kZGBc).
* [Optimism](https://medium.com/ethereum-optimism/optimism-cd9bea61a3ee) [docs](https://docs.optimism.io/)

## DEX
* [Saturn](https://www.saturn.network/blog/what-is-saturn-network/) ([git](https://github.com/saturn-network/))
* [Paraswap](https://www.paraswap.io/)
* [Serum, DEX on Solana](https://projectserum.com/serum_white_paper.pdf)
* [Komodo BarterDEX](https://komodoplatform.com/decentralized-exchange/)

## Wallet
### Hard Wallet
* [Ledger](https://www.ledger.com/)
* [Trezor](https://wiki.trezor.io/Developers_guide), distant second
* [KeepKey](https://shapeshift.com/keepkey), distant third
* YubiKey: [Purse](https://github.com/drduh/Purse)
### Soft Wallets and chats
* [Status](https://status.im/developer_tools/)
* [MetaMask](https://metamask.io/) ([github](https://github.com/MetaMask/metamask-extension))

## Development Tools
### Some toolkits
* [Ethereum build tools](https://ethereum.org/en/developers/learning-tools/)
* [Blockstack](https://www.blockstack.org/)
* Parity: the [Substrate](https://www.parity.io/substrate/) framework, and
  [PolkaDot](https://polkadot.network) and its [parachains](https://wiki.polkadot.network/docs/en/learn-parachains)

## Bad Stuff, Disrecommended
### Bad papers
* [Impossibility of the Obama-Trump contract](https://eprint.iacr.org/2018/252.pdf) - this article already assumes a successful 51% attack, which makes it entirely moot.

## Other bibliographies
* [Bitcoin History](https://infominer.id/bitcoin-history/)
* [IOHK papers](https://iohk.io/research/papers/)
* [CoinMetrics resources](https://coinmetrics.io/resources/)
* some old timer once published a link to a trove of papers... where?

## More, to be sorted
* [Elixxir](https://elixxir.io/introduction)
* [Arbitrum](https://arbitrum.io)
* [Near](https://near.org)
* [Fluence](https://fluence.network)
* [Cosmos](cosmos.network)
* [Aether](https://getaether.net/)
* [RGB](https://rgb-org.github.io/)
* [Ergo](https://ergoplatform.org/en/)
* [THOR](https://thorchain.org/)

Support multiple blockchains:

### EVM
  - [x] (2020) Ethereum, Ethereum Classic, Cardano EVM side-chain, etc.
     - [x] Test on Ethereum
     - [x] Test on Cardano EVM Devnet
     - [ ] Test on [Ethereum Classic](https://etclabs.org/), [Binance Smart Chain](https://bnbsmartchain.com/), [SKALE](https://skale.network/), [Celo](https://celo.org), [Quorum](https://www.goquorum.com/developers), [TRON](https://tron.network/), [Klaytn](https://www.klaytn.com/), [VeChain](https://www.vechain.com), Athereum, TomoChain, GoChain, Harmony One...
  - [ ] (2021Q1) Test on many networks
  - [ ] Dynamic network switching

### Plutus
  - [x] (2020) Work on Plutus Application Framework mock blockchain
  - [ ] (2021Q3) Run on production Cardano blockchain
  - [ ] (2021Q4) Compile directly to Plutus Core

### Bitcoin Script
Each Bitcoin fork has its own variant of Bitcoin Script, and while none of them is an agreeable virtual machine to target, it is possible to write a compiler backend that targets most of them. However, there are many issues to overcome
  - The variant of Bitcoin Script in BTC was wantonly enucleated (this was one of the reasons of the schism with BCH). Notably, a transaction can't verify any commitment to the outputs, which severely limits how interactions can do dynamic price computations. It is possible to e.g. split the contract in one sub-contract per bit of the price, each with its redundant UTXO, but this would induce a large multiplier (10x-50x) to scaling issues and transaction fees that are already highly problematic.
  - BCH, the Liquid Network (Blockstream's side-chain for BTC), and many other forks or clones use variants of Bitcoin that can verify output commitments, and thus be used in semi-sensible contracts. But even then, just the "administrative" overhead to maintaining contract state consumes most of the resource limits of each transaction, which means that a lot of optimizations have to go into the compiler just to fit useful chunks of computations into a transaction. This is a lot of work, and the transaction fees will still be high, so even then most users will want to minimize their use of such solutions. Thus, an expensive task for a reduced market, clearly not a low-hanging fruit.
  - Hopefully, at some point, some leaders in the Bitcoin community will fund such work and/or amend their chains to be more usable, but these chains tend to have governance issues, and it may take years for progress to be visible.
  - [ ] (2022?) Bitcoin Cash [A112](https://github.com/AlacrisIO/meta/issues/112)
  - [ ] Bitcoin
  - [ ] Liquid Network
  - [ ] Decred
  - ...

### RiscV
  - [ ] Nervos

### WebAsm
  - [ ] PolkaDot
  - [ ] Fluence

### Michelson
  - [ ] Tezos

### Pact
  - [ ] Kadena

### Scilla
  - [ ] Zilliqa

### Algorand
  - [ ] Algorand

### More?
  - [ ] Use some proven-correct compiler infrastructure such as [DeepSEA/Blockchain](https://certik.org/deepsea_blockchain.html) or [CakeML](https://github.com/CakeML/cakeml) as backend?
  - [ ] [Hedera Hashgraph](https://hedera.com/services)? Through its EVM subchains?
  - [ ] EOS

### Richer interactions
- [x] Support for native asset in interaction
- [x] Interactions with two participants
- [x] Multiple asset classes in the same interaction. [#7](https://gitlab.com/mukn/glow/-/issues/7)
- [ ] Flexible number of asset classes (>3) [#154](https://gitlab.com/mukn/glow/-/issues/154)
- [ ] Private interaction parameters [#47](https://gitlab.com/mukn/glow/-/issues/47)
- [ ] Static number of participants greater than two in an interaction.
- [ ] Dynamic set of participants in an interaction
- [ ] An open set of participants in each of many roles in a DApp
- [ ] "Choice" points / explicit timeouts / points where more than one participant may act. [#25](https://gitlab.com/mukn/glow/-/issues/25)
- [ ] Off-chain communication as part of the language
- [ ] `input` function taking reflective context parameter, integrated with UI

### Upward Layers of Abstraction
- [x] Direct-style code generation
- [ ] Automatic collateral insertion [#26](https://gitlab.com/mukn/glow/-/issues/26)
- [ ] Generalized State Channels [#112](https://gitlab.com/mukn/glow/-/issues/112)
- [ ] Space Compression [A#128](https://github.com/AlacrisIO/meta/issues/128)
- [ ] Time Compression [A#129](https://github.com/AlacrisIO/meta/issues/129)
- [ ] Some VM in *Glow* [A#59](https://github.com/AlacrisIO/meta/issues/59) [A#60](https://github.com/AlacrisIO/meta/issues/60) [A#131](https://github.com/AlacrisIO/meta/issues/131) (see also Truebit, Fluence)
- [ ] Logical queries about a monotonic verifiable data structure (based on [CQL](https://conexus.ai/cql)?)
- [ ] zero-knowledge proofs for verification of arbitrary *Glow* interactions, so *Glow* can compile everything down to zk-SNARK's, and everyone watching the chain can see that some contract was invoked, yet no one can know what the contract was about unless a participant tells them what only they know—all that can be inferred is the number of steps taken.
- [ ] Sufficient models of existing blockchains for interoperability [A#110](https://github.com/AlacrisIO/meta/issues/110)
- [ ] Side-chain Markets with MKB [A#54](https://github.com/AlacrisIO/meta/issues/54) ⇐ *Beta network that enables a Token event*
- [ ] Operator Markets
- [ ] Plasma Chains
- [ ] Game-semantic enforcement of contractual obligations as logical predicates

### Type System
- [x] Typechecker based on MLsub
- [ ] User-defined algebraic datatypes [#68](https://gitlab.com/mukn/glow/-/issues/68)
- [ ] Recursive functions
- [ ] Recursive datatypes
- [ ] A variety of integer types. Refinement typing of Nat with Z3 ?
- [ ] Bytes type, maybe also string types?
- [ ] Abstract asset types
- [ ] Higher-order module
- [ ] Implicits or Typeclasses
- [ ] Be able to type the Prototype Object System
- [ ] Be able to type our Scheme runtime
- [ ] Be able to type our Scheme compile-time

### Flow control
- [x] One party *must* act, i.e. chooses whether to act or timeout.
- [x] "Small" functions (terminate within the transaction) with no reentrancy allowed.
- [ ] Small functions, recursive, with user-specified loop invariants(?)
- [ ] "Big" functions.
- [ ] Multiple-worlds at the same time.
- [ ] Race condition between multiple participants, typically in a contract where who wins the race ultimately doesn't matter: side-chain operators post independent transactions; higher bidders override lower bidders; a CRDT merges the results; etc.
- [ ] Verification that these choices span all possibilities; drop checks that are not necessary considering the interest of the actor, e.g. if an actor may pick an amount for what they receive, it's their fault if they pick less than the maximum allowed, so the amount needs not be explicitly tested.

### Interoperability
- [ ] FFI to call Solidity
- [ ] FFI to be called from Solidity
- [ ] Support for DApp combining code on multiple blockchains

### Optimizations
- [ ] Select when to merklize data structures or not.
- [ ] Better code generator that has a model of the structure of the Ethereum stack.

### TODO
- [ ] Integrate any relevant information from Alacrity archive: [language scope](https://github.com/AlacrisIO/alacrity/blob/master/archive/language-scope.md)

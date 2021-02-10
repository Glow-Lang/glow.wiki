Richer interactions:
- [ ] Multiple asset classes in the same interaction.
- [ ] Static number of participants greater than two in an interaction.
- [ ] Dynamic set of participants in an interaction
- [ ] An open set of participants in each of many roles in a DApp
- [ ] "Choice" points / explicit timeouts / points where more than one participant may act.
- [ ] Off-chain communication

Upward Layers of Abstraction:
- [ ] Generalized State Channels #112
- [ ] Space Compression 
- [ ] Interpreting a VM / Compiling to the VM (see Truebit? Fluence?)

Type System:
- [ ] User-defined algebraic datatypes.
- [ ] Recursive datatypes
- [ ] A variety of integer types. Refinement typing of Nat with Z3 ?
- [ ] Bytes type, maybe also string types?
- [ ] Abstract asset types
- [ ] Higher-order module
- [ ] Implicits or Typeclasses

Flow control:
- [x] One party *must* act, i.e. chooses whether to act or timeout.
- [ ] Small recursive functions, with user-specified loop invariants(?)
- [ ] "Big" functions.
- [ ] Multiple-worlds at the same time.
- [ ] Race condition between multiple participants, typically in a contract where who wins the race ultimately doesn't matter: side-chain operators post independent transactions; higher bidders override lower bidders; a CRDT merges the results; etc.
- [ ] Verification that these choices span all possibilities; drop checks that are not necessary considering the interest of the actor, e.g. if an actor may pick an amount for what they receive, it's their fault if they pick less than the maximum allowed, so the amount needs not be explicitly tested.

Interoperability:
- [ ] FFI to call Solidity
- [ ] FFI to be called from Solidity
- [ ] Support for DApp combining code on multiple blockchains

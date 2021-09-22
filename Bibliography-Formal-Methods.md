# Formal Methods
Everything and anything that can help automate making software more correct, more robust, etc.

## Overview

[pressron - Why Writing Correct Software Is Hard](https://pron.github.io/posts/correctness-and-complexity)

## Social Methods
### Discipline
* [Some thoughts on security after ten years of qmail 1.0 (2007)](https://cr.yp.to/qmail/qmailsec-20071101.pdf)
* [Stamping on event-stream](https://www.hillelwayne.com/post/stamping-on-eventstream/)

### Complexity
* Algorithmic Complexity 102: [user feedback is an instant O(1)]()
* [How Complex Systems Fail](https://web.mit.edu/2.75/resources/random/How%20Complex%20Systems%20Fail.pdf)

## Types

### Types in Lisp
* [Coalton](https://github.com/stylewarning/coalton), a dialect of ML embedded in Common Lisp
* [Shen](http://shenlanguage.org/), a Lisp dialect in which you write your own type system with sequent calculus
* [Cur](https://docs.racket-lang.org/cur/index.html), a Racket language with dependent types
* [Typed Racket](https://docs.racket-lang.org/ts-reference/index.html), a Racket language with types
* [Hackett](https://lexi-lambda.github.io/hackett/), a Racket language like Haskell with macros
* [LispNYC presentation on dependent types in 100 lines of Racket by Gershom Bazerman](https://www.meetup.com/LispNYC/events/217730802/)
* [Stuck Macros, by Samuel Gélineau](https://www.youtube.com/watch?v=nUvKoG_V_U0)
* [Rosette](https://docs.racket-lang.org/rosette-guide/), solver-aided programming for Racket

### Dependent Types
* [Lean](https://leanprover.github.io/theorem_proving_in_lean/)
* [Cedille](https://cedille.github.io/), with its "extrinsic" (Curry-style) types as annotations
  to untyped terms (vs intrinsic / Church style as parts of the term).
* [Caledon](https://github.com/mmirman/caledon)
* [Habit](http://www.habit-lang.org)
* [Tyrade](https://github.com/willcrichton/tyrade)
* [CakeML](https://github.com/CakeML/cakeml), and [Ramana Kumar's thesis](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-879.html)
* Idris, Coq, Agda, F*, ATS, NuPRL, Isabelle, HOL, Epigram, Cayenne...

## Logic

### Game Theory
* [Jules Hedges's compositional game theory bibliography](https://julesh.com/compositional-game-theory-bibliography/), including [The game semantics of game theory](https://arxiv.org/abs/1904.11287).

### Protocol Verification
* [Noise Explorer](https://symbolic.software/noiseexplorer.html)

## Lightweight formal methods
* [fuzzing smart contract compilers](https://blog.trailofbits.com/2021/03/23/a-year-in-the-life-of-a-compiler-fuzzing-campaign/)

## Applied to Blockchain
* [ERC777-K](https://runtimeverification.com/blog/erc777-k-formal-executable-specification-of-erc777/)
* [Formal Verification of OpenZeppelin's ERC20 Token Contract](https://github.com/runtimeverification/verified-smart-contracts/blob/master/erc20/zeppelin/README.md)
* [Peng Wang](https://people.csail.mit.edu/wangpeng/)['s](https://www.csail.mit.edu/event/type-system-resource-bounds-type-preserving-compilation-and-its-application-ethereum-smart) [thesis](https://people.csail.mit.edu/wangpeng/phd-thesis.pdf) ([code](https://github.com/wangpengmit/phd-thesis-supplemental), [timl](https://github.com/mit-plv/timl))
* Formalization for smart contracts:
  [Scilla-coq](https://github.com/ilyasergey/scilla-coq)
  (see paper [Scilla: a Smart Contract Intermediate-Level LAnguage](http://ilyasergey.net/papers/scilla-overview.pdf)),
  [TezosCoq](https://github.com/tezos/tezoscoq), ...

## To Sort
* [Modularity for Decidability of Deductive Verification with Applications to Distributed Systems](https://www.cs.tau.ac.il/~odedp/modularity-for-decidability.pdf), a good approach to proving correctness of complex distributed systems.
* [Type System for Resource Bounds with Type-Preserving Compilation and Its Application for Ethereum Smart Contracts](https://www.csail.mit.edu/event/type-system-resource-bounds-type-preserving-compilation-and-its-application-ethereum-smart) can prove bounds on gas usage in some EVM contracts.
* [Formal Specification and Verification of Smart Contracts in Azure Blockchain](https://arxiv.org/pdf/1812.08829.pdf) uses model checking to find and fix bugs in simple Solidity contracts.
* [Computability Logic](http://www.csc.villanova.edu/~japaridz/CL/)
* [K Framework](http://www.kframework.org/index.php/Main_Page),
* Session Types for conversations:
 * [Parametrized Extensible Effects and Session Types](http://okmij.org/ftp/Haskell/extensible/param-eff.pdf)
   by Oleg Kiselyov,
 * [Acute](http://www.cl.cam.ac.uk/~pes20/acute/) and its successor
   [HashCaml](http://www.cl.cam.ac.uk/~pes20/hashcaml/) by Peter Sewell.
   Interesting, but they "only" address naming and marshalling,
   and with a weak security model.
 * [Cryptographic Protocol Explication and End-Point Projection](https://cs.brown.edu/~sk/Publications/Papers/Published/mk-crypto-prot-expl-epp/)
   by Jay McCarthy and Shriram Krishnamurthi (2008), or that cites it,
   [Cryptographic protocol synthesis and verification for multiparty sessions](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/01/cryptographic-protocol-synthesis-and-verification-for-multiparty-sessions-csf09.pdf)
   by Karthikeyan Bhargavan, Ricardo Corin, Pierre-malo Deniélou, Cédric Fournet, James J. Leifer (2009).
   Or [things that cite the latter](http://citeseerx.ist.psu.edu/showciting?doi=10.1.1.156.187).
   [Conversational Concurrency](http://syndicate-lang.org/tonyg-dissertation/) by Tony Garnock-Jones.
* More Coq for operating systems: [Bedrock](https://github.com/mit-plv/bedrock2), [CertiKOS](https://www.cs.yale.edu/flint/certikos/)
* Formal Method advocacy:
  [What do Formal Methods actually Guarantee?](https://medium.com/alacris/what-do-formal-methods-actually-guarantee-d94ae8802be2),
  [Formally Verified Software in the Real World](https://cacm.acm.org/magazines/2018/10/231372-formally-verified-software-in-the-real-world/fulltext),
* [Z3 tutorial](https://rise4fun.com/z3/tutorial),
* [DeepHOL](https://deepai.org/publication/holist-an-environment-for-machine-learning-of-higher-order-theorem-proving).
* For complex information propagation during type analysis, ekmett suggests Rete + propagators?

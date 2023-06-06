# Cryptographic Technologies

Not Blockchain-centric

## Cryptographic primitives

### Multisig
* [Schnorr signatures](https://blog.chain.link/threshold-signatures-in-chainlink/) are O(1) space-efficient but take O(n³) messages so only scale to a few participants, though it looks like Zcash's [variant](https://blog.coinbase.com/frost-flexible-round-optimized-schnorr-threshold-signatures-b2e950164ee1) of [FROST](https://eprint.iacr.org/2020/852) might solve the latter issue. See also [BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki), [Threshold Signatures with Private Accountability (TAPS)](https://eprint.iacr.org/2022/1636) and [Schnorr Wizardry](https://github.com/t-bast/lightning-docs/blob/master/schnorr.md).
* ECDSA threshhold multisig: [Rust implementation](https://github.com/ing-bank/threshold-signatures) of [Gennaro Goldfeder (2019 revision)](https://eprint.iacr.org/2019/114); [2020 Survey](https://eprint.iacr.org/2020/1390); [2022 review](https://research.nccgroup.com/2022/06/15/public-report-threshold-ecdsa-cryptography-review/);
[Design and analysis of a distributed ECDSA signing service (2022), by Groth & Shoup, used by DFINITY, for (f+1)-out-of-n where f<n/3](https://eprint.iacr.org/2022/506)
* [BLS signatures](https://en.wikipedia.org/wiki/BLS_digital_signature) are slightly more expensive to check but only take O(n) messages and so scale to larger number of participants. --- see what Chainlink does about it.
* [Threshold-optimal DSA/ECDSA signatures and an application to Bitcoin wallet security](https://eprint.iacr.org/2016/013.pdf)
* Q: can we efficiently *reshuffle* a same multisig key with a thousand members,
  such that the old committee has no advantage with the new committee?

### Homomorphic Encryption
* [zk-SNARKs](Bibliography-Cryptography-zk-SNARKs)
* STARKs, e.g. from [Starkware](https://starkware.co/)
* [zkps in 2019](https://www.theblockcrypto.com/post/52004/look-there-where-emerging-use-cases-for-zkps-in-2019)
* [Reusable Non-Interactive Secure Computation](https://eprint.iacr.org/2018/940.pdf)
* [Jonathan Katz](http://www.cs.umd.edu/~jkatz/papers.html),
* ... something in F* or Coq from MSR Cambridge?

### Time-Lock Encryption
* [Time-lock encryption](https://www.gwern.net/Self-decrypting-files)

## Protocols
### Multi-Party Computation
* [Efficent Multi-Party computation toolkit](https://github.com/emp-toolkit)
* [Obliv-C](https://oblivc.org/)

### Humor
* [Alice and Bob](https://en.wikipedia.org/wiki/Alice_and_Bob)

[vyper](https://github.com/ethereum/vyper) is supposed to be a "better" alternative to Solidity, but is it? It has a different syntax, more Python-like, but ultimately, it seems to be essentially the same language as Solidity, with a different syntax and a few minor changes, and a lot of arbitrary restrictions. The restrictions do abstract away a few frequent low-level issues with Solidity, but also make writing or testing software significantly harder. But more importantly, these restrictions are not guided by a high-level domain-specific model of what DApps *should* do, only by low-level considerations of frequent mistakes. Frankly unimpressive.

See notably these two 2019 reviews of vyper, by
[Steve Marx from Consensys](https://consensys.net/diligence/blog/2019/10/vyper-preliminary-security-review/) and
[josselinfeist from TrailOfBits](https://blog.trailofbits.com/2019/10/24/watch-your-language-our-first-vyper-audit/).

### Persistence
- [ ] (2021Q1) Replace leveldb with Postgres but restrict ourselves to IndexedDB-compatible API.
- [ ] (2021Q2) Persist Continuations
- [ ] (2021Q4) Distributed persistence with replication in multiple data centers
- [ ] (2022) Encrypt all the data in databases. See also [Wallet Roadmap](Wallet Roadmap)

### Reflection
- [ ] (2022) Have compiler support first-class implementation protocol,
      enabling dynamic code instrumentation at runtime.
- [ ] (2022) Implement said runtime instrumentation, for e.g.
      debugging, monitoring, performance tracking, etc.
      --- also, when we do verification of VM computations,
      for automatic working graph extraction.

### Software isolation and Capabilities
- [ ] (2022) DApps to be isolated, each in their own VM
- [ ] (2022) Compute and enforce sensible size limits on each VM.
- [ ] (2023) Capability-based computations, with linear types

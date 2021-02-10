### Persistence
- [ ] Replace leveldb with Postgres but restrict ourselves to IndexedDB-compatible API.
- [ ] Persist Continuations
- [ ] Distributed persistence with replication in multiple data centers
- [ ] Encrypt all the data in databases. See also [Wallet Roadmap](Wallet Roadmap)

### Reflection
- [ ] Have compiler support first-class implementation protocol,
      enabling dynamic code instrumentation at runtime.
- [ ] Implement said runtime instrumentation, for e.g.
      debugging, monitoring, performance tracking, etc.
      --- also, when we do verification of VM computations,
      for automatic working graph extraction.

### Software isolation and Capabilities
- [ ] DApps to be isolated, each in their own VM
- [ ] Compute and enforce sensible size limits on each VM.
- [ ] Capability-based computations, with linear types


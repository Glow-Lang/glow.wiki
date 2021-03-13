### Documentation
- [ ] Search engine on the website
- [ ] Divide website in 4 quadrants: (goal-oriented vs exploratory) vs (concrete vs abstract)

### Building
- [x] Build deterministically via Nix
- [ ] Use Nix flakes? Migrate to GUIX?
- [ ] Fix gxpkg for interactive manual build [G#590](https://github.com/vyzo/gerbil/issues/590)

### Compiler Passes
- [ ] Complete the parser so all tests can work from Glow source
  + [ ] Pattern Matching, more complex patterns

### Testing
Can we validate our code and identify relevant issues before we hit production?
- [x] Continuous testing and delivery.
- [ ] Unit tests with minimal need for infrastructure.
- [ ] Integration tests with various supported networks.
- [ ] Property-based testing.
- [ ] Test attack/failure scenarios.
- [ ] Review real-world attacks/failures and make sure we cover them.
- [ ] Provide check-lists for auditing apps

### Observability
Can users and operators see the current state of their DApps?
- [ ] Launch DApp from IDE.
- [ ] Generate trace log that can be observed at source-level.
- [ ] Observe current state of any individual DApp from IDE.
- [ ] Real-time monitoring for all assets at rest or in flight across all DApps.

### Debuggability
Can developers identify and fix issues during development?
- [ ] Syntax highlighting
- [ ] Understandable, searchable, actionable error messages
- [ ] Runtime debugging (SLIME and/or language server)
- [ ] Source-level debugging at many language levels

### Actionability
Can operators fix issues in Production?
- [ ] Detect fishy situations, get alerts
- [ ] Allow operators to temporarily freeze some DApps or manually take over, especially if/when the automated handlers are stuck somehow.

### DApp Upgradability
Can we smoothly upgrade a DApp to enable new features or security fixes, without losing assets or users in the process?
- [ ] Remembering by hash old versions of contracts as compiled by previous versions of the compiler (especially after they’ve been deployed in production)
- [ ] Code upgrade within one contract by participant/operator agreement
- [ ] Support for centralized upgradable contracts
- [ ] Asset migration from one contract to the next
- [ ] Support for centralized upgradable contracts with grace period for migration
- [ ] Support for voting-based instead than centralized upgrades

### Chaos Engineering
Can we constantly attack ourselves so we know our code is robust against attacks?
- [ ] Daemon to break things at random
- [ ] Detect when attacks happen and be able to monitor it.
- [ ] Stop or diminish random breakage when actual attacks hit?

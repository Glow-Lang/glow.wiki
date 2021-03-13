(See also the [Wallet Roadmap](Roadmap%3a Wallet).)

### Sending tokens from A to B

This is the simplest “DApp” ([124](https://gitlab.com/mukn/glow/-/issues/124))

- [ ] (2021-02) Just send tokens from A to B, from a single type, on a single network. [3d]
- [ ] (2021-02) Send a basket of tokens of many types, in one step per token type. [2d]
- [ ] (2021-02) Send a basket of tokens in one atomic step on one network. [2d]
- [ ] ***ALWAYS*** also gather, display and record prices in terms of the user's unit of fiscal accounting (e.g. USD, CAD, EUR, JPY, etc. — for test networks, have a tUSD, tCAD, etc.)
- [ ] In a single verifiable step, send a basket of tokens across multiple networks.

### Simple DApps

- [ ] (2021-04) UI for the buy_sig contract [2d]
  - Select address from
  - copy/paste or drag-n-drop the document to be signed
- [ ] (2021-04) UI for the rps contract [3d]
  - Applications that require multiple steps of interaction, would typically request from the wallet that it should grant the application layer the funds necessary to cover the interaction plus its estimated worst-case gas, so that users don’t have to sign multiple messages in a timely manner. Unless the user wants to be involved in every step.
  - The user is alerted in case funds are insufficient e.g. because the price of gas shot up.
- [ ] (2021-04) UI for a basket swap contract [2d]
  - I sell you this basket of tokens, you sell me that basket of tokens. Atomic transaction.
- Contact management
  - [ ] Maintaining your own contact list
    - [ ] Whom do you trust to see your IP address vs communicate via onion routing / mix network?
  - [ ] Finding other people by p2p identities
  - [ ] Directories to find other people
- [ ] Chat integration
  - [ ] Text chat
  - [ ] Copy/paste
    - [ ] With context-dependent restrictions?
    - [ ] Insert cancellable lazy values while waiting for authorization?
  - [ ] Drag&drop
    - [ ] With context-dependent restrictions as for copy/paste
  - [ ] Ability to negotiate terms of an interaction in a chat
  - [ ] Automated assistance in filtering out unacceptable deals
  - [ ] Video chat at the same time as the above
  - [ ] Locally searchable message database
  - [ ] Email replacement?

### DApp Explorer
- [ ] Easy access to DApp library from the sidebar.
- [ ] automagically place DApps in a 2d layout like productchart.com
- [ ] zoom or hover on DApp to see its source
- [ ] Market integration

### Developer Interface

- [ ] (2021-05) API for writing UIs to Glow DApps [5d]
  - The network interaction is specified using Glow
  - The UI is written in Scheme or JS
- [ ] (2021-05) Gerbil Scheme REPL based on https://gambitscheme.org/try on which to run interactions [5d]
- [ ] (2021-06) Text Editor plus buttons/forms for actions: [2d]
  - Save / Load
  - Compile
- [ ] Run formal verification tools
- [ ] Run tests
  - Deploy on test network (with parameters / interaction from UI)
- [ ] Deploy on production network
- [ ] Syntax highlighting
  - [ ] Background coloring depending on which role is active & whether the action is private/public
- [ ] Structured Editing a la Hazel, Darklang, Unison, Lamdu, ProjecturEd, etc.
- [ ] Graphical programming a la Blockly, Scratch, Snap!, etc.

### Interactive Debugging
Can developers identify and fix issues during development?
- [ ] Understandable, searchable, actionable error messages
- [ ] Traces, at various levels of abstractions, as objects you can manipulate, compare, etc.
- [ ] Source-level debugging at many language levels
- [ ] Runtime debugging (SLIME and/or language server)
- [ ] Running an interaction with debugging enabled from the start
- [ ] Enabling the debugger in the middle of an interaction
- [ ] Replaying previous traces
- [ ] Zooming in or out of traces (recompute if needed)
- [ ] Omniscient debugging (with proper traces, can be retroactive)
- [ ] Evaluating prospective branching futures from any point in a trace
- [ ] Intervene in ongoing live interaction.
- [ ] Debugging is always on, only lens is super-high-level by default just to provide feedback about progress.
- [ ] Running on an abstract blockchain with immediate confirmation and/or concurrency control to test race conditions.
- [ ] Injecting failures for testing with the same infrastructure as debugging

### Observability
Can users and operators see the current state of their DApps?
- [ ] Launch DApp from IDE.
- [ ] Generate trace log that can be observed at source-level.
- [ ] Observe current state of any individual DApp from IDE.
- [ ] Real-time monitoring for all assets at rest or in flight across all DApps.

### Actionability
Can operators fix issues in Production?
- [ ] Detect fishy situations, get alerts
- [ ] Allow operators to temporarily freeze some DApps or manually take over, especially if/when the automated handlers are stuck somehow.

**Glow UI Roadmap**

**End-User UI**

***Sending tokens from A to B***

This is the simplest “dApp”
- (2021-02) Just send tokens from A to B, from a single type, on a single network. [3d]
- (2021-02) Send a basket of tokens of many types, in one step per token type. [2d]
- (2021-02) Send a basket of tokens in one atomic step on one network. [2d]
- (Future) In a single verifiable step, send a basket of tokens across multiple networks.

***Managing identities***

A wallet is pointless if addresses are unintelligible gibberish that you can never be sure is quite right. Instead, we want to present identities in a human-intelligible way.
- (2021-03) Identities as first-class UI-manipulatable objects. [5d]
  - There is a Rolodex, “contact set” of known identities.
  - Some identities we control: we have known private keys (or we trust some other device we control to have access to them).
  - Identities have hierarchical subidentities.
- (2021-03) All changes logged in a local monotonic journal. [3d]
- (Future) Make that journal into a queryable database.
- (Future) UI for managing tagged context
  - Every identity has tags, that determine in what contexts to use them.
  - Contexts are a list of tags or tag filters
  - Tags can themselves be hierarchical
  - Contexts can have background colors associated with them in the UI to make it clear.
  - Some interactions are only possible in certain contexts, i.e. you can only interact with a work contact from a work account, or from a personal contact from a personal  account.
  - Having a set of active DApps that are valid in the current context
  - UI: Be able to browse the active DApps in the context, alphabetically, in historical use order quick selection, etc.
  - Applications run in a context have limited capabilities that prevent them from accessing things outside their context.
  - Once deployed, a contract interaction happens in the narrowest necessary context.
  - Having per-DApp validation of parameters and also economic validation of what kind of parameters make sense
  - Integration with outside wallets for signature management(?)
  - Log all user-level events, be able to browse them, etc.
- (Future) Sub-identities can be managed using Hierarchical Deterministic wallets:
  - BIP32 / BIP39 / BIP44 HD wallet https://en.bitcoin.it/wiki/BIP_0032 https://en.bitcoin.it/wiki/BIP_0039 https://en.bitcoin.it/wiki/BIP_0044 https://en.bitcoin.it/wiki/BIP_0043
  - HD wallet in Ethereum https://wolovim.medium.com/ethereum-201-hd-wallets-11d0c93c87f7
- (Future) Backend to import and export (part) of the list of contact entries
  - Maybe use JSContact? https://tools.ietf.org/id/draft-stepanek-jscontact-00.html
  - TODO: What are relevant standards? What are the relevant opensource applications? What do Cardano wallets use? What if we need extensions for e.g. our tagging support?
- (Future) UI to import and export part of the contact list with other applications.
  - First-class contact sets as UI-manipulatable objects, not just “the” contact set.
  - Filter a contact set with tags / some query, plus manual selection.
  - Operations on a contact set: export, import, merge, etc.
  - Merge or split individual contacts
  - Import a contact set as an object, filter it, edit it, then merge the result into “the” contact list.
  - Ability to fix or normalize names not just in one context but all contexts.
- (Future) A special tag is valid, that comes with a validity date and a reason, as in:
  - “Valid starting 2020-01-01 (joined the company)”
  - “Invalid starting 2021-12-31 (will leave the company)”
  - “Invalid since 2020-11-05 (person diseased)”
- (Future) By default, only currently valid results that fit the context’s tag criteria are presented.
- (Future) Integration with whatever directories people use:
  - OpenPGP
  - Keybase
  - Active Directory
  - LDAP, etc.
- (Future) Managing multi-signature contracts in terms of the identities that partake.

***Simple DApps***

- (2021-04) UI for the buy_sig contract [2d]
  - Select address from
  - copy/paste or drag-n-drop the document to be signed
- (2021-04) UI for the rps contract [3d]
  - Applications that require multiple steps of interaction, would typically request from the wallet that it should grant the application layer the funds necessary to cover the interaction plus its estimated worst-case gas, so that users don’t have to sign multiple messages in a timely manner. Unless the user wants to be involved in every step.
  - The user is alerted in case funds are insufficient e.g. because the price of gas shot up.
- (2021-04) UI for a basket swap contract [2d]
  - I sell you this basket of tokens, you sell me that basket of tokens. Atomic transaction.
- (2021-05) API for writing UIs to Glow DApps [5d]
  - The network interaction is specified using Glow
  - The UI is written in Scheme or JS

***Developer Interface***

- (2021-05) Gerbil Scheme REPL based on https://gambitscheme.org/try on which to run interactions [5d]
- (2021-06) Text Editor plus buttons/forms for actions: [2d]
  - Save / Load
  - Compile
- (Future) Run formal verification tools
- (Future) Run tests
  - Deploy on test network (with parameters / interaction from UI)
- (Future) Deploy on production network
- (Future) Syntax highlighting
- (Future) Debugger to deploy, run, trace, omniscient-debugging, debug, replay an arbitrary interaction, and even—intervene in it.

Total scheduled: 34d of work * 3.14 to account for issues is 106d -- that’s already 5m of work!

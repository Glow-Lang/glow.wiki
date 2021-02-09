We want to integrate with existing software and hardware wallets to securely keep keys. (Future: or else provide a significantly better alternative).

A wallet is pointless if addresses are unintelligible gibberish that you can never be sure is quite right. Instead, we want to present identities in a human-intelligible way.

Scheduled:
- [ ] (2021-02) Design private vs public key rings schemas
- [ ] (2021-02) Add CLI to add/remove/edit/tag public key information(?)
- [ ] (2021-02)  Add CLI to add/remove/generate/list/edit private keys (stored as secret data, identified by public address and/or public key identifier). Use `clobber-file salt: #t` to update the JSON file.
- [ ] (2021-03) Identities as first-class UI-manipulatable objects. [5d]
  - There is a Rolodex, “contact set” of known identities.
  - Some identities we control: we have known private keys (or we trust some other device we control to have access to them).
  - Identities have hierarchical subidentities.
- [ ] (2021-03) All changes logged in a local monotonic journal. [3d]


Future: fully encrypt the private key file and:
- [ ] Encrypt individual entries, not just the whole key file
- [ ] Prompt user for password at start of interactions
- [ ] Integrate with gpg-agent and/or ssh-agent
- [ ] Support whatever linux desktop standards there are for wallets
- [ ] Support whatever macos desktop standards there are for wallets
- [ ] Support whatever windows desktop standards there are for wallets
- [ ] Support whatever android mobile standards there are for wallets
- [ ] Support whatever ios mobile standards there are for wallets
- [ ] Support QubesOS-style isolation
- [ ] Write an "app" for Ledger so we can safe manage transient keys
- [ ] Write an "app" for Trezor so we can safe manage transient keys
- [ ] Write more apps for smaller hardware wallets

Also Future:
- [ ] once we have a good story to encrypt the private key file, also encrypt the "public" database (the one with *less* sensitive data). NB: we already recommend users to use full-disk encryption.
- [ ] Once we support QubesOS, support a runtime reflection mechanism so that cross-zone copy/pastes may have to be validated TWICE: once to authorize their leaving their origin zone, ones to authorize their making way into the destination zone.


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

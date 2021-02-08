We need to add support for a wallet inside Glow:

- [ ] Design private vs public key rings schemas
- [ ] Add CLI to add/remove/edit/tag public key information(?)
- [ ] Add CLI to add/remove/generate/list/edit private keys (stored as secret data, identified by public address and/or public key identifier). Use `clobber-file salt: #t` to update the JSON file. In the future: encrypt it all, and/or encrypt its individual entries?

Future: fully encrypt the private key file and:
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

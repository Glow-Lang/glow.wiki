We need to add support for a wallet inside Glow:

- [ ] Design private vs public key rings schemas
- [ ] Add CLI to add/remove/edit/tag public key information(?)
- [ ] Add CLI to add/remove/generate/list/edit private keys (stored as secret data, identified by public address and/or public key identifier). Use `clobber-file salt: #t` to update the JSON file. In the future: encrypt it all, and/or its individual entries?

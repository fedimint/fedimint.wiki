This is the list of things we would like to change/fix but we can't without breaking backward compatilibility.

If we ever decide to make a backward compatilibyt breaking release, we would should use it to address all of these.

* Aleph Bft keychain message tag should use consensus hash of a tuple.
* Meta module does not return `Err` on redundant Consensus Items (note: can be fixed by introducing a different meta module)
* Mint Module derives aggregate pk from pk shares, which is very weird. We could simply evaluate DKG polynomial at zero and write it to config like lnv2.
* Add another secp key to the core consensus config to withdraw fees.
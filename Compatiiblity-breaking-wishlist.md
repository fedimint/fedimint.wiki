This is the list of things we would like to change/fix but we can't without breaking backward compatilibility.

If we ever decide to make a backward compatilibyt breaking release, we would should use it to address all of these.

* Consensus Brodcast round parameters code is a bit hacky to accomodate for a past bug. Furthermore, logic can be simplified since we upstreamed necessary change to Alph bft. Could be solved with coordinated shutdown between minor changes though.
* Meta module does not return `Err` on redundant Consensus Items (note: can be fixed by introducing a different meta module)
* Mint Module derives aggregate pk from pk shares, which is very weird. We could simply evaluate DKG polynomial at zero and write it to config like lnv2.
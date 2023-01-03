General Questions

- How to do UIs? OK with Sensei-style react app in the repo? Or ability to embed one?
  - https://github.com/fedimint/fedimint/issues/1144
  - https://github.com/fedimint/fedimint/pull/1155
- How should we build APIs? Websockets? HTTP? gRPC? 
  - New gateway RPC proposal https://github.com/fedimint/fedimint/pull/1143
- How to pass passwords into CLIs? https://github.com/fedimint/fedimint/issues/1176#issuecomment-1368017954
- What units should our CLIs use? https://github.com/fedimint/fedimint/issues/1177
- Which config should API urls go in https://github.com/fedimint/fedimint/pull/1142#issuecomment-1369182636
- Federation ID https://github.com/fedimint/fedimint/issues/754#issuecomment-1369896633

Lightning

- non-determinism issue in tests https://github.com/fedimint/fedimint/issues/222#issuecomment-1368065312
- Channel ids https://github.com/fedimint/fedimint/pull/1180
- Gateway CLI ecash ops https://github.com/fedimint/fedimint/issues/1178 
- Gateway as a module
- Increase outgoing contract timeouts https://github.com/fedimint/fedimint/pull/1182
- LN gateways christmas edition https://github.com/fedimint/fedimint/pull/1168
- Extend gateway RPC https://github.com/fedimint/fedimint/pull/1165
- Read gateway dir via utils https://github.com/fedimint/fedimint/pull/1166/files
- pubkey https://github.com/fedimint/fedimint/pull/1175

Modules

- FederationModuleConfigGen manipulates configs https://github.com/fedimint/fedimint/pull/1174
- Backup request type https://github.com/fedimint/fedimint/pull/1179

Database

- Read-only transactions https://github.com/fedimint/fedimint/pull/1161#pullrequestreview-1233301090

Other

- Change IFederationApi https://github.com/fedimint/fedimint/issues/1169
- actions-rs https://github.com/fedimint/fedimint/issues/1172
- Alternate block sources https://github.com/fedimint/fedimint/issues/1187
  - In combo with Sauron we wouldn't need bitcoind https://github.com/lightningd/plugins/tree/master/sauron
- New crate for derivable secrets https://github.com/fedimint/fedimint/pull/1173
- Encodable wrapper for Serializable types https://github.com/fedimint/fedimint/pull/1164
- Client state machine https://github.com/fedimint/fedimint/pull/880
- Guardian auth https://github.com/fedimint/fedimint/pull/1171

Deployment

- Static binaries https://github.com/fedimint/fedimint/issues/1008
- Justin's docker experiments


DKG

- Announce address https://github.com/fedimint/fedimint/issues/1188
- Logging https://github.com/fedimint/fedimint/issues/1176
- stderr https://github.com/fedimint/fedimint/pull/1185
- Create dir https://github.com/fedimint/fedimint/issues/1183
- It panics too much. This is OK for a CLI, but not for communicating with a UI


Conclusion

- What should we cover in-depth on Thursday?
- Any new ideas for the new year? How could we improve? Any goals?
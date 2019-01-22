Each transaction type has an encoded prefix, according to the [amino](https://github.com/tendermint/go-amino/blob/master/README.md) specification:

Some supported type prefixes are as follows:

```
+---------------------+---------------------------------+--------------+------------+--------+
|        Type         |              Name               |    Prefix    |   Length   |  Notes |
+---------------------+---------------------------------+--------------+------------+--------+
| PubKeyEd25519       |  tendermint/PubKeyEd25519       |  0x1624DE64  |  0x20      |        |
| PubKeySecp256k1     |  tendermint/PubKeySecp256k1     |  0xEB5AE987  |  0x21      |        |
| PrivKeyEd25519      |  tendermint/PrivKeyEd25519      |  0xA3288910  |  0x40      |        |
| PrivKeySecp256k1    |  tendermint/PrivKeySecp256k1    |  0xE1B0F79B  |  0x20      |        |
| SignatureEd25519    |  tendermint/SignatureEd25519    |  0x2031EA53  |  0x40      |        |
| SignatureSecp256k1  |  tendermint/SignatureSecp256k1  |  0x7FC4A495  |  variable  |        |
| MsgSend             |  cosmos-sdk/Send                |  0x2A2C87FA  |  variable  |        |
| MsgIssue            |  cosmos-sdk/Issue               |  0xC06ABAD6  |  variable  |        |
| Genesis             |  dex/Genesis                    |  0xDE082972  |  variable  |        |
| NewOrderMsg         |  dex/NewOrder                   |  0xCE6DC043  |  variable  |        |
| CancelOrderMsg      |  dex/CancelOrder                |  0x166E681B  |  variable  |        |
| NewOrderResponse    |  dex/NewOrderResponse           |  0xD0D4D2B5  |  variable  |        |
| Msg                 |  dex/ListMsg                    |  0xB41DE13F  |  variable  |        |
| TradingPair         |  dex/TradingPair                |  0x4F88DF56  |  variable  |        |
| OrderBookSnapshot   |  dex/OrderBookSnapshot          |  0x48C09C8E  |  variable  |        |
| ActiveOrders        |  dex/ActiveOrders               |  0xBB70A053  |  variable  |        |
| TradingGenesis      |  dex/TradingGenesis             |  0x471B6DA5  |  variable  |        |
| Msg                 |  tokens/IssueMsg                |  0x17EFAB80  |  variable  |        |
| Msg                 |  tokens/BurnMsg                 |  0x7ED2D2A0  |  variable  |        |
| FreezeMsg           |  tokens/FreezeMsg               |  0xE774B32D  |  variable  |        |
| UnfreezeMsg         |  tokens/UnfreezeMsg             |  0x6515FF0D  |  variable  |        |
| AppAccount          |  bnbchain/Account               |  0x4BDC4C27  |  variable  |        |
| Token               |  bnbchain/Token                 |  0x140364E6  |  variable  |        |
| StdTx               |  auth/StdTx                     |  0xF0625DEE  |  variable  |        |
+---------------------+---------------------------------+--------------+------------+--------+
```

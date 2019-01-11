## crypto

Generate privatekey, address, keystore and mnemonics:

```js
const keyStore = crypto.generateKeyStore(privateKey, password)

const privateKey = crypto.generatePrivateKey()

const address = crypto.getAddressFromPublicKey(publicKey)
// or
const address = crypto.getAddressFromPrivateKey(privateKey)

const mneonic = crypto.getMnemonicFromPrivateKey(privateKey)
crypto.generateMnemonic() // => 24 words
```

Recover private keys, addresses from keystore and mnemonics:

```js
const privateKey = crypto.getPrivateKeyFromKeyStore(keystore, password)

const privateKey = crypto.getPrivateKeyFromMnemonic(mnemonic)

const address = crypto.getAddressFromPrivateKey(privateKey)
```

## amino (js-amino)

[go-amino on GitHub](https://github.com/tendermint/go-amino)

Serialize an object to hex string compatible with go-amino:

```js
amino.marshalBinary(data)

amino.marshalBinaryBare(data)
```

## Ledger

The following code is an example of what you can do with the Ledger support:

```js
const sdk = require("@binance-chain/javascript-sdk")
const ledger = sdk.ledger

(async () => {

  // check environment (web, node)
  console.log("node?", await ledger.transports.node.isSupported()) // => true if node
  console.log("web?", await ledger.transports.u2f.isSupported()) // => true if web
  console.log("bluetooth?", await ledger.transports.wble.isSupported()) // => true if web
  
  // use the node transport
  const timeout = 5000
  const transport = await ledger.transports.node.create(timeout)
  const app = new ledger.app(transport)
  
  // do some things! (firmware app must be open now)

  // get version
  try {
    const version = await app.getVersion()
    console.log("version", version)
  } catch ({ message, statusCode }) {
    console.error("version error", message, statusCode)
  }

  // we can provide the hd path (app checks first two parts are same as below)
  const hdPath = [44, 714, 0, 0, 0]

  // get public key
  let pk
  try {
    pk = (await app.publicKeySecp256k1(hdPath)).pk
    console.log("public key", pk)
  } catch ({ message, statusCode }) {
    console.error("pk error", message, statusCode)
  }

  // get address from pubkey
  const address = sdk.crypto.getAddressFromPublicKey(pk)
  console.log("address", address)

  // txMsg can be a string, as it is passed to Buffer.from(txMsg) - default encoding is `utf8`
  const txMsg = `{"account_number":1,"chain_id":"bnbchain","data":null,"memo":"memo","msgs":["msg"],"sequence":1,"source":1}`

  // sign a tx
  try {
    const signature = (await app.signSecp256k1(txMsg, hdPath)).signature
    console.log("signature", signature)
  } catch ({ message, statusCode }) {
    console.error("sign error", message, statusCode)
  }

})()
```

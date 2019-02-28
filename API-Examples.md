## client

### Example of a wallet-to-wallet transfer

```js
const BnbApiClient = require('@binance-chain/javascript-sdk');
const axios = require('axios');

const asset = 'BNB'; // asset string
const amount = 1.123; // amount float
const addressTo = 'tbnb1hgm0p7khfk85zpz5v0j8wnej3a90w709zzlffd'; // addressTo string
const addressFrom = BnbApiClient.crypto.getAddressFromPrivateKey(privKey); // addressFrom string
const message = 'A note to you'; // memo string
const api = 'https://testnet-dex.binance.org/'; /// api string

let privKey = 'DEADBEEF'; // privkey hexstring (keep this safe)

const bnbClient = new BnbApiClient(api);
const httpClient = axios.create({ baseURL: api });
const sequenceURL = `${api}api/v1/account/${addressFrom}/sequence`;

httpClient
.get(sequenceURL)
.then((response) => {
  const sequence = response.data.sequence || 0;
  bnbClient.setPrivateKey(privKey);
  bnbClient.initChain()
  .then((res) => {
    bnbClient.transfer(addressFrom, addressTo, amount, asset, message, sequence)
    .then((result) => {
      console.log(result);
      if (result.status === 200) {
        console.log('success', result.result[0].hash);
      } else {
        console.error('error', result);
      }
    })
    .catch((err) => {
      console.error('error', err);
    });
  })
  .catch((error) => {
    console.error('error', error);
  });
})
.catch((error) => {
  console.log(error);
});
```

## crypto

Generate privatekey, address, keystore and mnemonics:

```js
// keystore
const keyStore = crypto.generateKeyStore(privateKey, password)

// generate key entropy
const privateKey = crypto.generatePrivateKey()

// addresses
const address = crypto.getAddressFromPublicKey(publicKey)
// or
const address = crypto.getAddressFromPrivateKey(privateKey)

// mnemonic
const mnemonic = crypto.generateMnemonic() // => 24 words
console.log('valid mnemonic?', crypto.validateMnemonic(mnemonic))
```

Recover private keys, addresses from keystore and mnemonics:

```js
// recover from keystore
const privateKey = crypto.getPrivateKeyFromKeyStore(keystore, password)

// recover from mnemonic
const privateKey = crypto.getPrivateKeyFromMnemonic(mnemonic)

// get an address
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
    pk = (await app.getPublicKey(hdPath)).pk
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
    const signature = (await app.sign(txMsg, hdPath)).signature
    console.log("signature", signature)
  } catch ({ message, statusCode }) {
    console.error("sign error", message, statusCode)
  }

})()
```

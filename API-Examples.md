## crypto

Generate privatekey, address, keystore and mnemonics:

```js
const privateKey = crypto.generatePrivateKey()

const address = crypto.getAddressFromPrivateKey(privateKey)

const keyStore = crypto.generateKeyStore(privateKey, password)

const mneonic = crypto.getMnemonicFromPrivateKey(privateKey)
crypto.generateMnemonic() //24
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

## transactions

Every tx has a specified type and encode prefix:

Some supported type prefixes are as follows:

  | type           | name        | prefix   |
  | :------------- | :---------- | :------- |
  | MsgSend        | transfer    | 2A2C87FA |
  | NewOrderMsg    | placeOrder  | CE6DC043 |
  | CancelOrderMsg | cancelOrder | 166E681B |

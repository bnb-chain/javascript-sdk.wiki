Each transaction type has an encoded prefix, according to the [amino](https://github.com/tendermint/go-amino/blob/master/README.md) specification:

Some supported type prefixes are as follows:

  | type           | name        | prefix   |
  | :------------- | :---------- | :------- |
  | MsgSend        | transfer    | 2A2C87FA |
  | NewOrderMsg    | placeOrder  | CE6DC043 |
  | CancelOrderMsg | cancelOrder | 166E681B |

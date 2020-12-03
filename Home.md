### Developers guide

Hyperchains has designed in mind that any developer could supply his own connector implementation to the particular blockchain.

There is a set of callbacks that the developer should implement to satisfy the Hyperchains API (see description of steps and specs below). After implementation has done please be sure that the next acceptance procedure is passed (please note that there is conditional branch which divides validators and user roles):  

##### Connector SUITE
 
<p align="center">
  <img src="https://github.com/aeternity/aeconnector/blob/main/doc/src/ConnectorSUITE.png">
  <br>
    <em>Connector acceptance flow</em>
  <br>
    <em>(white steps describe optional callbacks)</em>

##### Connector API

###### Initiate connection to the blockchain network:
```
-callback connect(map(), function()) -> {ok, pid()} | {error, term()}.
```

###### Perform dry run (there is a place to perform a check before starting: account existence, available balance, etc.):

```
-callback dry_send_tx(binary(), binary()) -> boolean()
```

######  Send commitment transaction:

```
-callback send_tx(binary(), binary()) -> ok | {error, term()}.
```

###### Request the best (top) block:

```
-callback get_top_block() -> {ok, binary()} | {error, term()}.
```

###### Request block data by hash:

```
callback get_block_by_hash(binary()) -> {ok, block()} | {error, term()}.
```
  
###### Push scheduled commitment transaction into queue (optional):

```
-callback push_tx(item()) -> ok.
```

###### Pop scheduled commitment transaction from queue (optional):

```
-callback pop_tx() -> {ok, item()} | {error, term()}.
```

###### Terminate connection to the blockchain network:

```
-callback disconnect() -> ok.
```

##### Tooling API

###### Create transaction record:

```
-spec aeconnector_tx:tx(Account::binary(), Payload::binary()) -> tx().
```

###### Create block entry:

```
-spec aeconnector_block:block(Height::non_neg_integer(), Hash::binary(), PrevHash::binary(), Txs::[tx()]) -> block().
```

###### Create scheduled commitment item:

```
-spec aeconnector_schedule:item(binary(), float(), float(), binary()) -> item().
```

Also, you can check the currently existed examples from our [catalogue](https://github.com/aeternity/aeconnector/tree/main/src/catalogue)
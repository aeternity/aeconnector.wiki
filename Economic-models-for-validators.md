Hypechains introduced a new economic model for validators. The idea is that instead of spending electricity you have to land payloaded transactions on a chain and to pay a _fee_ as miners reward.

So the economic incentive is to support the smallest amount of _fee_ as **possible** and to make sure that your transaction will be **included** in the block that would allow you to declare yourself as **eligible** delegate and to increase the chance to take delegate's **reward**.

##### There are 3 economic models which allow you to gain passive income from your validators activities (please note that all values listed below have sample meaning):

###### Cycled sender (default mode)

This model assumes that you perform cycled payment activities on your wallet. 

Let's assume you have the sender address which is the same as the recipient:

```
"tb1q9dqgds2getn6yt78rdqmt0qyndwyu2xkyc9d3d" -> "tb1q9dqgds2getn6yt78rdqmt0qyndwyu2xkyc9d3d"
``` 

Estimated fee (BTC):

```
0.00016
```

Amount (BTC):

```
0.009
```

You will get the next amount (where the charged fee of _0.00016_ BTC will be the price of the commitment):

```
0.00884
```

###### Regular sender

This model assumes that you perform regular payments on the blockchain (salary obligations, scheduled deposits, etc.):

Let's assume that you have to perform 2 regular payments scheduled to the particular calendar date:

```
tb1qdaluhxgy9vqd0zjwa8chlwdfn78dfc0shsgtyq 0.001 BTC (Few bucks for Radek to help him survive in Munich)
```
 
```
tb1qya6tntgs9gygacfvcx5fkyzf8vu7j6g5yf4e6x 0.0001 BTC (Ticket for Grzegorz to visit raccoons in a zoo)
```

Then we have to schedule it via our push/pop API listed into [developers guide](https://github.com/aeternity/aeconnector/wiki):

```
Radek = <<"tb1qdaluhxgy9vqd0zjwa8chlwdfn78dfc0shsgtyq">>,
Item1 = aeconnector_schedule:item(Radek, 0.001, 0.009, <<"Few bucks for Radek to help him survive in Munich">>),

Grzegorz = <<"tb1qya6tntgs9gygacfvcx5fkyzf8vu7j6g5yf4e6x">>,
Item2 = aeconnector_schedule:item(Grzegorz, 0.0001, 0.009, <<"Ticket for Grzegorz to visit raccoons in a zoo">>),

[ok = aeconnector:push_tx(aeconnector_btc_full_node, I) || I <- [Item1, Item2]].
```

You will perform your regular activity and will take the chance to gain income from validator commitments (they will be scheduled and executed sequentially when your blocks generated).

###### Payment gateway
   
This model assumes that you have achieved an agreement with interested parties to accept their payments as a gateway and to place it as commitments.

There is a short example related to the Bitcoin blockchain ([scripts wiki](https://en.bitcoin.it/wiki/Script)) 


Let's assume that you have the next flow:

```
"tb1qdaluhxgy9vqd0zjwa8chlwdfn78dfc0shsgtyq" -> "tb1q9dqgds2getn6yt78rdqmt0qyndwyu2xkyc9d3d" -> "tb1qya6tntgs9gygacfvcx5fkyzf8vu7j6g5yf4e6x"
```

Where the first address on a chain is the sender, the last one is the recipient and validator wallet as an intermediary between.
 
Essentially the transaction is defined and then hashed and that hash is encrypted with the private key of the transaction creator (sender) - that becomes a signature of the transaction - and is used by all the nodes in the network to validate the transaction, and ensure that corresponding public key is the one used as the beneficiary of the output referenced in the transaction inputs.

And we can apply bounties for the interested gateway senders based on potential validator rewards (the size of recipient bounties should be calculated based on your economy incentives and gained rewards)  

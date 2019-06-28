Models of transactions and other data transfer objects for work with Waves Services, also it is release signing data with private key

## Transactions
* AliasTransaction – creates short readable alias for address
* BurnTransaction – irreversible deletes amount of some asset. It's impossible to burn WAVES with the burn transaction.
* DataTransaction – stores data in account data storage of the blockchain
* ExchangeTransaction – Will available later! Matches a sell and buy orders
* InvokeScriptTransaction – invokes functions of the dApp script
* IssueTransaction – add a new asset in blockchain
* LeaseCancelTransaction – cancel leasing transaction
* LeaseTransaction – leases amount of Waves to node operator
* MassTransferTransaction – sends a lot of transactions of asset for recipients set
* ReissueTransaction – used to give the ability to reissue more tokens of an asset
* SetAssetScriptTransaction – set script to account
* SetScriptTransaction – set script to account
* SponsorshipTransaction – moves Waves-fees for selected asset for all transfer transactions to your account
* TransferTransaction – sends amount of asset on address

## Matcher Requests
* CreateOrderRequest – create a order to DEX-matcher, decentralized exchange of Waves
* CancelOrderRequest – cancel the order in DEX-matcher

All response by requests in success returns init transaction with common parameters.

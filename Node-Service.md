The main service to work with Waves blockchain. This service works with Waves nodes. To get an intuition about how a node works and what is it you can read [the documentation](https://docs.wavesplatform.com). A long story short, miners deploy their nodes, they process requests, store all the data about the network, transactions, and validate incoming transactions against network rules, confirm or reject them.

For users, it looks like a normal Internet service on the client-server principle. Each node is a synchronized, full or partial copy of a chain of blocks.

The full list of node methods is available at [Public Nodes Swagger](https://nodes.wavesnodes.com/api-docs/index.html) and [Testnet Public Nodes Swagger](https://pool.testnet.wavesnodes.com/api-docs/index.html#/assets)

The source code of the Node Service is available [here](https://github.com/wavesplatform/WavesSDK-android/blob/master/wavesplatform/src/main/java/com/wavesplatform/sdk/net/service/NodeService.kt)

## Methods list:
* addressesBalance()
```kotlin
    /**
     * Accounts' Waves balance
     * @param address Address
     */
    @GET("addresses/balance/{address}")
    fun addressesBalance(@Path("address") address: String?): Observable<WavesBalanceResponse>
```

* scriptInfo()
```kotlin
    /**
     * Accounts' script
     * @param address Address
     */
    @GET("addresses/scriptInfo/{address}")
    fun scriptInfo(@Path("address") address: String): Observable<ScriptInfoResponse>
```

* assetsBalance()
```kotlin
    /**
     * Accounts' balances for all assets by address
     * @param address Address
     */
    @GET("assets/balance/{address}")
    fun assetsBalance(@Path("address") address: String?): Observable<AssetBalancesResponse>
```

* assetsBalance()
```kotlin
    /**
     * Accounts' assetId balance by address
     * @param address Address
     * @param assetId AssetId
     */
    @GET("assets/balance/{address}/{assetId}")
    fun assetsBalance(
            @Path("address") address: String?,
            @Path("assetId") assetId: String?
    ): Observable<AddressAssetBalanceResponse>
```

* assetDetails()
```kotlin
    /**
     * Provides detailed information about given asset
     * @param assetId Asset Id
     */
    @GET("/assets/details/{assetId}")
    fun assetDetails(@Path("assetId") assetId: String): Observable<AssetsDetailsResponse>
```

* transactionsAddress()
```kotlin
    /**
     * Get list of transactions where specified address has been involved
     * @param address Address
     * @param limit Number of transactions to be returned. Max is last 1000.
     */
    @GET("transactions/address/{address}/limit/{limit}")
    fun transactionsAddress(@Path("address") address: String?,
                            @Path("limit") limit: Int): Observable<List<List<HistoryTransactionResponse>>>
```

* blockHeight()
```kotlin
    /**
     * Get current Waves blockchain height
     */
    @GET("blocks/height")
    fun blockHeight(): Observable<HeightResponse>
```
* leasingActive()
```kotlin
    /**
     * Active leasing transactions of an account
     * @param address Address
     */
    @GET("leasing/active/{address}")
    fun leasingActive(@Path("address") address: String?): Observable<List<HistoryTransactionResponse>>
```

* utilsTime()
```kotlin
    /**
     * Current node timestamp (UTC)
     */
    @GET("/utils/time")
    fun utilsTime(): Observable<UtilsTimeResponse>
```

* transactionsBroadcast() – IssueTransaction
```kotlin
    /**
     * Broadcast IssueTransaction (typeId = 3)
     * @param transaction IssueTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: IssueTransaction): Observable<IssueTransactionResponse>
```
* transactionsBroadcast() – TransferTransaction
```kotlin
    /**
     * Broadcast TransferTransaction (typeId = 4)
     * @param transaction TransferTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: TransferTransaction): Observable<TransferTransactionResponse>
```
* transactionsBroadcast() – ReissueTransaction
```kotlin
    /**
     * Broadcast ReissueTransaction (typeId = 5)
     * @param transaction ReissueTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: ReissueTransaction): Observable<ReissueTransactionResponse>
```
* transactionsBroadcast() - BurnTransaction
```kotlin
   /**
     * Broadcast BurnTransaction (typeId = 6)
     * @param transaction BurnTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: BurnTransaction): Observable<BurnTransactionResponse>
```
* transactionsBroadcast() - ExchangeTransaction
```kotlin
    /**
     * Broadcast ExchangeTransaction (typeId = 7)
     * @param transaction ExchangeTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: ExchangeTransaction): Observable<ExchangeTransactionResponse>
```
* transactionsBroadcast() - CreateLeasingTransaction
```kotlin
    /**
     * Broadcast LeaseTransaction (typeId = 8)
     * @param transaction LeaseTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: LeaseTransaction): Observable<LeaseTransactionResponse>
```
* transactionsBroadcast() - LeaseCancelTransaction
```kotlin
   /**
     * Broadcast LeaseCancelTransaction (typeId = 9)
     * @param transaction LeaseCancelTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: LeaseCancelTransaction): Observable<LeaseCancelTransactionResponse>
```
* transactionsBroadcast() - AliasTransaction
```kotlin
   /**
     * Create AliasTransaction. Alias - short name for address  (typeId = 10)
     * @param transaction AliasTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: AliasTransaction): Observable<AliasTransactionResponse>
```
* transactionsBroadcast() - MassTransferTransaction
```kotlin
    /**
     * Broadcast MassTransferTransaction (typeId = 11)
     * @param transaction MassTransferTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: MassTransferTransaction): Observable<MassTransferTransactionResponse>
```
* transactionsBroadcast() - DataTransaction
```kotlin
    /**
     * Broadcast DataTransaction (typeId = 12)
     * @param transaction DataTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: DataTransaction): Observable<DataTransactionResponse>
```
* transactionsBroadcast() - SetScriptTransaction
```kotlin
    /**
     * Broadcast SetScriptTransaction, also called account-script  (typeId = 13)
     * @param transaction SetScriptTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: SetScriptTransaction): Observable<SetScriptTransactionResponse>
```
* transactionsBroadcast() - SponsorshipTransaction
```kotlin
   /**
     * Broadcast SponsorshipTransaction  (typeId = 14)
     * @param transaction SponsorshipTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: SponsorshipTransaction): Observable<SponsorshipTransactionResponse>
```
* transactionsBroadcast() - SetAssetScriptTransaction
```kotlin
    /**
     * Broadcast SetAssetScriptTransaction (typeId = 15)
     * @param transaction SetAssetScriptTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: SetAssetScriptTransaction): Observable<SetAssetScriptTransactionResponse>
```
* transactionsBroadcast() - InvokeScriptTransaction
```kotlin
    /**
     * Broadcast InvokeScriptTransaction (typeId = 16)
     * @param transaction InvokeScriptTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: InvokeScriptTransaction): Observable<InvokeScriptTransactionResponse>
```
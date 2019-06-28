The main service for working with Waves blockchain. Miners deploy their nodes. They process requests, store all information about the network, transactions, and check new transactions with network rules, confirm or reject tries to mate a transaction in a new block. The network rewards miners for this with network tokens.

For users, it looks like a normal Internet service on client-server principle. Each node is a synchronized, full or partial copy of a chain of blocks. Cloud infrastructure distribute requests from users.

The full list of node methods is available at [Node Service Swagger](https://nodes.wavesnodes.com/api-docs/index.html)

## Methods list:
* wavesBalance()
```java
    /**
     * Account's Waves balance
     * @param address Address
     */
    @GET("addresses/balance/{address}")
    fun wavesBalance(@Path("address") address: String?): Observable<WavesBalanceResponse>
```

* scriptInfo()
```java
    /**
     * Account's script
     * @param address Address
     */
    @GET("addresses/scriptInfo/{address}")
    fun scriptInfo(@Path("address") address: String): Observable<ScriptInfoResponse>
```

* assetsBalance()
```java
    /**
     * Account's balances for all assets by address
     * @param address Address
     */
    @GET("assets/balance/{address}")
    fun assetsBalance(@Path("address") address: String?): Observable<AssetBalancesResponse>
```

* addressBalance(address: String?, assetId: String?): AddressAssetBalanceResponse
```java
    /**
     * Account's assetId balance by address
     * @param address Address
     * @param assetId AssetId
     */
    @GET("assets/balance/{address}/{assetId}")
    fun addressBalance(
            @Path("address") address: String?,
            @Path("assetId") assetId: String?
    ): Observable<AddressAssetBalanceResponse>
```

* assetDetails(assetId: String): AssetsDetailsResponse
```java
    /**
     * Provides detailed information about given asset
     * @param assetId Asset Id
     */
    @GET("/assets/details/{assetId}")
    fun assetDetails(@Path("assetId") assetId: String): Observable<AssetsDetailsResponse>
```

* transactionsAddress(address: String?, limit: Int): List<List<HistoryTransactionResponse>>
```java
    /**
     * Get list of transactions where specified address has been involved
     * @param address Address
     * @param limit Number of transactions to be returned. Max is last 1000.
     */
    @GET("transactions/address/{address}/limit/{limit}")
    fun transactionsAddress(@Path("address") address: String?,
                            @Path("limit") limit: Int): Observable<List<List<HistoryTransactionResponse>>>
```

* blockHeight(): HeightResponse
```java
    /**
     * Get current Waves block-chain height
     */
    @GET("blocks/height")
    fun blockHeight(): Observable<HeightResponse>
```
* leasingActive(address: String?): List<HistoryTransactionResponse>
```java
    /**
     * Active leasing transactions of account
     * @param address Address
     */
    @GET("leasing/active/{address}")
    fun leasingActive(@Path("address") address: String?): Observable<List<HistoryTransactionResponse>>
```

* utilsTime(): UtilsTimeResponse
```java
    /**
     * Current Node time (UTC)
     */
    @GET("/utils/time")
    fun utilsTime(): Observable<UtilsTimeResponse>
```

* transactionsBroadcast(transaction: IssueTransaction): IssueTransactionResponse
* transactionsBroadcast(transaction: TransferTransaction): TransferTransactionResponse
* transactionsBroadcast(transaction: ReissueTransaction): ReissueTransactionResponse
* transactionsBroadcast(transaction: BurnTransaction): BurnTransactionResponse
* transactionsBroadcast(transaction: ExchangeTransaction): ExchangeTransactionResponse
* transactionsBroadcast(transaction: CreateLeasingTransaction): CreateLeasingTransactionResponse
* transactionsBroadcast(transaction: CancelLeasingTransaction): CancelLeasingTransactionResponse
* transactionsBroadcast(transaction: AliasTransaction): AliasTransactionResponse
* transactionsBroadcast(transaction: MassTransferTransaction): MassTransferTransactionResponse
* transactionsBroadcast(transaction: DataTransaction): DataTransactionResponse
* transactionsBroadcast(transaction: ScriptTransaction): ScriptTransactionResponse
* transactionsBroadcast(transaction: SponsorshipTransaction): SponsorshipTransactionResponse
* transactionsBroadcast(transaction: SetAssetScriptTransaction): SetAssetScriptTransaction
* transactionsBroadcast(transaction: ScriptInvocationTransaction): ScriptInvocationTransactionResponse

## Interface:
```java
/**
 * Service for working with nodes.
 * For more information: [Nodes Swagger]({https://nodes.wavesnodes.com/api-docs/index.html#!/assets/balances)
 * Any transactions you can check at [Waves Explorer]({https://wavesexplorer.com/)
 */
interface NodeService {

    /**
     * Account's Waves balance
     * @param address Address
     */
    @GET("addresses/balance/{address}")
    fun wavesBalance(@Path("address") address: String?): Observable<WavesBalanceResponse>

    /**
     * Account's script
     * @param address Address
     */
    @GET("addresses/scriptInfo/{address}")
    fun scriptInfo(@Path("address") address: String): Observable<ScriptInfoResponse>

    /**
     * Account's balances for all assets by address
     * @param address Address
     */
    @GET("assets/balance/{address}")
    fun assetsBalance(@Path("address") address: String?): Observable<AssetBalancesResponse>

    /**
     * Account's assetId balance by address
     * @param address Address
     * @param assetId AssetId
     */
    @GET("assets/balance/{address}/{assetId}")
    fun addressBalance(
            @Path("address") address: String?,
            @Path("assetId") assetId: String?
    ): Observable<AddressAssetBalanceResponse>

    /**
     * Provides detailed information about given asset
     * @param assetId Asset Id
     */
    @GET("/assets/details/{assetId}")
    fun assetDetails(@Path("assetId") assetId: String): Observable<AssetsDetailsResponse>

    /**
     * Get list of transactions where specified address has been involved
     * @param address Address
     * @param limit Number of transactions to be returned. Max is last 1000.
     */
    @GET("transactions/address/{address}/limit/{limit}")
    fun transactionsAddress(@Path("address") address: String?,
                            @Path("limit") limit: Int): Observable<List<List<HistoryTransactionResponse>>>
    /**
     * Get current Waves block-chain height
     */
    @GET("blocks/height")
    fun blockHeight(): Observable<HeightResponse>

    /**
     * Active leasing transactions of account
     * @param address Address
     */
    @GET("leasing/active/{address}")
    fun leasingActive(@Path("address") address: String?): Observable<List<HistoryTransactionResponse>>

    /**
     * Current Node time (UTC)
     */
    @GET("/utils/time")
    fun utilsTime(): Observable<UtilsTimeResponse>


    // Broadcast transactions //////////////////////////////////////

    /**
     * Broadcast issue-transaction (typeId = 3)
     * @param transaction IssueTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: IssueTransaction): Observable<IssueTransactionResponse>

    /**
     * Broadcast transfer-transaction (typeId = 4)
     * @param transaction TransferTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: TransferTransaction): Observable<TransferTransactionResponse>

    /**
     * Broadcast reissue-transaction (typeId = 5)
     * @param transaction ReissueTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: ReissueTransaction): Observable<ReissueTransactionResponse>

    /**
     * Broadcast burn-transaction (typeId = 6)
     * @param transaction BurnTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: BurnTransaction): Observable<BurnTransactionResponse>

    /**
     * Broadcast exchange-transaction (typeId = 7)
     * @param transaction ExchangeTransaction with signature by privateKey
     *//*
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: ExchangeTransaction): Observable<ExchangeTransactionResponse>*/

    /**
     * Broadcast lease-transaction (typeId = 8)
     * @param transaction LeaseTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: LeaseTransaction): Observable<LeaseTransactionResponse>

    /**
     * Broadcast lease-cancel-transaction (typeId = 9)
     * @param transaction LeaseCancelTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: LeaseCancelTransaction): Observable<LeaseCancelTransactionResponse>

    /**
     * Create alias-transaction. Alias - short name for address  (typeId = 10)
     * @param transaction AliasTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: AliasTransaction): Observable<AliasTransactionResponse>

    /**
     * Broadcast mass-transfer-transaction (typeId = 11)
     * @param transaction MassTransferTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: MassTransferTransaction): Observable<MassTransferTransactionResponse>

    /**
     * Broadcast data-transaction (typeId = 12)
     * @param transaction DataTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: DataTransaction): Observable<DataTransactionResponse>

    /**
     * Broadcast set-script-transaction, also called address-script  (typeId = 13)
     * @param transaction SetScriptTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: SetScriptTransaction): Observable<SetScriptTransactionResponse>

    /**
     * Broadcast sponsorship-transaction  (typeId = 14)
     * @param transaction SponsorshipTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: SponsorshipTransaction): Observable<SponsorshipTransactionResponse>

    /**
     * Broadcast set-asset-script-transaction (typeId = 15)
     * @param transaction SetAssetScriptTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: SetAssetScriptTransaction): Observable<SetAssetScriptTransactionResponse>

    /**
     * Broadcast invoke-script-transaction (typeId = 16)
     * @param transaction InvokeScriptTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: InvokeScriptTransaction): Observable<InvokeScriptTransactionResponse>

}
```
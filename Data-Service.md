is a special Waves service for simple and convenient way to get data from Waves blockchain.

The full list of the Data service methods is available at [Data Service Swagger](https://api.wavesplatform.com/v0/docs/#/)

## Methods list:
* alias(alias: String?): AliasDataResponse
* aliases(address: String?): AliasesResponse
* assets(ids: List<String?>): AssetsInfoResponse
* pairs(amountAsset: String?, priceAsset: String?): PairResponse
* transactionsExchange(amountAsset: String?, priceAsset: String?, limit: Int): LastTradesResponse
* candles(amountAsset: String?, priceAsset: String?, interval: String, timeStart: Long, timeEnd: Long): CandlesResponse
## Interface:
```java
/**
 * The goal of this service is to provide a simple
 * and convenient way to get data from Waves blockchain.
 * For more information: [WavesSdk API Swagger]({https://api.wavesplatform.com/v0/docs/)
 */
interface DataService {

    /**
     * Get address for alias
     */
    @GET("v0/aliases/{alias}")
    fun alias(@Path("alias") alias: String?): Observable<AliasDataResponse>

    /**
     * Get a list of aliases for a given address
     */
    @GET("v0/aliases")
    fun aliases(@Query("address") address: String?): Observable<AliasesResponse>

    /**
     * Get asset info by asset ID
     */
    @GET("v0/assets")
    fun assets(@Query("ids") ids: List<String?>): Observable<AssetsInfoResponse>

    /**
     * Get pair info by amount and price assets
     */
    @GET("v0/pairs/{amountAsset}/{priceAsset}")
    fun pairs(@Path("amountAsset") amountAsset: String?,
              @Path("priceAsset") priceAsset: String?): Observable<PairResponse>

    /**
     * Get a list of exchange transactions by applying filters
     */
    @GET("v0/transactions/exchange")
    fun transactionsExchange(
            @Query("amountAsset") amountAsset: String?,
            @Query("priceAsset") priceAsset: String?,
            @Query("limit") limit: Int
    ): Observable<LastTradesResponse>

    /**
     * Get candles by amount and price assets. Maximum amount of candles in response – 1440.
     */
    @GET("candles/{amountAsset}/{priceAsset}")
    fun candles(
            @Path("amountAsset") amountAsset: String?,
            @Path("priceAsset") priceAsset: String?,
            @Query("interval") interval: String,
            @Query("timeStart") timeStart: Long,
            @Query("timeEnd") timeEnd: Long
    ): Observable<CandlesResponse>
}
```
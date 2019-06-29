Models of transactions and other data transfer objects for work with Waves Services, also it is release signing data with private key

## Transactions
* AliasTransaction – creates short readable alias for address
```kotlin
class AliasTransaction(
        /**
         * Alias, short name for address in Waves blockchain.
         * Alias bytes must be in [4;30]
         * Alphabet: -.0123456789@_abcdefghijklmnopqrstuvwxyz
         */
        @SerializedName("alias") var alias: String = "")
    : BaseTransaction(CREATE_ALIAS)
    //...
}
```
* BurnTransaction – irreversible deletes amount of some asset. It's impossible to burn WAVES with the burn transaction.
```kotlin
class BurnTransaction(
        /**
         * Id of burnable asset in Waves blockchain, different for main and test net
         */
        @SerializedName("assetId") val assetId: String,
        /**
         * Amount of asset to burn in satoshi
         */
        @SerializedName("quantity") var quantity: Long) : BaseTransaction(BURN) {
    // ...
}
```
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

All response by requests in success returns init transaction with common parameters.
```scala
    /**
     * ID of the transaction type. Correct values in [1; 16] @see[BaseTransaction.Companion]
     */
    @SerializedName("type") val type: Int) {

    /**
     * Account public key of the sender in Base58
     */
    @SerializedName("senderPublicKey")
    var senderPublicKey: String = ""

    /**
     * Unix time of sending of transaction to blockchain, must be in current time +/- half of hour
     */
    @SerializedName("timestamp")
    var timestamp: Long = 0L

    /**
     * A transaction fee is a fee that an account owner pays to send a transaction.
     * Transaction fee in WAVELET
     */
    @SerializedName("fee")
    var fee: Long = 0L

    /**
     * Version number of the data structure of the transaction.
     * The value has to be equal to [WavesConstants.VERSION]
     */
    @SerializedName("version")
    var version: Int = WavesConstants.VERSION

    /**
     * Signatures v2 string set.
     * A transaction signature is a digital signature
     * with which the sender confirms the ownership of the outgoing transaction.
     * If the array is empty, then S= 3. If the array is not empty,
     * then S = 3 + 2 × N + (P1 + P2 + ... + Pn), where N is the number of proofs in the array,
     * Pn is the size on N-th proof in bytes.
     * The maximum number of proofs in the array is 8. The maximum size of each proof is 64 bytes
     */
    @SerializedName("proofs")
    val proofs: MutableList<String> = mutableListOf()

    /**
     * Signature v1. See also [proofs]
     */
    @SerializedName("signature")
    var signature: String? = null

    /**
     * Determines the network where the transaction will be published to.
     * [WavesCrypto.TEST_NET_CHAIN_ID] for test network,
     * [WavesCrypto.MAIN_NET_CHAIN_ID] for main network
     */
    @SerializedName("chainId")
    var chainId: Byte = WavesSdk.getEnvironment().scheme

    /**
     * @return bytes to sign of the transaction
     */
    abstract fun toBytes(): ByteArray

    /**
     * Sign the transaction with seed-phrase with current time if null
     * and [WavesConstants.WAVES_MIN_FEE] if it equals 0
     * @param seed Seed-phrase
     */
    open fun sign(seed: String): String {
        if (senderPublicKey == "") {
            senderPublicKey = WavesCrypto.publicKey(seed)
        }
        if (timestamp == 0L) {
            timestamp = WavesSdk.getEnvironment().getTime()
        }
        if (fee == 0L) {
            fee = WavesConstants.WAVES_MIN_FEE
        }
        proofs.clear()
        val signature = getSignedStringWithSeed(seed)
        proofs.add(signature)
        return signature
    }
```

## Matcher Requests
* CreateOrderRequest – create a order to DEX-matcher, decentralized exchange of Waves
* CancelOrderRequest – cancel the order in DEX-matcher



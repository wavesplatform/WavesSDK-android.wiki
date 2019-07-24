Models of transactions and other data transfer objects to work with Waves Services, also it is made to sign data with using a private key. It contains transactions and matcher requests

Code of requests and responses are available [here](https://github.com/wavesplatform/WavesSDK-android/tree/master/wavesplatform/src/main/java/com/wavesplatform/sdk/model)

# Transactions

All the data which you can send to the blockchain using transactions should be signed by the senders' private key. Transactions are validated by a node for the correctness of data, fees and signature. Only if checks are passed transaction will be written in the block by miners.

Find the full list of methods to interact with Waves NODE [here](https://github.com/wavesplatform/WavesSDK-android/wiki/Node-Service)

In total there are 16 transactions on the Waves platform, but in this implemetnation, you can find 15 - there is no exchange transaction. It will be available soon. Also, there is no `genesis` transaction - it is the first transaction in the blockchain and, we didn't implement `payment` transaction, because it is deprecated.

```kotlin
        const val GENESIS = 1 // Not working and using
        const val PAYMENT = 2 // Not working and using
        const val ISSUE = 3
        const val TRANSFER = 4
        const val REISSUE = 5
        const val BURN = 6
        const val EXCHANGE = 7
        const val CREATE_LEASING = 8
        const val CANCEL_LEASING = 9
        const val CREATE_ALIAS = 10
        const val MASS_TRANSFER = 11
        const val DATA = 12
        const val ADDRESS_SCRIPT = 13
        const val SPONSORSHIP = 14
        const val ASSET_SCRIPT = 15
        const val SCRIPT_INVOCATION = 16
```
### Common transaction parameters
```kotlin
    /**
     * ID of the transaction type. Correct values in [1; 16] @see[BaseTransaction.Companion]
     */
    @SerializedName("type") val type: Int) {

    /**
     * Base58 encoded senders' public key
     */
    @SerializedName("senderPublicKey")
    var senderPublicKey: String = ""

    /**
     * Unix time of the transaction, must be in current time +/- half of an hour
     */
    @SerializedName("timestamp")
    var timestamp: Long = 0L

    /**
     * A transaction fee is a fee that a sender account pays for the transaction
     * Transaction fee (note that fees are in WAVELET)
     * [Wiki about Fee](https://docs.wavesplatform.com/en/blockchain/transaction-fee.html)
     */
    @SerializedName("fee")
    var fee: Long = 0L

    /**
     * Version number of the data structure of the transaction.
     * The value has to be equal to 1, 2 or 3
     */
    @SerializedName("version")
    var version: Int = WavesConstants.VERSION

    /**
     * Signatures v2 string set.
     * A transaction signature is a digital signature
     * with which the sender confirms the ownership of the outgoing transaction.
     * If the array is empty, then S = 3. If the array is not empty,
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
     * T or 84 in bytes for test network,
     * W or 87 in for main network
     */
    @SerializedName("chainId")
    var chainId: Byte = WavesSdk.getEnvironment().scheme

    /**
     * @return bytes of the transaction to sign
     */
    abstract fun toBytes(): ByteArray

    /**
     * Sign the transaction with seed phrase with current timestamp (if null)
     * and [WavesConstants.WAVES_MIN_FEE] if it equals 0
     * @param seed Seed phrase
     */
    open fun sign(seed: String): String {
        // ...
        return signature
    }
```
### TransferTransaction – sends some amount of assets from one address to another
```kotlin
/**
 * The Transfer transaction sends some amount of assets from one address to another.
 * It is used to transfer a specific amount of an asset (WAVES by default)
 * to the recipient (by address or alias).
 */
class TransferTransaction(
    /**
     * Id of transferable asset in Waves blockchain, different for mainnet and testnet
     */
    @SerializedName("assetId") var assetId: String,
    /**
     * Address or alias of Waves blockchain
     */
    @SerializedName("recipient") var recipient: String,
    /**
     * Amount of asset (in satoshi)
     */
    @SerializedName("amount") var amount: Long,
    /**
     * Fee for transaction (in satoshi)
     */
    fee: Long,
    /**
     * Additional info [0,140] bytes of Base58 encoded string
     */
    @SerializedName("attachment") var attachment: String?,
    /**
     * Asset id (instead of Waves) as transaction fee for Sponsored Assets
     */
    @SerializedName("feeAssetId") var feeAssetId: String = ""
) : BaseTransaction(TRANSFER) {
```

### The DataTransaction – stores data in accounts' data storage (key-value) 
```kotlin
/**
 * The data transaction stores data in accounts' data storage (key-value)
 *
 * The storage contains data recorded using a data transaction or an invoke script transaction
 * The maximum length of the data array is 100 elements
 * The maximum size of the data array is 140 kilobytes
 * Each element of the data array is an object that has 3 fields: key, type, value
 * The array of data cannot contain two elements with the same key field
 *
 * Fee depends on data transaction size (0.001 per 1kb)
 */
class DataTransaction(
        /**
         * Data as JSON-string as byte array
         * The value of the key field is a UTF-8 encoded string
         * of length from 1 to 100 characters inclusive.
         * It can be of four types - integer(0), boolean(1), binary array(2) and string(3).
         * The size of value field can be from 0 to 65025 bytes.
         * Example:
         * "data": [
         *      {"key": "int", "type": "integer", "value": 24},
         *      {"key": "bool", "type": "boolean", "value": true},
         *      {"key": "blob", "type": "binary", "value": "base64:BzWHaQU="}
         *      {"key": "My poem", "type": "string", "value": "Oh waves!"}
         * ],
         */
        @SerializedName("data") var data: List<Data> = mutableListOf())
    : BaseTransaction(DATA) {
    //...
}

    /**
     * Data of Data transaction.
     */
    class Data(
        /**
         * Key of data of Data transaction
         */
        @SerializedName("key")
        var key: String?,

        /**
         * Type of data of Data transaction type can be only "string", "boolean", "integer", "binary"
         */
        @SerializedName("type")
        var type: String?,

        /**
         * Data transaction value can be one of four types:
         * [Long] for integer(0),
         * [Boolean] for boolean(1),
         * [String] for binary(2) You can use "base64:binaryString" and just "binaryString". Can't be an empty string
         * and [String] string(3). 
         */
        @SerializedName("value")
        var value: Any?) : Parcelable {
```

### InvokeScriptTransaction – invokes functions of a dApp
```kotlin
/**
 * Invoke script transaction is a transaction that invokes functions of a dApp 
 * dApp contains compiled functions developed using [Waves RIDE IDE]({https://ide.wavesplatform.com/)
 * You can invoke one of them by name with some arguments.
 * [dApp creation Wiki]({https://docs.wavesplatform.com/en/smart-contracts/writing-dapps.html)
 */
class InvokeScriptTransaction(
    /**
     * Asset id instead of Waves for transaction fee
     */
    @SerializedName("feeAssetId") var feeAssetId: String? = null,
    /**
     * dApp – address or alias of a dApp
     */
    @SerializedName("dApp") var dApp: String,
    /**
     * Function name in dApp with array of arguments
     */
    @SerializedName("call") var call: Call? = null,
    /**
     * Payments for a dApp. Now it works with only one payment.
     */
    @SerializedName("payment") var payment: List<Payment> = mutableListOf()
) : BaseTransaction(SCRIPT_INVOCATION) {
```
InvokeScriptTransaction parameters:
```kotlin
    /**
     * Payment for a dApp. Now it works with only one payment.
     */
    @Parcelize
    class Payment(
        /**
         * Amount in satoshi
         */
        @SerializedName("amount") var amount: Long,
        /**
         * Asset Id in Waves blockchain
         */
        @SerializedName("assetId") var assetId: String? = null
    ) : Parcelable

    /**
     * Call the function from dApp (by address or alias) with typed arguments
     */
    @Parcelize
    class Call(
        /**
         * Function unique name
         */
        @SerializedName("function") var function: String,
        /**
         * List of arguments
         */
        @SerializedName("args") var args: List<Arg> = mutableListOf()
    ) : Parcelable

    /**
     * Arguments for the [Call.function] in [Call]
     */
    class Arg(
        /**
         * Type can be of four types - integer(0), boolean(1), binary(2) and string(3).
         */
        @SerializedName("type") var type: String?,
        /**
         * Argument value can be one of four types:
         * [Long] for integer(0),
         * [Boolean] for boolean(1),
         * [String] for binary(2)  You can use "base64:binaryString" and just "binaryString". Can't be empty string
         * and [String] string(3).
         *
         * And it depends on type.
         */
        @SerializedName("value") var value: Any?
    ) : Parcelable {
```

### AliasTransaction – creates short readable alias for the address

```kotlin
class AliasTransaction(
        /**
         * Alias, short name for address in Waves blockchain.
         * Alias bytes must be in [4;30]
         * Alphabet: -.0123456789@_abcdefghijklmnopqrstuvwxyz
         */
        @SerializedName("alias") var alias: String = "")
    : BaseTransaction(CREATE_ALIAS)
```
### BurnTransaction – irreversible deletes some amount of an asset. It's impossible to burn WAVES with the burn transaction.

```kotlin
class BurnTransaction(
        /**
         * Id of burnable asset in Waves blockchain, different for mainnet and testnet
         */
        @SerializedName("assetId") val assetId: String,
        /**
         * Amount of asset to burn (in satoshi)
         */
        @SerializedName("quantity") var quantity: Long) : BaseTransaction(BURN) {
```
### IssueTransaction – create a new asset in the blockchain
```kotlin
/**
 * Issue transaction creates a new asset in the blockchain.
 *
 * Issue transaction is used to give the user the possibility to issue his/her own tokens
 * on Waves blockchain. Any user can define the needed amount of tokens
 * and he can reissue more tokens later by enabling the reissuable flag (1 - true)
 *
 * Scripts for assets can be developed with [Waves RIDE IDE]({https://ide.wavesplatform.com/)
 */
class IssueTransaction(
    /**
     * Name of your new asset byte length must be in [[MIN_ASSET_NAME_LENGTH],[MAX_ASSET_NAME_LENGTH]]
     */
    @SerializedName("name") val name: String,
    /**
     * Description of your new asset byte length must be in [0;[MAX_DESCRIPTION_LENGTH]]
     */
    @SerializedName("description") val description: String = "",
    /**
     * Quantity defines the total tokens supply that your asset will contain
     */
    @SerializedName("quantity") val quantity: Long,
    /**
     * Decimals define the number of decimals that your asset token will be divided in
     * Max decimals is [MAX_DECIMALS]
     */
    @SerializedName("decimals") val decimals: Byte,
    /**
     * Reissuability allows additional tokens creation that will be added
     * to the total token supply of an asset.
     * A non-reissuable asset will be permanently limited to the total token supply
     * defined during the issue transaction.
     */
    @SerializedName("reissuable") val reissuable: Boolean,
    /**
     * A Smart Asset is an asset with an attached script that places conditions
     * on every transaction made for the token.
     * Each validation of a transaction by a Smart Asset's script increases the transaction fee
     * by 0.004 WAVES. For example,
     *
     * if a regular tx is made for a Smart Asset, the cost is 0.001 + 0.004 = 0.005 WAVES.
     * If an exchange transaction is made, the cost is 0.003 + 0.004 = 0.007 WAVES.
     *
     * Null allows to issue a token without script.
     *
     * You can update it later only if here an issue script != null.
     * You can't update later if you set script == null
     *
     * You can use "base64:compiledScriptStringInBase64" and just "compiledScriptStringInBase64"
     * Can't be an empty string
     */
    @SerializedName("script") val script: String? = null
) : BaseTransaction(ISSUE) {
```
### LeaseCancelTransaction – cancel leasing transaction
```kotlin
/**
 * The cancel leasing transaction reverses [LeaseTransaction].
 * Lease cancel transaction is used to cancel
 * and discontinue the WAVES leasing process to a Waves node.
 */
class LeaseCancelTransaction(
        /**
         * Id of Leasing Transaction to cancel
         */
        @SerializedName("leaseId") var leaseId: String = "")
    : BaseTransaction(CANCEL_LEASING) {
```
### LeaseTransaction – leases amount of Waves to a node owner
```kotlin
/**
 * The transaction leases amount of Waves to node operator.
 * it can be an address or an alias.
 * You always can reverse any leased amount by [LeaseCancelTransaction]
 */
@Parcelize
class LeaseTransaction(
        /**
         * Address or alias of an account
         */
        @SerializedName("recipient") var recipient: String,
        /**
         * Amount to lease (in satoshi)
         */
        @SerializedName("amount") var amount: Long)
    : BaseTransaction(CREATE_LEASING), Parcelable {
```
### MassTransferTransaction – makes token transfers from one address to many
```kotlin
/**
 * MassTransfer transaction makes token transfers from one address to many
 *
 * Transfer transaction is used to combine several ordinary transfer transactions
 * that share single sender and asset ID (it has a list of recipients,
 * and an amount to be transferred to each recipient).
 * The maximum number of recipients in a single transaction is 100.
 *
 * Token transfers to itself are allowed for an account, as well as zero-valued transfers.
 * A recipient can occur several times in the recipients list, this is not considered as an error.
 *
 * Fee depends on tansfers count
 * 0.001 + 0.0005 × N, N is a number of transfers in the transaction
 */
class MassTransferTransaction(
        /**
         * Id of transferable asset in Waves blockchain, different for mainтуе and testnet
         */
        @SerializedName("assetId") var assetId: String?,
        /**
         Additional info [0,[MAX_ATTACHMENT_SIZE]], Base58 string encoded bytes
         */
        @SerializedName("attachment") var attachment: String,
        /**
         * List of recipients with amount for each of them
         */
        @SerializedName("transfers") var transfers: List<Transfer> = mutableListOf())
    : BaseTransaction(MASS_TRANSFER) {
```
Transfer:
```kotlin
    /**
     * An item of a MassTransfer transaction
     */
    @Parcelize
    class Transfer(
            /**
             * Address or alias of an address
             */
            @SerializedName("recipient") var recipient: String = "",
            /**
             * Amount of asset (in satoshi)
             */
            @SerializedName("amount") var amount: Long = 0L) : Parcelable
```
### ReissueTransaction – used to give the ability to issue more tokens of an asset
```kotlin
/**
 * Reissue transaction is used to give the ability to issue more tokens of an asset
 * by specifying the amount and the asset id. Only quantity field and reissuable flag can be with new values
 */
class ReissueTransaction(
        /**
         * Id of your asset that should be changed
         */
        @SerializedName("assetId") val assetId: String,
        /**
         * Quantity defines the total tokens' supply that your asset will contain
         */
        @SerializedName("quantity") val quantity: Long,
        /**
         * Reissuability allows for additional tokens creation that will be added
         * to the total token supply of an asset.
         * A non-reissuable asset will be permanently limited to the total token supply
         * defined during the issue transaction.
         */
        @SerializedName("reissuable") val reissuable: Boolean) : BaseTransaction(REISSUE) {
```
### SetAssetScriptTransaction – set script to an account
```kotlin
/**
 * Set asset script transaction (set script to an asset)
 *
 * You can only update script of an asset that was issued earlier with [IssueTransaction]
 *
 * An asset script is a script that is attached to an asset with a SetAssetScript transaction.
 * An asset with the attached script is called `smart asset`.
 * You can attach a script to an asset only during the creation of it.
 * Script can be developed with [Waves RIDE IDE]({https://ide.wavesplatform.com/)
 *
 * Smart assets are unique virtual currency tokens that may represent a tangible real-world asset,
 * or non-tangible ownership that can be purchased, sold, or exchanged as defined
 * by the rules of a script on the Waves blockchain network.
 *
 * Only the issuer of that asset can change the asset's script.
 */
class SetAssetScriptTransaction(
    /**
     * Selected your asset Id for script
     */
    @SerializedName("assetId") var assetId: String,
    /**
     * Base64 binary string with Waves Ride script
     * You can use "base64:compiledScriptStringInBase64" and just "compiledScriptStringInBase64".
     * Can't be empty string
     * You can set asset script only on your asset
     */
    @SerializedName("script") var script: String
) : BaseTransaction(ASSET_SCRIPT) {
```
### SetScriptTransaction – set script to account
```kotlin
/**
 * SetScript transactions (set script to an account) allow you to the default behavior of
 * of a default Waves account. It allows creating multisigs, atomic swaps, etc. A script can be developed
 * with [Waves RIDE IDE]({https://ide.wavesplatform.com/)
 *
 * An account with an attached script is called a smart account.
 *
 * You can also disable an active script. You must send a transaction with `null` as a script.
 *
 * Before you start, please keep in mind.
 * We do not recommend you to submit SetScript transactions unless you are an experienced user.
 *
 * !!! Errors can lead to permanent loss of access to your account.
 *
 * SetScript transaction is used to set up a smart account,
 * And account needs to send SetScript transaction which contains the script.
 * Upon success, every outgoing transaction will be validated not by the default mechanism
 * of signature validation, but according to the predicate logic.
 *
 * Account script can be changed or disabled only if the installed script allows
 * new SetScript transaction to process. The SetScript transaction can be changed
 * by another SetScript transaction call unless it’s prohibited by a previous SetScript.
 */
class SetScriptTransaction(
    /**
     * Base64 encoded binary string with compiled RIDE script
     * Null to disable the script. Watch out about fees on setting and disabling scripts
     * You can use "base64:compiledScriptStringInBase64" and just "compiledScriptStringInBase64".
     * Can't be an empty string
     */
    @SerializedName("script") var script: String? = null
) : BaseTransaction(ADDRESS_SCRIPT) {
```
### SponsorshipTransaction – moves Waves fees for a selected asset for all transfer transactions to your account
```kotlin
/**
 * Sponsorship transaction (or so-called Autonomous Assets)
 * moves Waves-fees for a selected asset for all transfer transactions
 * to asset issuers' account.
 *
 * Sponsorship transaction is used to set a transaction fee nominated in an asset.

 * When this transaction is confirmed, it becomes possible to use this asset
 * as a fee. 
 * Instead of just transferring fee asset to miner's balance blockchain does a bit different thing:
 * It automatically moves fee asset to sponsors' (issuers') account
 * and transfers standard transaction cost in WAVES from sponsors' to miners' accounts.
 *
 * Example:
 * I issue my own asset - Super Coin. I want others to use Super Coin as a fee.
 * I create SponsorshipTransaction(asset="Super Coins' id", sponsored=true, transactionFee=0.1).
 * Then I put 100 waves to my account. Now anyone can create Transfer transaction
 * with 0.1 Super Coin as a fee (if they own any). Someone creates a transaction with fee = 0.1 Super Coin,
 *, as a result, I get 0.1 Super Coin on my account, and miners get 0.001 waves from my account.
 * Since I have 100 waves, users can do 100000 transactions until
 * the deposit will be fully transferred to miners,
 * at this moment I will have 10000 super coins from fees.
 * When the deposit is gone no new transactions with Super Coin fees can be made.
 *
 * Only the issuer of an asset can set up a sponsorship.
 * The sponsorship is set by giving the rate at which fee in an asset is converted to Waves.
 *
 * For cancel send with minSponsoredAssetFee == 0
 */
class SponsorshipTransaction(
        /**
         * Selected your asset Id for sponsorship
         */
        @SerializedName("assetId") var assetId: String,
        /**
         * Min sponsored asset fee. If "0" Sponsorship will be cancelled
         */
        @SerializedName("minSponsoredAssetFee") var minSponsoredAssetFee: Long?)
    : BaseTransaction(SPONSORSHIP) {
```
### _ExchangeTransaction_ – Will available later! Matches a sell and buy orders



# Matcher Requests

Find the full list of methods to work with Matcher [here](https://github.com/wavesplatform/WavesSDK-android/wiki/Matcher-Service)

* CreateOrderRequest – create a order to DEX-matcher, decentralized exchange of Waves
```kotlin
/**
 * Create Order Request to DEX/Matcher - decentralized exchange of Waves.
 * DEX/Matcher collects orders from users who have created CreateOrderRequest,
 * matches and sends it to the blockchain as Exchange transactions.
 */
data class CreateOrderRequest(
        /**
         * Matcher Public Key, available in MatcherService.matcherPublicKey() for DEX
         */
        @SerializedName("matcherPublicKey") var matcherPublicKey: String = "",
        /**
         * Base58 encoded public key of the sender
         */
        @SerializedName("senderPublicKey") var senderPublicKey: String = "",
        /**
         * Exchangeable pair. We sell or buy always amountAsset and we always give priceAsset
         */
        @SerializedName("assetPair") var assetPair: OrderBookResponse.PairResponse = OrderBookResponse.PairResponse(),
        /**
         * Order type "buy" or "sell"
         */
        @SerializedName("orderType") var orderType: String = "buy",
        /**
         * Price for amount
         */
        @SerializedName("price") var price: Long = 0L,
        /**
         * Amount of an asset (in satoshi)
         */
        @SerializedName("amount") var amount: Long = 0L,
        /**
         * Unix timestamp of the order, must be in current time +/- 1.5 hours
         */
        @SerializedName("timestamp") var timestamp: Long = WavesSdk.getEnvironment().getTime(),
        /**
         * The expiration time of the order
         */
        @SerializedName("expiration") var expiration: Long = 0L,
        /**
         * Matcher fee amount (in satoshi)
         */
        @SerializedName("matcherFee") var matcherFee: Long = 300000,
        /**
         * Version number of the data structure of the order.
         * The value has to be equal to 1, 2 or 3
         */
        @SerializedName("version") var version: Int = WavesConstants.VERSION,
        /**
         * If the array is empty, then S = 3. If the array is not empty,
         * then S = 3 + 2 × N + (P1 + P2 + ... + Pn), where N is the number of proofs in the array,
         * Pn is the size on N-th proof in bytes.
         * The maximum number of proofs in the array is 8. The maximum size of each proof is 64 bytes
         */
        @SerializedName("proofs") var proofs: MutableList<String?>? = null
) {
```
* CancelOrderRequest – cancel the order in DEX/Matcher
```kotlin
/**
 * Cancel Order Request in DEX/Matcher - decentralized exchange of Waves.
 *
 * DEX/Matcher collects orders from users who created CreateOrderRequest,
 * matches and sends it to blockchain it by Exchange transactions.
 */
class CancelOrderRequest(
        /**
         * Order Id of order to cancel
         */
        @SerializedName("orderId") var orderId: String = "",
        /**
         * Sender address or alias
         */
        @SerializedName("sender") var sender: String = "",
        /**
         * Order signature by account private key
         */
        @SerializedName("signature") var signature: String? = null
) {
```
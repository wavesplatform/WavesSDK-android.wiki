Collection of functions to work with Waves Blockchain basic types and crypto primitives used by Waves. The source code is available [here](https://github.com/wavesplatform/WavesSDK-android/blob/master/wavesplatform/src/main/java/com/wavesplatform/sdk/crypto/WavesCrypto.kt)

## Methods list:

* blake2b()
```kotlin
    /**
     * BLAKE2 is a cryptographic hash function
     *
     * @param input byte array of input data
     * @return hashed value as byte array
     */
    fun blake2b(input: Bytes): Bytes
```
* keccak()
```kotlin
   /**
     * Keccak is a secure hash algorithm
     *
     * @param input byte array of input data
     * @return hashed value as byte array
     */
    fun keccak(input: Bytes): Bytes
```
* sha256()
```kotlin
    /**
     * SHA-256 is a cryptographic hash function
     *
     * @param input byte array of input data
     * @return hashed value as byte array
     */
    fun sha256(input: Bytes): Bytes
```
* base58encode()
```kotlin
    /**
     * Base58 binary-to-text encoding function used to represent large integers as alphanumeric text.
     * Compared to Base64 like in base64encode(), the following similar-looking letters are omitted:
     * 0 (zero), O (capital o), I (capital i) and l (lower case L) as well
     * as the non-alphanumeric characters + (plus) and / (slash)
     *
     * @param input byte array containing binary data to encode
     * @return encoded string containing Base58 characters
     */
    fun base58encode(input: Bytes): String
```
* base58decode()
```kotlin
    /**
     * Base58 text-to-binary function used to restore data encoded by Base58,
     * reverse of base58encode()
     *
     * @param input encoded Base58 string
     * @return decoded byte array
     */
    fun base58decode(input: String): Bytes
```
* base64encode()
```kotlin
    /**
     *  Base64 binary-to-text encoding function used to represent binary data in an ASCII
     *  string format by translating it into a radix-64 representation.
     *  The implementation uses A–Z, a–z, and 0–9 for the first 62 values and '+', '/'
     *
     *  @param input byte array containing binary data to encode
     *  @return String containing Base64 characters
     */
    fun base64encode(input: Bytes): String
```
* base64decode()
```kotlin
    /**
     * Base64 text-to-binary function used to restore data encoded by Base64,
     * reverse of base64encode()
     *
     * @param input encoded Base64 string
     * @return decoded byte array
     */
    fun base64decode(input: String): Bytes
```
* keyPair()
```kotlin
    /**
     * @return a public and private key-pair by seed phrase
     */
    fun keyPair(seed: Seed): KeyPair
```
* publicKey()
```kotlin
    /**
     * @return a public key as String by seed phrase
     */
    fun publicKey(seed: Seed): PublicKey
```
* privateKey()
```kotlin
    /**
     * @return a private key as String by seed phrase
     */
    fun privateKey(seed: Seed): PrivateKey
```
* addressByPublicKey()
```kotlin
    /**
     * @return a new generated Waves address as String from the publicKey and chainId
     */
    fun addressByPublicKey(publicKey: PublicKey, chainId: String?): Address
```
* addressBySeed()
```kotlin
    /**
     * @return a new generated Waves address as String from the seed-phrase
     */
    fun addressBySeed(seed: Seed, chainId: String?): Address
```
* randomSeed()
```kotlin
    /**
     * Random Seed-phrase generator from 2048 predefined words
     * It's a list of words which stores all the information needed to recover a private key
     * @return a new randomly generated BIP39 seed-phrase
     */
    fun randomSeed(): Seed
```
* signBytesWithPrivateKey()
```kotlin
    /**
     * @param privateKey is a key to an address that gives access
     * to the management of the tokens on that address as String.
     * It is a Base58 string from a byte array.
     * @return signature for the bytes by privateKey as a byte array
     */
    fun signBytesWithPrivateKey(bytes: Bytes, privateKey: PrivateKey): Bytes
```
* signBytesWithSeed()
```kotlin
    /**
     * @return signature for the bytes by seed-phrase as byte array
     */
    fun signBytesWithSeed(bytes: Bytes, seed: Seed): Bytes
```
* verifySignature()
```kotlin
    /**
     * @return true if signature is a valid signature of bytes by publicKey
     */
    fun verifySignature(publicKey: PublicKey, bytes: Bytes, signature: Bytes): Boolean
```
* verifyPublicKey()
```kotlin
    /**
     * @return true if publicKey is a valid public key
     */
    fun verifyPublicKey(publicKey: PublicKey): Boolean
```
* verifyAddress()
```kotlin
    /**
     * Checks the validity of an address by optional chainId and publicKey params
     * If params non-null it will be checked.
     * @param address a unique identifier of an account on the Waves blockchain
     * @param chainId is an id of blockchain network ('W' for mainnet and 'T' for testnet)
     * @param publicKey
     * @return true if the address is a valid Waves address for optional provided chainId and publicKey
     */
    fun verifyAddress(address: Address, chainId: String? = null, publicKey: PublicKey? = null): Boolean
```
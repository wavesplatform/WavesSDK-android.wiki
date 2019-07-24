###### Seed or seed-phrase
It is a list of words which store all the information needed to recover a private key. Usually, it is generated from predefined 2048 words list by BIP39 mnemonic code and looks like `same era morning alarm must faculty wealth sister wise myth install party fabric unaware depart`, but it can be a string with any length.

###### Private key or secret key
It's a string or byte array, which is paired with a public key to set off algorithms for data encryption and decryption. It is created as part of public-key cryptography during asymmetric-key encryption and used to decrypt and transform a message into a readable format. Public and private keys are paired for secure communication. It gives access to an account! Loss or publicity of it can lead to loss of control of the funds of a blockchain account.

###### Public-key
It's a string or byte array, open (public) part of key-pair - public and private keys. The public key can be computed from the private key only by the owner. And only the owner can create signatures using his private key. Everyone who has a signature can verify it using the public key. Everyone can create an address in blockchain by public key with Base58 encoding.

###### Base64
binary-to-text and reverse encoding function used to represent binary data in an ASCII string format by translating it into a radix-64 representation. The implementation uses A–Z, a–z, and 0–9 for the first 62 values and '+', '/' characters. In Waves blockchain, it is often used for different attachments and aliases.

###### Base58
binary-to-text and reverse encoding function used to represent large integers as alphanumeric text. Compared to Base64 the following similar-looking letters are omitted: * 0 (zero), O (capital o), I (capital i) and l (lower case L) as well as the non-alphanumeric characters '+', '/'. 

Crypto-methods blake2b, keccak and sha256 needs to create a private key from seed.

###### Signification
It is a process of calculation specific crypto-function that returns a unique array of data from transaction data. The main attribute of signature is that it allows to validate it against some public key and transaction data.


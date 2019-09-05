Mobile keeper is part of Waves client app, it designed to send or sign transactions created in third-party applications. Waves Keeper keep your seed phrase in the safe wallet and do not pass access it on to third parties.

You must create an application using this Waves Mobile SDK and create one of allowed transactions and send it via special intent to client. User will see details of your transaction and accept or reject it. You can create two options for keeper: sign or send. Both ways returns signed transaction after user accept, but send also add transaction to Waves blockchain.

Now we support only three main types: transfer, data and invoke script transactions. In future keeper will support all types.

```kotlin
    // Preparing Data transaction, use also TransferTransaction or InvokeScriptTransaction
    val dataTransaction = DataTransaction(
            mutableListOf(
                DataTransaction.Data("key0", "string", "This is Data TX"),
                DataTransaction.Data("key1", "integer", 100),
                DataTransaction.Data("key2", "integer", -100),
                DataTransaction.Data("key3", "boolean", true),
                DataTransaction.Data("key4", "boolean", false),
                DataTransaction.Data("key5", "binary", "SGVsbG8h")
            )
        )
    
    // 1. Data transaction to Waves keeper for send
    WavesSdk.keeper().send(fragmentActivity, dataTransaction, // Your prepared data transaction
        object : KeeperCallback<DataTransactionResponse> {    // Keeper response listener 
            override fun onSuccess(result: KeeperResult.Success<DataTransactionResponse>) {
                // Return success response transaction from blockchain in result
                Log.d("KEEPERTEST", "TXID: " + result.transaction?.id)
            }

            override fun onFailed(error: KeeperResult.Error) {
                // Return failed or reject response transaction from blockchain in result
                Log.d("KEEPERTEST", error.toString())
            }
        })

    // 2. Data transaction to Waves keeper for sign
    WavesSdk.keeper().sign(fragmentActivity, dataTransaction, // Your prepared data transaction
        object : KeeperCallback<DataTransaction> { .          // Keeper response listener 
            override fun onSuccess(result: KeeperResult.Success<DataTransaction>) {
                // Return success transaction with signature in proofs-field
                Log.d("KEEPERTEST", result.toString())
            }
 
            override fun onFailed(error: KeeperResult.Error) {
                // Return failed or reject desigion of user
                Log.d("KEEPERTEST", error.toString())
            }
        })
```



then convert it to a line of the form:

`waves://keeper?callback=you_app_schema_return&appName=you_app_name&iconUrl=http_url_to_icon_of_your_app&kind=type_of_action_can_be_sign_or_send& ... other fields of transaction`

Поля ссылки:
callback – you app schema return
appName – you app name
iconUrl – http url to icon of your app
kind – type of action can be sign or send

Поля транзакции:
type - type of transaction
assetId - asset
amount - amount
etc.

Эту строку посылаете в систему, она будет перехвачена Мобильным кипером, встроенным в клиентское приложение Waves.
В СДК проверить есть ли наше приложение в системе. Если нет предложить скачать и установить.

Далее ссылка перехватывается Кипером. Парсится обратно в транзакцию на стороне Кипера и отображается для пользователя с именем appName иконкой и из iconUrl. Исходя из типа kind пользователю устанавливаются действия: send – сразу отправлять в блокчейн или sign – подписать и вернуть подпись в приложение.

После действий в Кипере, он отправляет ответ обратно в приложение через одну из строк типа:
`callbackSchema://waveskeeper/success/proof=proof_by_one_of_privete_key_from_app
callbackSchema://waveskeeper/success/txid=id_of_transaction
callbackSchema://waveskeeper/error/message=problem_description`

callbackSchema – callback, который пришел в ссылке-запросе от этого приложения.


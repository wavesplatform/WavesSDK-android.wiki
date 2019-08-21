Мобильный кипер предназначен для подписи транзакций, созданных в других сторонних приложениях. При этом вы держите вашу сид-фразу в безопасном кошельке и не передаете третьим лицам.

Вы создаете приложение использующее Мобильное СДК.
В нем создаете любую транзакцию и потом конвертируете ее в строку вида:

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


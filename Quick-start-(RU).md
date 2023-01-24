# Содержание
- [Использование Client](https://github.com/makarworld/litewax/wiki/Quick-start-(RU)#%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-client)
- [Использование MultiClient](https://github.com/makarworld/litewax/wiki/Quick-start-(RU)#%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-multiclient)
- [Оплата CPU](https://github.com/makarworld/litewax/wiki/Quick-start-(RU)#%D0%BE%D0%BF%D0%BB%D0%B0%D1%82%D0%B0-cpu)

# Использование `Client`

Сначала вы должны импортировать клиент из библиотеки
```python
from litewax import Client
```

После этого инициализировать клиент, используя приватные ключи Anchor или куки Wax Cloud Wallet
```python
client = Client(private_key="PRIVATE KEY HERE")

# or WCW
# client = Client(cookie="TOKEN SESSION HERE")
```

Любая транзакция в `WAX` взаимодействует с контрактами, поэтому в библиотеке реализован собственный abigen, который сохраняет файлы контрактов в папку _/contracts_ и использует _.py_ файлы для обращения к ним.

Ниже приведен пример для отправки `1 WAX` на другой аккаунт.
> Функция `client.Contract` запрашивает данные по аккаунту с проводника и на их основе создает _.py_ файл в папке _/contracts_. Это делается только при первом обращении к контракту, а так же если передан аргумент `force_recreate = True`. 
```python
client.Transaction(
    client.Contract("eosio.token").transfer(
        _from=client.name,
        to="ANY WALLET NAME",
        quantity="1.00000000 WAX",
        memo="demo transaction"
    )
)
```

При таком использовании контракт импортируется динамически и ваша среда разработки не сможет показать подсказки для правильного составления транзакции. Поэтому после первого использования контракта, вы можете напрямую импортировать его из папки _/contracts_.
> Точки в названии контракта заменены на нижнее подчеркивание.
```python
from eosio_token import eosio_token
```

В таком случае можно составлять транзакции иначе.
```python
client.Transaction(
    eosio_token(actor=client.name, node=client.node).transfer(
        _from=client.name,
        to="ANY WALLET NAME",
        quantity="1.00000000 WAX",
        memo="demo transaction"
    )
)
```

# Использование `MultiClient`

Для начала импортируйте клиент с помощью:
```python
from litewax import MultiClient
```

После этого вы можете инициализировать клиент, передав в него куки Wax Cloud Wallet, приватные ключи Anchor или объекты `litewax.Client`.
> `MultiClient` представляет собой список клиентов, вы можете обращаться к нему по индексу и получить объект клиента `litewax.Client`. Первыми идут клиенты переданные через аргумент `clients`, после `private_keys` и последними `cookies`.
```python
client = MultiClient(private_keys=["PRIVATE KEY 1 HERE", ...], cookies=["TOKEN SESSION 1 HERE", ...], clients=[...])
```

Для составления транзакции используются те же принципы взаимодействия с контрактами, что и для `Client`, но с некоторыми отличиями.

Ниже пример перевода `1 WAX` с 2 аккаунтов в одной транзакции:
```python
client.Transaction(
    client[0].Contract("eosio.token").transfer(
        _from=client[0].name,
        to="ANY WALLET NAME",
        quantity="1.00000000 WAX",
        memo="demo transaction 1"
    ),
    client[1].Contract("eosio.token").transfer(
        _from=client[1].name,
        to="ANY WALLET NAME",
        quantity="1.00000000 WAX",
        memo="demo transaction 2"
    )
)
```

# Оплата CPU
В библиотеку встроена возможность оплачивать **CPU** за транзакцию с 1 аккаунта. Вы можете делать это как с `Client`, так и с `MultiClient`. Так же доступна оплата через neftyblocks и atomichub для определенных видов транзакций (к примеру через neftyblocks можно оплачивать клейм дропа, а через atomichub отправку NFT).

## Примеры:

### Client
> Важно что после функции .payer() возвращается уже объект `AtomicHub`, вместо `Transaction` и `.push()` будет происходить с дополнительной подписью через atomichub. Так же если в `.payer()` передан `Client` -> будет возвращен объект `MultiTransaction`, если `WAXPayer.NEFTYBLOCKS` -> то `NeftyBlocks`
```python
from litewax import Client, WAXPayer

# init
client = Client(private_key="PRIVATE KEY HERE")

# make a NFT transfer transaction
trx = client.Transaction(
    client.Contract("atomicassets").transfer(
        _from=client.name,
        to=to,
        asset_ids=["1099608856151"], # https://wax.atomichub.io/explorer/asset/1099608856151
        memo="Test send"
    )
)

# pay for transaction with atomichub
trx = trx.payer(WAXPayer.ATOMICHUB)
# or with other client
# trx = trx.payer( Client(private_key="XXX") )

# push transaction
resp = trx.push()

print(resp)
# {'transaction_id': '928802d253bffc29d6178e634052ec5f044b2fcce0c4c8bc5b44d978e22ec5d4', ...}
```

### MultiClient
> Тут так же доступна оплата через neftyblocks и atomichub, но в примере будет оплата с своего аккаунта.
```python
from litewax import MultiClient, WAXPayer

# init
client = MultiClient(private_keys=["PRIVATE KEY 1 HERE", "PRIVATE KEY 2 HERE", "PRIVATE KEY 3 HERE"])

# make a NFT transfer transaction
trx = client.Transaction(
    client[1].Contract("atomicassets").transfer(
        _from=client[1].name,
        to=to,
        asset_ids=["1099608856151"], # https://wax.atomichub.io/explorer/asset/1099608856151
        memo="Test send"
    ),
    client[2].Contract("eosio.token").transfer(
        _from=client[2].name,
        to="ANY WALLET NAME",
        quantity="1.00000000 WAX",
        memo="demo transaction"
    )
)

# pay for transaction with first client
trx = trx.payer(client[0])

# push transaction
resp = trx.push()

print(resp)
# {'transaction_id': '928802d253bffc29d6178e634052ec5f044b2fcce0c4c8bc5b44d978e22ec5d4', ...}
```



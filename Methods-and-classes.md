# Содержание
- [baseclients.py](https://github.com/makarworld/litewax/wiki/Methods-and-classes#file-baseclientspy-source)
- - [BaseClient](https://github.com/makarworld/litewax/wiki/Methods-and-classes#class-litewaxbaseclientsbaseclient-node-str--source)
- - [AnchorClient](https://github.com/makarworld/litewax/wiki/Methods-and-classes#class-litewaxbaseclientsanchorclient-private_key-str-node-str--source)
- - [WCWClient](https://github.com/makarworld/litewax/wiki/Methods-and-classes#class-litewaxbaseclientswcwclient-cookie-str-node-str--source)
- [clients.py](https://github.com/makarworld/litewax/wiki/Methods-and-classes#file-clientspy-source)
- - [Client](https://github.com/makarworld/litewax/wiki/Methods-and-classes#class-litewaxclientsclient-node-str--source)
- - [Transaction](https://github.com/makarworld/litewax/wiki/Methods-and-classes#class-litewaxclientstransaction-client-client-actions--source)
- - [MultiClient](https://github.com/makarworld/litewax/wiki/Methods-and-classes#class-litewaxclientsmulticlient-private_keys-list---cookies-list---clients-listclient---node-strhttpswaxgreymasscom--source)
- - [MultiTransaction](https://github.com/makarworld/litewax/wiki/Methods-and-classes#class-litewaxclientsmultitransaction-client-client-actions--source)
- [contract.py](https://github.com/makarworld/litewax/wiki/Methods-and-classes#file-contractpy-source)
- - [Contract]
- [exceptions.py](https://github.com/makarworld/litewax/wiki/Methods-and-classes#file-exceptionspy-source)
- [nodes.py](https://github.com/makarworld/litewax/wiki/Methods-and-classes#file-nodespy-source)
- - [Nodes]
- [payers.py](https://github.com/makarworld/litewax/wiki/Methods-and-classes#file-payerspy-source)
- - [AtomicHub]
- - [NeftyBlocks]
- [types.py](https://github.com/makarworld/litewax/wiki/Methods-and-classes#file-typespy-source)
- - [WAXPayer]
- - [TransactionInfo]
- [abigen.py]
- - [abigen]

# _file_ `baseclients.py` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py)

## _class_ `litewax.baseclients.BaseClient( node: str )` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py#L11)
> Базовый клиент, от которого наследуются все остальные.

**Параметры:** 

**- `node`: `str`** - Ссылка на ноду.

### _func_ `change_node( node: str )` -> `None` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py#L20)
> Смена ноды в переменной `node` и объекте `wax`

**Параметры:** 

**- node: str** - Ссылка на ноду.

### _property_ `node`: `str`
> Текущая нода.

### _property_ `wax`: `eospy.cleos.Cleos`
> Объект `eospy.cleos.Cleos` для взаимодействия с блокчейном.

---

## _class_ `litewax.baseclients.AnchorClient( private_key: str, node: str )` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py#L26)
> Клиент для взаимодействия с блокчейном, используя приватный ключ.

_Наследован от `BaseClients`_

**Параметры:** 

**- `private_key`: `str`** - Приватный ключ.

**- `node`: `str`** - Ссылка на ноду.

### _func_ `get_name()` -> `str` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py#L37)
> Получение имени аккаунта.

### _func_ `sign( trx: bytearray )` -> `list` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py#L46)
> Подпись транзакции через приватный ключ. Возвращает список сигнатур.

**Параметры:**

**- `trx`: `bytearray`** - транзакция в виде списка байтов.

### _property_ `private_key`: `eospy.keys.EOSKey`
> Приватный ключ, объект `eospy.keys.EOSKey`.

### _property_ `public_key`: `str`
> Публичный ключ аккаунта.

### _property_ `name`: `str`
> Имя аккаунта.

---

## _class_ `litewax.baseclients.WCWClient( cookie: str, node: str )` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py#L58)
> Клиент для взаимодействия с блокчейном, используя token_session с сайта `Wax Cloud Wallet`.

_Наследован от `BaseClients`_

**Параметры:** 

**- `cookie`: `str`** - token_session с сайта `Wax Cloud Wallet`

**- `node`: `str`** - Ссылка на ноду.

### _func_ `get_name()` -> `str` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py#L69)
> Получение имени аккаунта.

### _func_ `sign( trx: bytearray )` -> `list` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py#L84)
> Подпись транзакции через сайт `Wax Cloud Wallet`. Возвращает список сигнатур.

**Параметры:**

**- `trx`: `bytearray`** - транзакция в виде списка байтов.

### _property_ `cookie`: `str`
> token_session с сайта Wax Cloud Wallet.

### _property_ `session`: `cloudscraper.CloudScraper`
> Сессия для отправки запросов к `Wax Cloud Wallet`. 

### _property_ `name`: `str`
> Имя аккаунта.

---

# _file_ `clients.py` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py)


## _class_ `litewax.clients.Client( node: str )` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L16)
> Основной клиент для взаимодействия с блокчейном. Одновременно может быть передано либо `private_key`, либо `cookie`.

_Наследует `AnchorClient` или `WCWClient` в зависимости от переданных аргументов_

**Параметры:** 

**- `private_key`: `str`** - Приватный ключ.

**- `cookie`: `str`** - token_session с сайта `Wax Cloud Wallet`.

**- `node`: `str`** - Ссылка на ноду, через которую клиент будет обращаться к блокчейну.

### _func_ `change_node( node: str )` -> `None` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py#L20)
> Смена ноды.

**Параметры:** 

**- node: str** - Ссылка на ноду.

### _func_ `Contract( name: str, actor: str = None, force_recreate: bool = False, node: str = None )` -> `Object` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L77)
> Взаимодействие с abigen. Создает экземпляр контракта в папке contracts/, динамически импортирует его и возвращает объект класса.

**Параметры:** 

**- `name`: `str`** - Название контракта.

**- `actor`: `Optional[str]`** - Название кошелька, от имени которого будет создан `Action` (По умолчанию имя клиента).

**- `force_recreate`: `Optional[bool]`** - Пересоздание файла контракта, даже если он уже существует в папке contracts/ (По умолчанию False).

**- `node`: `Optional[str]`** - Нода, с которой экземпляр контракта будет брать данные (По умолчанию нода клиента).

### _func_ `Transaction( *actions )` -> `litewax.Transaction` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L114)
> Создание транзакции. Как аргументы перечисляются `Action's` которые были созданы с помощью функции `Contract`.

**Параметры:** 

**- `*actions`: `List[Action]`** - Список `Action` для добавления в транзакцию.

### _property_ `root`: `Union[AnchorClient, WCWClient]`
> Корневой клиент.

### _property_ `node`: `str`
> Текущая нода.

### _property_ `wax`: `eospy.cleos.Cleos`
> Объект `eospy.cleos.Cleos` для взаимодействия с блокчейном.

### _property_ `name`: `str`
> Имя аккаунта.

---

## _class_ `litewax.clients.Transaction( client: Client, *actions )` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L149)
> Объект транзакции, используется для класса `Client`.

**Параметры:** 

**- `client`: `Client`** - Клиент от которого была создана транзакция.

**- `*actions`: `List[Action]`** - Список `Action` для добавления в транзакцию.

### _func_ `payer( payer: Union[Client, WAXPayer], permission: str = "active" )` -> `Union[MultiTransaction, AtomicHub, NeftyBlocks]` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L235)
> Установить аккаунт для оплаты цпу. Может принимать `Client`, для оплаты со своего аккаунта или WAXPayer.ATOMICHUB, WAXPayer.NEFTYBLOCKS.

**Параметры:** 

**- `payer`: `Union[Client, WAXPayer]`** - Клиент для оплаты или WAXPayer.ATOMICHUB, WAXPayer.NEFTYBLOCKS.

**- `permission`: `Optional[str]`** - permission кошелька с которого будет совершена оплата. Действует только если в payer передан объект `litewax.Client`.

### _func_ `prepare_trx( chain_info: dict = {}, lib_info: dict = {}, expiration = 180 )` -> `litewax.types.TransactionInfo` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L274)
> Подготовка транзакции для отправки. Возвращает сигнатуры и данные о транзакции.

**Параметры:** 

**- `chain_info`: `Optional[dict]`** - chain_info, полученный от блокчейна. Если не передан, то будет получен из блокчейна. Если отправляется много транзакций, имеет смысл получить эти данные 1 раз, вместо того чтобы получать при каждой отправке транзакции.

**- `lib_info`: `Optional[dict]`** - lib_info, полученный от блокчейна. Если не передан, то будет получен из блокчейна. Если отправляется много транзакций, имеет смысл получить эти данные 1 раз, вместо того чтобы получать при каждой отправке транзакции.

**- `expiration`: `Optional[int]`** - Время действия транзакции в секундах, по умолчанию 3 минуты.

### _func_ `push( data: TransactionInfo = {}, expiration = 180 )` -> `dict` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L274)
> Отправка транзакции.

**Параметры:** 

**- `data`: `Optional[TransactionInfo]`** - Данные полученные из функции `prepare_trx()`. Если не указаны будут получены новые. 

**- `expiration`: `Optional[int]`** - Время действия транзакции в секундах, по умолчанию 3 минуты.

### _property_ `client`: `Client`
> Клиент, от которого была создана транзакция.

### _property_ `actions`: `List[Action]`
> Список `Action's`, которые входят в транзакцию.

---

## _class_ `litewax.clients.MultiClient( private_keys: list = [], cookies: list = [], clients: List[Client] = [], node: str='https://wax.greymass.com' )` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L355)
> Мульти-клиент для взаимодействия с блокчейном. Принимает приватные ключи, куки и уже существующие объекты `Client`

_Интерфейс схож с `Client`_

**Параметры:** 

**- `private_keys`: `Optional[List[str]]`** - Приватные ключи.

**- `cookies`: `Optional[List[str]]`** - token_session с сайта `Wax Cloud Wallet`.

**- `clients`: `Optional[List[Client]]`** - Объекты `Client`.

**- `node`: `str`** - Ссылка на ноду, через которую клиент будет обращаться к блокчейну. По умолчанию 'https://wax.greymass.com'.

### _func_ `change_node( node: str )` -> `None` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py#L426)
> Смена ноды на всех клиентах.

**Параметры:** 

**- `node`: `str`** - Ссылка на ноду.

### _func_ `sign( trx: bytearray, whitelist: List[str] = [], chain_id: str = "" )` -> `list` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/baseclients.py#L454)
> Подпись транзакции с каждого аккаунта, который занесен в whitelist. Возвращает список сигнатур.

**Параметры:**

**- `trx`: `bytearray`** - Транзакция в виде списка байтов.

**- `whitelist`: `List[str]`** - Список аккаунтов, с которых нужно подписать транзакцию.

**- `chain_id`: `str`** - chaid_id. Если не указан, будет получен с блокчейна.

### _func_ `Transaction( *actions )` -> `litewax.MultiTransaction` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L486)
> Создание транзакции. Как аргументы перечисляются `Action's` которые были созданы с помощью функции `Contract`.

**Параметры:** 

**- `*actions`: `List[Action]`** - Список `Action` для добавления в транзакцию.

### _property_ `clients`: `List[Client]`
> Список клиентов.

---

## _class_ `litewax.clients.MultiTransaction( client: Client, *actions )` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L149)
> Объект транзакции, используется для класса `MultiClient`.

**Параметры:** 

**- `client`: `MultiClient`** - Клиент от которого была создана транзакция.

**- `*actions`: `List[Action]`** - Список `Action` для добавления в транзакцию.

### _func_ `payer( payer: Union[Client, WAXPayer], permission: str = "active" )` -> `Union[MultiTransaction, AtomicHub, NeftyBlocks]` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L235)
> Установить аккаунт для оплаты цпу. Может принимать `Client`, для оплаты со своего аккаунта или WAXPayer.ATOMICHUB, WAXPayer.NEFTYBLOCKS.

**Параметры:** 

**- `payer`: `Union[Client, WAXPayer]`** - Клиент для оплаты или WAXPayer.ATOMICHUB, WAXPayer.NEFTYBLOCKS.

**- `permission`: `Optional[str]`** - permission кошелька с которого будет совершена оплата. Действует только если в payer передан объект `litewax.Client`.

### _func_ `prepare_trx( chain_info: dict = {}, lib_info: dict = {}, expiration = 180 )` -> `litewax.types.TransactionInfo` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L274)
> Подготовка транзакции для отправки. Возвращает сигнатуры и данные о транзакции.

**Параметры:** 

**- `chain_info`: `Optional[dict]`** - chain_info, полученный от блокчейна. Если не передан, то будет получен из блокчейна. Если отправляется много транзакций, имеет смысл получить эти данные 1 раз, вместо того чтобы получать при каждой отправке транзакции.

**- `lib_info`: `Optional[dict]`** - lib_info, полученный от блокчейна. Если не передан, то будет получен из блокчейна. Если отправляется много транзакций, имеет смысл получить эти данные 1 раз, вместо того чтобы получать при каждой отправке транзакции.

**- `expiration`: `Optional[int]`** - Время действия транзакции в секундах, по умолчанию 3 минуты.

### _func_ `push( data: TransactionInfo = {}, expiration = 180 )` -> `dict` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/clients.py#L274)
> Отправка транзакции.

**Параметры:** 

**- `data`: `Optional[TransactionInfo]`** - Данные полученные из функции `prepare_trx()`. Если не указаны будут получены новые. 

**- `expiration`: `Optional[int]`** - Время действия транзакции в секундах, по умолчанию 3 минуты.

### _property_ `client`: `MultiClient`
> Клиент, от которого была создана транзакция.

### _property_ `actions`: `List[Action]`
> Список `Action's`, которые входят в транзакцию.

---


# _file_ `contract.py` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/contract.py)

---

# _file_ `exceptions.py` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/exceptions.py)

---

# _file_ `nodes.py` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/nodes.py)

---

# _file_ `payers.py` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/payers.py)

---

# _file_ `types.py` [[source]](https://github.com/makarworld/litewax/blob/refactoring/litewax/types.py)

---


[comment]: # ({0ec30c22-0ec30c22})
## item.update

[comment]: # ({/0ec30c22-0ec30c22})

[comment]: # ({53e9b148-38961105})
### Descrição

`object item.update(object/array items)`

Este método permite atualizar items existentes.

::: noteclassic
Items web não podem ser atualizados via API do Zabbix.
:::

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/53e9b148-38961105})

[comment]: # ({7bdceee8-4e151fd6})
### Parâmetros

`(object/array)` Propriedades do item a serem atualizadas.

A propriedade `itemid` deve ser definida para cada item, todas as outras
propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas
as outras permanecerão inalteradas.

Além das [propriedades padrão do item](object#item), o método
aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|preprocessing|array|Opções de [pré-processamento do item](/manual/api/reference/item/object#item-preprocessing) para substituir as opções de pré-processamento atuais.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *somente leitura* para objetos herdados ou objetos descobertos|
|tags|array|[Tags do item](/manual/api/reference/item/object#item-tag).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *somente leitura* para objetos descobertos|

[comment]: # ({/7bdceee8-4e151fd6})

[comment]: # ({aefff750-aefff750})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos itens atualizados
sob a propriedade `itemids`.

[comment]: # ({/aefff750-aefff750})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({c681d7b3-5388578b})
#### Habilitando um item

Habilite um item, ou seja, defina seu status como "0".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "item.update",
    "params": {
        "itemid": "10092",
        "status": 0
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "10092"
        ]
    },
    "id": 1
}
```

[comment]: # ({/c681d7b3-5388578b})

[comment]: # ({09eff812-0bf89382})
#### Atualizar item dependente

Atualize o nome do item dependente e o ID do item mestre. Apenas dependências no mesmo host são permitidas, portanto, o item mestre e o item dependente devem ter o mesmo hostid.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "item.update",
    "params": {
        "name": "Dependent item updated name",
        "master_itemid": "25562",
        "itemid": "189019"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "189019"
        ]
    },
    "id": 1
}
```

[comment]: # ({/09eff812-0bf89382})

[comment]: # ({509fa40e-8f365363})
#### Atualizar item HTTP agent

Habilitar o recebimento de valores do item.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "item.update",
    "params": {
        "itemid": "23856",
        "allow_traps": 1
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "23856"
        ]
    },
    "id": 1
}
```

[comment]: # ({/509fa40e-8f365363})

[comment]: # ({c593b346-44f323b8})
#### Atualizando um item com pré-processamento

Atualize um item com a regra de pré-processamento de item "No intervalo".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "item.update",
    "params": {
        "itemid": "23856",
        "preprocessing": [
            {
                "type": 13,
                "params": "\n100",
                "error_handler": 1,
                "error_handler_params": ""
            }
        ]
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "23856"
        ]
    },
    "id": 1
}
```

[comment]: # ({/c593b346-44f323b8})

[comment]: # ({ebd70da6-dcfb98a0})
#### Atualizando um item de script

Atualize um item de script com um script diferente e remova parâmetros desnecessários que foram usados pelo script anterior.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "item.update",
    "params": {
        "itemid": "23865",
        "parameters": [],
        "params": "Zabbix.log(3, 'Log test');\nreturn 1;"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "23865"
        ]
    },
    "id": 1
}
```

[comment]: # ({/ebd70da6-dcfb98a0})

[comment]: # ({646fe32a-646fe32a})
### Fonte

CItem::update() em *ui/include/classes/api/services/CItem.php*.

[comment]: # ({/646fe32a-646fe32a})

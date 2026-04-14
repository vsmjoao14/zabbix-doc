[comment]: # ({a7557797-a7557797})
# trigger.update

[comment]: # ({/a7557797-a7557797})

[comment]: # ({f363309c-476a7855})
### Descrição

`object trigger.update(object/array triggers)`

Este método permite atualizar triggers existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/f363309c-476a7855})

[comment]: # ({a537f006-b918ffdf})
### Parâmetros

`(object/array)` Propriedades do trigger a serem atualizadas.

A propriedade `triggerid` deve ser definida para cada trigger, todas as outras propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão do trigger](object#trigger), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|dependencies|array|[Triggers](/manual/api/reference/trigger/object#trigger) dos quais o trigger depende.<br><br>Os triggers devem ter apenas a propriedade `triggerid` definida.|
|tags|array|[Tags do trigger](/manual/api/reference/trigger/object#trigger-tag).|

[comment]: # ({/a537f006-b918ffdf})

[comment]: # ({18d0cc04-18d0cc04})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs das triggers atualizados na propriedade `triggerids`.

[comment]: # ({/18d0cc04-18d0cc04})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({b04776c4-07c64481})
#### Habilitando um trigger

Habilite um trigger, ou seja, defina seu status como "0".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "trigger.update",
    "params": {
        "triggerid": "13938",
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
        "triggerids": [
            "13938"
        ]
    },
    "id": 1
}
```

[comment]: # ({/b04776c4-07c64481})

[comment]: # ({ccacfb9d-b2bab7ce})
#### Substituindo tags de triggers

Substitua tags para trigger.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "trigger.update",
    "params": {
        "triggerid": "13938",
        "tags": [
            {
                "tag": "service",
                "value": "{{ITEM.VALUE}.regsub(\"Service (.*) has stopped\", \"\\1\")}"
            },
            {
                "tag": "error",
                "value": ""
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
        "triggerids": [
            "13938"
        ]
    },
    "id": 1
}
```

[comment]: # ({/ccacfb9d-b2bab7ce})

[comment]: # ({38de55de-db463204})
#### Substituindo dependências

Substitua as dependências para o trigger.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "trigger.update",
    "params": {
        "triggerid": "22713",
        "dependencies": [
            {
                "triggerid": "22712"
            },
            {
                "triggerid": "22772"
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
        "triggerids": [
            "22713"
        ]
    },
    "id": 1
}
```

[comment]: # ({/38de55de-db463204})

[comment]: # ({180a8172-180a8172})
### Fonte

CTrigger::update() in *ui/include/classes/api/services/CTrigger.php*.

[comment]: # ({/180a8172-180a8172})

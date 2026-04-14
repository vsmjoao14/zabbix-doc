[comment]: # ({49f9e765-49f9e765})
# triggerprototype.create

[comment]: # ({/49f9e765-49f9e765})

[comment]: # ({641d8b86-c66bc66b})
### Descrição

`object triggerprototype.create(object/array triggerPrototypes)`

Este método permite criar novos protótipos de trigger.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/641d8b86-c66bc66b})

[comment]: # ({438d4089-e93145a6})
### Parâmetros

`(object/array)` Protótipos de trigger a serem criados.

Além das [propriedades padrão do protótipo de trigger](object#trigger-prototype), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|dependencies|array|[Triggers](/manual/api/reference/trigger/object#trigger) e [protótipos de trigger](/manual/api/reference/triggerprototype/object#trigger-prototype) dos quais o protótipo de trigger depende.<br><br>Os triggers devem ter apenas a propriedade `triggerid` definida.|
|tags|array|[Tags do protótipo de trigger](/manual/api/reference/triggerprototype/object#trigger-prototype-tag).|

[comment]: # ({/438d4089-e93145a6})

[comment]: # ({8d1f4c4d-8d1f4c4d})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos protótipos de trigger criados na propriedade `triggerids`. A ordem dos IDs retornados corresponde à ordem dos protótipos de triggers passados.

[comment]: # ({/8d1f4c4d-8d1f4c4d})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({b17d7ba1-87a61295})
#### Criando um protótipo de trigger

Crie um protótipo de trigger para detectar quando um sistema de arquivos tem menos de 20% de espaço livre em disco.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "triggerprototype.create",
    "params": {
        "description": "Free disk space is less than 20% on volume {#FSNAME}",
        "expression": "last(/Zabbix server/vfs.fs.size[{#FSNAME},pfree])<20",
        "tags": [
            {
                "tag": "volume",
                "value": "{#FSNAME}"
            },
            {
                "tag": "type",
                "value": "{#FSTYPE}"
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
            "17372"
        ]
    },
    "id": 1
}
```

[comment]: # ({/b17d7ba1-87a61295})

[comment]: # ({43cf23db-43cf23db})
### Fonte

CTriggerPrototype::create() in
*ui/include/classes/api/services/CTriggerPrototype.php*.

[comment]: # ({/43cf23db-43cf23db})

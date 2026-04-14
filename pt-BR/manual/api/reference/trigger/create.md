[comment]: # ({56486046-56486046})
# trigger.create

[comment]: # ({/56486046-56486046})

[comment]: # ({26d870f8-8efa90c6})
### Descrição

`object trigger.create(object/array triggers)`

Este método permite criar novos triggers.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/26d870f8-8efa90c6})

[comment]: # ({7065cf8d-c2c3e90f})
### Parâmetros

`(object/array)` Triggers a serem criados.

Além das [propriedades padrão do trigger](object#trigger), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|dependencies|array|[Triggers](/manual/api/reference/trigger/object#trigger) das quais o trigger depende.<br><br>Os triggers devem ter apenas a propriedade `triggerid` definida.|
|tags|array|[Tags do trigger](/manual/api/reference/trigger/object#trigger-tag).|

[comment]: # ({/7065cf8d-c2c3e90f})

[comment]: # ({4938d22d-4938d22d})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs das triggers criados na propriedade `triggerids`. A ordem dos IDs retornados corresponde à ordem das triggers passadas.

[comment]: # ({/4938d22d-4938d22d})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({2f765aa4-f57689d3})
#### Criando um trigger

Crie dois triggers, cada um dependendo de outro trigger.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "trigger.create",
    "params": [
        {
            "description": "Processor load is too high on {HOST.NAME}",
            "expression": "last(/Linux server/system.cpu.load[percpu,avg1])>5",
            "dependencies": [
                {
                    "triggerid": "17367"
                }
            ]
        },
        {
            "description": "Service has stopped",
            "expression": "length(last(/Linux server/log[/var/log/system,Service .* has stopped]))<>0",
            "dependencies": [
                {
                    "triggerid": "17368"
                }
            ],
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
        }
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "triggerids": [
            "17369",
            "17370"
        ]
    },
    "id": 1
}
```

[comment]: # ({/2f765aa4-f57689d3})

[comment]: # ({7d49da78-7d49da78})
### Fonte

CTrigger::create() in *ui/include/classes/api/services/CTrigger.php*.

[comment]: # ({/7d49da78-7d49da78})

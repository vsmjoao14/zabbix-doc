[comment]: # ({66c5a546-66c5a546})
## host.massadd

[comment]: # ({/66c5a546-66c5a546})

[comment]: # ({d60cc608-55030171})
### Descrição

`object host.massadd(object parameters)`

Este método permite adicionar simultaneamente vários objetos relacionados a todos os hosts fornecidos.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/d60cc608-55030171})

[comment]: # ({10a236c0-c25e2be4})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos hosts a serem atualizados e os
objetos a serem adicionados a todos os hosts.

O método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|hosts|object/array|[Hosts](/manual/api/reference/host/object) a serem atualizados.<br><br>Os hosts devem ter apenas a propriedade `hostid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|groups|object/array|[Grupos de hosts](/manual/api/reference/hostgroup/object) a serem adicionados aos hosts fornecidos.<br><br>Os grupos de hosts devem ter apenas a propriedade `groupid` definida.|
|interfaces|object/array|[Interfaces de host](/manual/api/reference/hostinterface/object) a serem criadas para os hosts fornecidos.|
|macros|object/array|[Macros de usuário](/manual/api/reference/usermacro/object) a serem criadas para os hosts fornecidos.|
|templates|object/array|[Templates](/manual/api/reference/template/object) a serem vinculados aos hosts fornecidos.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.|

[comment]: # ({/10a236c0-c25e2be4})

[comment]: # ({d166b99b-d166b99b})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos hosts atualizados
sob a propriedade `hostids`.

[comment]: # ({/d166b99b-d166b99b})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({b2ef6e4f-453a1298})
#### Adicionando macros

Adicione duas novas macros a dois hosts.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.massadd",
    "params": {
        "hosts": [
            {
                "hostid": "10160"
            },
            {
                "hostid": "10167"
            }
        ],
        "macros": [
            {
                "macro": "{$TEST1}",
                "value": "MACROTEST1"
            },
            {
                "macro": "{$TEST2}",
                "value": "MACROTEST2",
                "description": "Test description"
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
        "hostids": [
            "10160",
            "10167"
        ]
    },
    "id": 1
}
```

[comment]: # ({/b2ef6e4f-453a1298})

[comment]: # ({ee23c6c9-ae4115e5})
### Veja também

-   [host.update](update)
-   [Grupo de hosts](/manual/api/reference/hostgroup/object#host-group)
-   [Template](/manual/api/reference/template/object#template)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)
-   [Interface de host](/manual/api/reference/hostinterface/object#host-interface)

[comment]: # ({/ee23c6c9-ae4115e5})

[comment]: # ({d5e419cc-d5e419cc})
### Fonte

CHost::massAdd() em *ui/include/classes/api/services/CHost.php*.

[comment]: # ({/d5e419cc-d5e419cc})

[comment]: # ({4a6b3375-4a6b3375})
## host.massupdate

[comment]: # ({/4a6b3375-4a6b3375})

[comment]: # ({0949e418-10cbc072})
### Descrição

`object host.massupdate(object parameters)`

Este método permite substituir ou remover objetos relacionados simultaneamente
e atualizar propriedades em vários hosts.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/0949e418-10cbc072})

[comment]: # ({472b2d62-6d664071})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos hosts a serem atualizados e as propriedades que devem ser atualizadas.

Além das [propriedades padrão do host](object#host), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|hosts|object/array|[Hosts](/manual/api/reference/host/object) a serem atualizados.<br><br>Os hosts devem ter apenas a propriedade `hostid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|groups|object/array|[Grupos de hosts](/manual/api/reference/hostgroup/object) para substituir os grupos de hosts atuais aos quais os hosts pertencem.<br><br>Os grupos de hosts devem ter apenas a propriedade `groupid` definida.|
|interfaces|object/array|[Interfaces de host](/manual/api/reference/hostinterface/object) para substituir as interfaces de host atuais nos hosts fornecidos.|
|inventory|object|Propriedades do [Inventário do host](/manual/api/reference/host/object#host-inventory).<br><br>O modo de inventário do host não pode ser atualizado usando o parâmetro `inventory`, use `inventory_mode` em vez disso.|
|macros|object/array|[Macros de usuário](/manual/api/reference/usermacro/object) para substituir as macros de usuário atuais nos hosts fornecidos.|
|templates|object/array|[Templates](/manual/api/reference/template/object) para substituir os templates atualmente vinculados nos hosts fornecidos.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.|
|templates\_clear|object/array|[Templates](/manual/api/reference/template/object) para desvincular e limpar dos hosts fornecidos.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.|

[comment]: # ({/472b2d62-6d664071})

[comment]: # ({d166b99b-d166b99b})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos hosts atualizados
sob a propriedade `hostids`.

[comment]: # ({/d166b99b-d166b99b})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({61c256df-4a8d8b94})
#### Habilitando múltiplos hosts

Habilite o monitoramento de dois hosts, ou seja, defina seu status como "0".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.massupdate",
    "params": {
        "hosts": [
            {
                "hostid": "69665"
            },
            {
                "hostid": "69666"
            }
        ],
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
        "hostids": [
            "69665",
            "69666"
        ]
    },
    "id": 1
}
```

[comment]: # ({/61c256df-4a8d8b94})

[comment]: # ({fd067297-4b09fb40})
### Veja também

-   [host.update](update)
-   [host.massadd](massadd)
-   [host.massremove](massremove)
-   [Grupo de host](/manual/api/reference/hostgroup/object#host-group)
-   [Template](/manual/api/reference/template/object#host-group)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)
-   [Interface de host](/manual/api/reference/hostinterface/object#host-interface)

[comment]: # ({/fd067297-4b09fb40})

[comment]: # ({ad74e98b-ad74e98b})
### Fonte

CHost::massUpdate() em *ui/include/classes/api/services/CHost.php*.

[comment]: # ({/ad74e98b-ad74e98b})

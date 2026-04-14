[comment]: # ({c07c9092-c07c9092})
# hostgroup.massupdate

[comment]: # ({/c07c9092-c07c9092})

[comment]: # ({fb4e6f8d-0ec0a392})
### Descrição

`object hostgroup.massupdate(object parameters)`

Este método permite substituir hosts e templates pelos especificados em vários grupos de hosts.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/fb4e6f8d-0ec0a392})

[comment]: # ({1ef1d2cf-d4028a54})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos grupos de hosts a serem atualizados
e os objetos que devem ser atualizados.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groups|object/array|[Grupos de hosts](/manual/api/reference/hostgroup/object) a serem atualizados.<br><br>Os grupos de hosts devem ter apenas a propriedade `groupid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|hosts|object/array|[Hosts](/manual/api/reference/host/object) para substituir os hosts atuais nos grupos de hosts fornecidos.<br>Todos os outros hosts, exceto os mencionados, serão excluídos dos grupos de hosts.<br>Hosts descobertos não serão afetados.<br><br>Os hosts devem ter apenas a propriedade `hostid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/1ef1d2cf-d4028a54})

[comment]: # ({736f3b05-736f3b05})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host atualizado
grupos sob a propriedade `groupids`.

[comment]: # ({/736f3b05-736f3b05})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({aff1f6e2-b4adf299})
#### Substituindo hosts em um grupo de hosts

Substitua todos os hosts em um grupo de hosts pelos hosts mencionados.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostgroup.massupdate",
    "params": {
        "groups": [
            {
                "groupid": "6"
            }
        ],
        "hosts": [
            {
                "hostid": "30050"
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
        "groupids": [
            "6",
        ]
    },
    "id": 1
}
```

[comment]: # ({/aff1f6e2-b4adf299})

[comment]: # ({5e0375b3-a1410648})
### Veja também

-   [hostgroup.update](update)
-   [hostgroup.massadd](massadd)
-   [Host](/manual/api/reference/host/object#host)

[comment]: # ({/5e0375b3-a1410648})

[comment]: # ({243072aa-243072aa})
### Fonte

CHostGroup::massUpdate() em
*ui/include/classes/api/services/CHostGroup.php*.

[comment]: # ({/243072aa-243072aa})

[comment]: # ({6a96957a-6a96957a})
## hostgroup.delete

[comment]: # ({/6a96957a-6a96957a})

[comment]: # ({849053ec-3c7f9c00})
### Descrição

`object hostgroup.delete(array hostGroupIds)`

Este método permite excluir grupos de hosts.

Um grupo de hosts não pode ser excluído se:

-   ele contiver hosts que pertencem apenas a este grupo;
-   ele estiver marcado como interno;
-   ele for usado por um protótipo de host;
-   ele for usado em um script global;
-   ele for usado em uma condição de correlação.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para obter mais informações.
:::

[comment]: # ({/849053ec-3c7f9c00})

[comment]: # ({af1f0187-af1f0187})
### Parâmetros

`(array)` IDs dos grupos de hosts a serem excluídos.

[comment]: # ({/af1f0187-af1f0187})

[comment]: # ({288daefc-288daefc})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host excluído
grupos sob a propriedade `groupids`.

[comment]: # ({/288daefc-288daefc})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({4122f4d9-a6d8d11e})
#### Excluindo vários grupos de hosts

Exclua dois grupos de hosts.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostgroup.delete",
    "params": [
        "107824",
        "107825"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "groupids": [
            "107824",
            "107825"
        ]
    },
    "id": 1
}
```

[comment]: # ({/4122f4d9-a6d8d11e})

[comment]: # ({f496d50e-f496d50e})
### Fonte

CHostGroup::delete() in
*ui/include/classes/api/services/CHostGroup.php*.

[comment]: # ({/f496d50e-f496d50e})

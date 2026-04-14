[comment]: # ({c40e8cd1-c40e8cd1})
# usergroup.create

[comment]: # ({/c40e8cd1-c40e8cd1})

[comment]: # ({dc850738-c74b5711})
### Descrição

`object usergroup.create(object/array userGroups)`

Este método permite criar novos grupos de usuários.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/dc850738-c74b5711})

[comment]: # ({477f57f2-3b20a75b})
### Parâmetros

`(object/array)` Grupos de usuários a serem criados.

Além das [propriedades padrão do grupo de usuários](object#user-group), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|hostgroup_rights|object/array|[Permissões](/manual/api/reference/usergroup/object#permission) de grupo de host a serem atribuídas ao grupo de usuários.|
|templategroup_rights|object/array|[Permissões](/manual/api/reference/usergroup/object#permission) de grupo de template a serem atribuídas ao grupo de usuários.|
|tag\_filters|array|[Permissões baseadas em tags](/manual/api/reference/usergroup/object#tag-based-permission) a serem atribuídas ao grupo de usuários.|
|users|object/array|[Usuários](/manual/api/reference/user/object) a serem adicionados ao grupo de usuários.<br><br>O usuário deve ter apenas a propriedade `userid` definida.|
|rights<br>(obsoleto)|object/array|Este parâmetro está obsoleto, por favor, use `hostgroup_rights` ou `templategroup_rights`.<br>[Permissões](/manual/api/reference/usergroup/object#permission) a serem atribuídas ao grupo de usuários.|

[comment]: # ({/477f57f2-3b20a75b})

[comment]: # ({fdefaa5d-19e4f0cc})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos grupos de usuários criados na propriedade `usrgrpids`.
A ordem dos IDs retornados corresponde à ordem dos grupos de usuários passados.

[comment]: # ({/fdefaa5d-19e4f0cc})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({b48de358-61abd39a})
#### Criando um grupo de usuários

Crie um grupo de usuários *Operation managers* com acesso negado ao grupo de hosts "2" e adicione um usuário a ele.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usergroup.create",
    "params": {
        "name": "Operation managers",
        "hostgroup_rights": {
            "id": "2",
            "permission": 0
        },
        "users": [
            {
                "userid": "12"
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
        "usrgrpids": [
            "20"
        ]
    },
    "id": 1
}
```

[comment]: # ({/b48de358-61abd39a})

[comment]: # ({d5c7ed4f-d5c7ed4f})
### Veja também

-   [Permissão](object#permission)

[comment]: # ({/d5c7ed4f-d5c7ed4f})

[comment]: # ({fc4ed96c-2d7f8c71})
### Fonte

CUserGroup::create() em *ui/include/classes/api/services/CUserGroup.php*.

[comment]: # ({/fc4ed96c-2d7f8c71})

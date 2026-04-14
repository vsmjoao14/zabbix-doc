[comment]: # ({7e2bc778-7e2bc778})
# usergroup.delete

[comment]: # ({/7e2bc778-7e2bc778})

[comment]: # ({849042c4-c1ef47a5})
### Descrição

`object usergroup.delete(array userGroupIds)`

Este método permite excluir grupos de usuários.

::: noteimportant
O grupo de usuários [Desprovisioned](/manual/web_interface/frontend_sections/users/authentication#configuration)
(o grupo de usuários especificado para `disabled_usrgrpid` em [Authentication](/manual/api/reference/authentication/object)) não pode ser excluído.
:::

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/849042c4-c1ef47a5})

[comment]: # ({22b6416d-22b6416d})
### Parâmetros
  
`(array)` IDs dos grupos de usuários a serem excluídos.

[comment]: # ({/22b6416d-22b6416d})

[comment]: # ({dde57d64-dde57d64})
### Valores de retorno
  
`(object)` Retorna um objeto contendo os IDs dos grupos de usuários excluídos sob a propriedade `usrgrpids`.

[comment]: # ({/dde57d64-dde57d64})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({0572824b-156418d8})
#### Excluindo vários grupos de usuários

Exclua dois grupos de usuários.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usergroup.delete",
    "params": [
        "20",
        "21"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "usrgrpids": [
            "20",
            "21"
        ]
    },
    "id": 1
}
```

[comment]: # ({/0572824b-156418d8})

[comment]: # ({9a88f22f-9a88f22f})
### Fonte

CUserGroup::delete() in
*ui/include/classes/api/services/CUserGroup.php*.

[comment]: # ({/9a88f22f-9a88f22f})

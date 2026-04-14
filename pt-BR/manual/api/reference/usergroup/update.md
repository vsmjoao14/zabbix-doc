[comment]: # ({9d4a1084-9d4a1084})
# usergroup.update

[comment]: # ({/9d4a1084-9d4a1084})

[comment]: # ({e2d33943-9fdfde6c})
### Descrição

`object usergroup.update(object/array userGroups)`

Este método permite atualizar grupos de usuários existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/e2d33943-9fdfde6c})

[comment]: # ({d9b9cc37-93a5d635})
### Parâmetros

`(object/array)` Propriedades do grupo de usuários a serem atualizadas.

A propriedade `usrgrpid` deve ser definida para cada grupo de usuários, todas as outras propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão do grupo de usuários](object#user-group), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|hostgroup_rights|object/array|[Permissões](/manual/api/reference/usergroup/object#permission) do grupo de hosts para substituir as permissões atuais atribuídas ao grupo de usuários.|
|templategroup_rights|object/array|[Permissões](/manual/api/reference/usergroup/object#permission) do grupo de templates para substituir as permissões atuais atribuídas ao grupo de usuários.|
|tag\_filters|array|[Permissões baseadas em tags](/manual/api/reference/usergroup/object#tag-based-permission) para substituir as permissões atuais atribuídas ao grupo de usuários.|
|users|object/array|[Usuários](/manual/api/reference/user/create) para substituir os usuários atuais atribuídos ao grupo de usuários.<br><br>O usuário deve ter apenas a propriedade `userid` definida.|
|rights<br>(obsoleto)|object/array|Este parâmetro está obsoleto, por favor, use `hostgroup_rights` ou `templategroup_rights`.<br>[Permissões](/manual/api/reference/usergroup/object#permission) a serem atribuídas ao grupo de usuários.|

[comment]: # ({/d9b9cc37-93a5d635})

[comment]: # ({c04afd7f-c04afd7f})
### Valores de retorno
  
`(object)` Retorna um objeto contendo os IDs dos grupos de usuários atualizados sob a propriedade `usrgrpids`.

[comment]: # ({/c04afd7f-c04afd7f})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({4234cf5e-e1a75e7b})
#### Habilitando um grupo de usuários e atualizando permissões

Habilite um grupo de usuários e forneça acesso de leitura e gravação para ele aos grupos de hosts "2" e "4".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usergroup.update",
    "params": {
        "usrgrpid": "17",
        "users_status": "0",
        "hostgroup_rights": [
            {
                "id": "2",
                "permission": 3
            },
            {
                "id": "4",
                "permission": 3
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
            "17"
        ]
    },
    "id": 1
}
```

[comment]: # ({/4234cf5e-e1a75e7b})

[comment]: # ({d5c7ed4f-d5c7ed4f})
### Veja também
  
- [Permissão](object#permission)

[comment]: # ({/d5c7ed4f-d5c7ed4f})

[comment]: # ({09e213c5-09e213c5})
### Fonte

CUserGroup::update() in
*ui/include/classes/api/services/CUserGroup.php*.

[comment]: # ({/09e213c5-09e213c5})

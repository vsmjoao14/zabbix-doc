[comment]: # ({259f747f-259f747f})
# hostgroup.update

[comment]: # ({/259f747f-259f747f})

[comment]: # ({44386689-32bf01b5})
### Descrição

`object hostgroup.update(object/array hostGroups)`

Este método permite atualizar grupos de hosts existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/44386689-32bf01b5})

[comment]: # ({08b4f97b-9c20e34d})
### Parâmetros

`(object/array)` [Propriedades do grupo de hosts](object#host-group) a serem
atualizadas.

A propriedade `groupid` deve ser definida para cada grupo de hosts, todas as outras
propriedades são opcionais. Somente as propriedades fornecidas serão atualizadas, todas
as outras permanecerão inalteradas.

[comment]: # ({/08b4f97b-9c20e34d})

[comment]: # ({736f3b05-736f3b05})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host atualizado
grupos sob a propriedade `groupids`.

[comment]: # ({/736f3b05-736f3b05})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({f2ceab2e-a296ad88})
#### Renomeando um grupo de hosts

Renomeie um grupo de hosts para "Linux hosts".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostgroup.update",
    "params": {
        "groupid": "7",
        "name": "Linux hosts"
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
            "7"
        ]
    },
    "id": 1
}
```

[comment]: # ({/f2ceab2e-a296ad88})

[comment]: # ({b75d89b4-b75d89b4})
### Fonte

CHostGroup::update() em
*ui/include/classes/api/services/CHostGroup.php*.

[comment]: # ({/b75d89b4-b75d89b4})

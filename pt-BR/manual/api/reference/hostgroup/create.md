[comment]: # ({5ebe3ff8-5ebe3ff8})
## hostgroup.create

[comment]: # ({/5ebe3ff8-5ebe3ff8})

[comment]: # ({0a562b4e-06c5b0b6})
### Descrição

`object hostgroup.create(object/array hostGroups)`

Este método permite criar novos grupos de hosts.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/0a562b4e-06c5b0b6})

[comment]: # ({d4dbea88-7c6d41ff})
### Parâmetros

`(object/array)` Grupos de hosts a serem criados.

O método aceita grupos de hosts
com as [propriedades padrão do grupo de hosts](object#host-group).

[comment]: # ({/d4dbea88-7c6d41ff})

[comment]: # ({e3c164f1-e3c164f1})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host criado
grupos sob a propriedade `groupids`. A ordem dos IDs retornados
corresponde à ordem dos grupos de hosts passados.

[comment]: # ({/e3c164f1-e3c164f1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({f82f8eea-37cc26c2})
#### Criando um grupo de hosts

Crie um grupo de hosts chamado "Linux servers".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostgroup.create",
    "params": {
        "name": "Linux servers"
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
            "107819"
        ]
    },
    "id": 1
}
```

[comment]: # ({/f82f8eea-37cc26c2})

[comment]: # ({df4dc6d7-df4dc6d7})
### Fonte

CHostGroup::create() em
*ui/include/classes/api/services/CHostGroup.php*.

[comment]: # ({/df4dc6d7-df4dc6d7})

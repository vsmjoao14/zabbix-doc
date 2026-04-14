[comment]: # ({0c2aa75d-cb1e13cf})
# proxygroup.create

[comment]: # ({/0c2aa75d-cb1e13cf})

[comment]: # ({6640b733-38bb2f4e})
### Descrição

`object proxygroup.create(object/array proxyGroups)`

Este método permite criar novos grupos de proxy.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/6640b733-38bb2f4e})

[comment]: # ({613c6911-3692832e})
### Parâmetros

`(object/array)` Grupos de proxy a serem criados.

O método aceita grupos de proxy com as [propriedades padrão de grupo de proxy](object#proxy-group).

[comment]: # ({/613c6911-3692832e})

[comment]: # ({30cd480a-c9b95d36})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos grupos de proxy criados na propriedade `proxy_groupids`.
A ordem dos IDs retornados corresponde à ordem dos grupos de proxy passados.

[comment]: # ({/30cd480a-c9b95d36})

[comment]: # ({b41637d2-38fb38c0})
### Exemplos

[comment]: # ({/b41637d2-38fb38c0})

[comment]: # ({a22537d5-99ceee0d})
#### Criar um grupo de proxy

Crie um grupo de proxy com configurações personalizadas.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "proxygroup.create",
    "params": {
        "name": "Proxy group",
        "failover_delay": "5m",
        "min_online": "10"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "proxy_groupids": [
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/a22537d5-99ceee0d})

[comment]: # ({9ab61d82-c4815acc})
### Fonte

CProxyGroup::create() em *ui/include/classes/api/services/CProxyGroup.php*.

[comment]: # ({/9ab61d82-c4815acc})

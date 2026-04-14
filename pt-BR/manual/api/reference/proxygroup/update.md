[comment]: # ({850d1726-83f0ea96})
# proxygroup.update

[comment]: # ({/850d1726-83f0ea96})

[comment]: # ({903693d4-ce64ed19})
### Descrição

`object proxygroup.update(object/array proxyGroups)`

Este método permite atualizar grupos de proxy existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/903693d4-ce64ed19})

[comment]: # ({cbe2e374-762c7ff6})
### Parâmetros

`(object/array)` Propriedades do grupo de proxy a serem atualizadas.

A propriedade `proxy_groupid` deve ser definida para cada grupo de proxy, todas as outras propriedades são opcionais. Apenas as propriedades passadas
serão atualizadas, todas as outras permanecerão inalteradas.

O método aceita grupos de proxy com as [propriedades padrão do grupo de proxy](object#proxy-group).

[comment]: # ({/cbe2e374-762c7ff6})

[comment]: # ({60d5cab4-1ce1a817})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos grupos de proxy atualizados na propriedade `proxy_groupids`.

[comment]: # ({/60d5cab4-1ce1a817})

[comment]: # ({b41637d2-b7697345})
### Exemplos

[comment]: # ({/b41637d2-b7697345})

[comment]: # ({9b9752b5-fe2867f2})
#### Alterar o número mínimo de proxies online

Altere o número mínimo de proxies online necessários para que o grupo esteja online.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "proxygroup.update",
    "params": {
        "proxy_groupid": "5",
        "min_online": "3"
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

[comment]: # ({/9b9752b5-fe2867f2})

[comment]: # ({6117ba34-244e0b58})
### Fonte

CProxyGroup::update() em *ui/include/classes/api/services/CProxyGroup.php*.

[comment]: # ({/6117ba34-244e0b58})

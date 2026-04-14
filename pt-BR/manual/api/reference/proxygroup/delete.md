[comment]: # ({15323fb3-3167b042})
# proxygroup.delete

[comment]: # ({/15323fb3-3167b042})

[comment]: # ({0b44d3d2-2d6036ba})
### Descrição

`object proxygroup.delete(array proxyGroupIds)`

Este método permite excluir grupos de proxy.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/0b44d3d2-2d6036ba})

[comment]: # ({51194c63-f0765789})
### Parâmetros

`(array)` IDs dos grupos de proxy a serem excluídos.

[comment]: # ({/51194c63-f0765789})

[comment]: # ({caf9ac25-b11b4fc8})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos grupos de proxy excluídos na propriedade `proxy_groupids`.

[comment]: # ({/caf9ac25-b11b4fc8})

[comment]: # ({b41637d2-808ae123})
### Exemplos

[comment]: # ({/b41637d2-808ae123})

[comment]: # ({ab53f545-4a545501})
#### Excluir vários grupos de proxy

Exclua dois grupos de proxy.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "proxygroup.delete",
    "params": [
        "5",
        "10"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "proxy_groupids": [
            "5",
            "10"
        ]
    },
    "id": 1
}
```

[comment]: # ({/ab53f545-4a545501})

[comment]: # ({5898f959-5539974b})
### Fonte

CProxyGroup::delete() em *ui/include/classes/api/services/CProxyGroup.php*.

[comment]: # ({/5898f959-5539974b})

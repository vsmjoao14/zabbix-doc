[comment]: # ({226837df-226837df})
# proxy.delete

[comment]: # ({/226837df-226837df})

[comment]: # ({85f8cc0f-a16e4b7f})
### Descrição

`object proxy.delete(array proxies)`

Este método permite excluir proxies.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para obter mais informações.
:::

[comment]: # ({/85f8cc0f-a16e4b7f})

[comment]: # ({0c678a75-0c678a75})
### Parâmetros

`(array)` IDs de proxies a serem excluídos.

[comment]: # ({/0c678a75-0c678a75})

[comment]: # ({6700a9c1-426b06a5})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos proxies excluídos na propriedade `proxyids`.

[comment]: # ({/6700a9c1-426b06a5})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({904632f5-dcfc3683})
#### Excluir múltiplos proxies

Exclua dois proxies.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "proxy.delete",
    "params": [
        "10286",
        "10285"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "proxyids": [
            "10286",
            "10285"
        ]
    },
    "id": 1
}
```

[comment]: # ({/904632f5-dcfc3683})

[comment]: # ({4dd75afc-4dd75afc})
### Fonte

CProxy::delete() in *ui/include/classes/api/services/CProxy.php*.

[comment]: # ({/4dd75afc-4dd75afc})

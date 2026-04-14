[comment]: # ({293a482d-293a482d})
# discoveryrule.delete

[comment]: # ({/293a482d-293a482d})

[comment]: # ({e3f7b3a0-1760a96c})
### Descrição

`object discoveryrule.delete(array lldRuleIds)`

Este método permite excluir regras de LLD.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para obter mais informações.
:::

[comment]: # ({/e3f7b3a0-1760a96c})

[comment]: # ({27340eaa-27340eaa})
### Parâmetros

`(array)` IDs das regras LLD a serem excluídas.

[comment]: # ({/27340eaa-27340eaa})

[comment]: # ({36803485-ae1ac187})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs das regras LLD excluídas
na propriedade `ruleids`.

[comment]: # ({/36803485-ae1ac187})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({a2d19e6d-98660baf})
#### Excluindo várias regras de LLD

Exclua duas regras de LLD.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "discoveryrule.delete",
    "params": [
        "27665",
        "27668"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "ruleids": [
            "27665",
            "27668"
        ]
    },
    "id": 1
}
```

[comment]: # ({/a2d19e6d-98660baf})

[comment]: # ({76a51bc0-76a51bc0})
### Fonte

CDiscoveryRule::delete() in
*ui/include/classes/api/services/CDiscoveryRule.php*.

[comment]: # ({/76a51bc0-76a51bc0})

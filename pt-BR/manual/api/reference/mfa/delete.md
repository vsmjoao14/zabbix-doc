[comment]: # ({50bd85c3-1bd3a3e7})
# mfa.delete

[comment]: # ({/50bd85c3-1bd3a3e7})

[comment]: # ({bca17295-1181376c})
### Descrição

`object mfa.delete(array mfaids)`

Este método permite excluir métodos MFA.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/bca17295-1181376c})

[comment]: # ({88b5e06a-af24f7d3})
### Parâmetros

`(array)` IDs dos métodos MFA a serem excluídos.

[comment]: # ({/88b5e06a-af24f7d3})

[comment]: # ({c5d814df-77911e4e})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos métodos MFA excluídos na propriedade `mfaids`.

[comment]: # ({/c5d814df-77911e4e})

[comment]: # ({b41637d2-1f534df2})
### Exemplos

[comment]: # ({/b41637d2-1f534df2})

[comment]: # ({af5bb4e5-f8dd21c2})
#### Excluindo métodos MFA

Exclua um método MFA.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "mfa.delete",
    "params": [
        "2"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "mfaids": [
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/af5bb4e5-f8dd21c2})

[comment]: # ({360af830-7d786af5})
### Fonte

CMfa::delete() em *ui/include/classes/api/services/CMfa.php*.

[comment]: # ({/360af830-7d786af5})

[comment]: # ({ceca660a-ceca660a})
# script.delete

[comment]: # ({/ceca660a-ceca660a})

[comment]: # ({ad3a6f0d-db451e99})
### Descrição

`object script.delete(array scriptIds)`

Este método permite excluir scripts.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/ad3a6f0d-db451e99})

[comment]: # ({17e2e442-17e2e442})
### Parâmetros

`(array)` IDs dos scripts a serem excluídos.

[comment]: # ({/17e2e442-17e2e442})

[comment]: # ({64908342-64908342})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos scripts excluídos na propriedade `scriptids`.

[comment]: # ({/64908342-64908342})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({7b361f53-8184d373})
#### Excluir vários scripts

Exclua dois scripts.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "script.delete",
    "params": [
        "3",
        "4"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "scriptids": [
            "3",
            "4"
        ]
    },
    "id": 1
}
```

[comment]: # ({/7b361f53-8184d373})

[comment]: # ({ccc98e5e-ccc98e5e})
### Fonte

CScript::delete() in *ui/include/classes/api/services/CScript.php*.

[comment]: # ({/ccc98e5e-ccc98e5e})

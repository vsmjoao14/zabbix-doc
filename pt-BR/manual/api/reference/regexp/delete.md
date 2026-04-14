[comment]: # ({c073dc7d-c073dc7d})
# regexp.delete

[comment]: # ({/c073dc7d-c073dc7d})

[comment]: # ({1b074d0b-702ce926})
### Descrição

`object regexp.delete(array regexpids)`

Este método permite excluir expressões regulares globais.

::: noteclassic
Este método está disponível apenas para tipos de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/1b074d0b-702ce926})

[comment]: # ({99c30c43-99c30c43})
### Parâmetros

`(array)` IDs das expressões regulares a serem excluídas.

[comment]: # ({/99c30c43-99c30c43})

[comment]: # ({b583665a-b583665a})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs das expressões regulares excluídas sob a propriedade `regexpids`

[comment]: # ({/b583665a-b583665a})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({6f2cf24a-13da0716})
#### Excluindo várias expressões regulares globais.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "regexp.delete",
    "params": [
        "16",
        "17"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "regexpids": [
            "16",
            "17"
        ]
    },
    "id": 1
}
```

[comment]: # ({/6f2cf24a-13da0716})

[comment]: # ({e0390136-e0390136})
### Fonte

CRegexp::delete() in *ui/include/classes/api/services/CRegexp.php*.

[comment]: # ({/e0390136-e0390136})

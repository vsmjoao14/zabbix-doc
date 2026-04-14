[comment]: # ({629f1e7c-629f1e7c})
# httptest.delete

[comment]: # ({/629f1e7c-629f1e7c})

[comment]: # ({af6afc07-67a29a65})
### Descrição

`object httptest.delete(array webScenarioIds)`

Este método permite excluir cenários web.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/af6afc07-67a29a65})

[comment]: # ({16d66a94-16d66a94})
### Parâmetros

`(array)` IDs dos cenários Web a serem excluídos.

[comment]: # ({/16d66a94-16d66a94})

[comment]: # ({fd0832d6-fd0832d6})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos cenários da web 
excluídos na propriedade `httptestids`.

[comment]: # ({/fd0832d6-fd0832d6})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({1f0b85e9-4924488e})
#### Excluindo vários cenários web

Exclua dois cenários web.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "httptest.delete",
    "params": [
        "2",
        "3"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "httptestids": [
            "2",
            "3"
        ]
    },
    "id": 1
}
```

[comment]: # ({/1f0b85e9-4924488e})

[comment]: # ({0ba69a51-0ba69a51})
### Fonte

CHttpTest::delete() in *ui/include/classes/api/services/CHttpTest.php*.

[comment]: # ({/0ba69a51-0ba69a51})

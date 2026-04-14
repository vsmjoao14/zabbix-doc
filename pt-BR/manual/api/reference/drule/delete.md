[comment]: # ({f125871b-f125871b})
# drule.delete

[comment]: # ({/f125871b-f125871b})

[comment]: # ({88b5ebf1-2430e072})
### Descrição

`object drule.delete(array discoveryRuleIds)`

Este método permite excluir regras de descoberta.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/88b5ebf1-2430e072})

[comment]: # ({5b654054-5b654054})
### Parâmetros

`(array)` IDs das regras de descoberta a serem excluídas.

[comment]: # ({/5b654054-5b654054})

[comment]: # ({35b8a89c-35b8a89c})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs da descoberta excluída
regras sob a propriedade `druleids`.

[comment]: # ({/35b8a89c-35b8a89c})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({615d2e2f-4df0ae86})
#### Excluir várias regras de descoberta

Exclua duas regras de descoberta.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "drule.delete",
    "params": [
        "4",
        "6"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "druleids": [
            "4",
            "6"
        ]
    },
    "id": 1
}
```

[comment]: # ({/615d2e2f-4df0ae86})

[comment]: # ({89517129-89517129})
### Fonte

CDRule::delete() in *ui/include/classes/api/services/CDRule.php*.

[comment]: # ({/89517129-89517129})

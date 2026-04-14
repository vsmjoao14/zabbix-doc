[comment]: # ({cd0e20e4-cd0e20e4})
# item.delete

[comment]: # ({/cd0e20e4-cd0e20e4})

[comment]: # ({f4397773-16951644})
### Descrição

`object item.delete(array itemIds)`

Este método permite excluir items.

::: noteclassic
Items web não podem ser excluídos via API do Zabbix.
:::

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/f4397773-16951644})

[comment]: # ({3574199c-3574199c})
### Parâmetros

`(array)` IDs dos itens a serem excluídos.

[comment]: # ({/3574199c-3574199c})

[comment]: # ({b676662e-b676662e})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos itens excluídos
sob a propriedade `itemids`.

[comment]: # ({/b676662e-b676662e})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({a2035228-92fe5da6})
#### Excluindo múltiplos items

Exclua dois items.<br>
Items dependentes e protótipos de item são removidos automaticamente se o item mestre for excluído.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "item.delete",
    "params": [
        "22982",
        "22986"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "22982",
            "22986"
        ]
    },
    "id": 1
}
```

[comment]: # ({/a2035228-92fe5da6})

[comment]: # ({4c7d30be-4c7d30be})
### Fonte

CItem::delete() em *ui/include/classes/api/services/CItem.php*.

[comment]: # ({/4c7d30be-4c7d30be})

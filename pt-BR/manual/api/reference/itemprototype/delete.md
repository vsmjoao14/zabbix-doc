[comment]: # ({1b9515ab-1b9515ab})
# itemprototype.delete

[comment]: # ({/1b9515ab-1b9515ab})

[comment]: # ({88b4accc-ee2fdfa0})
### Descrição

`object itemprototype.delete(array itemPrototypeIds)`

Este método permite excluir protótipos de item.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/88b4accc-ee2fdfa0})

[comment]: # ({7755a7b3-7755a7b3})
### Parâmetros

`(array)` IDs dos protótipos de itens a serem excluídos.

[comment]: # ({/7755a7b3-7755a7b3})

[comment]: # ({db63ca62-db63ca62})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do item excluído
protótipos sob a propriedade `prototypeids`.

[comment]: # ({/db63ca62-db63ca62})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({f3f0bac3-0c135019})
#### Excluindo múltiplos protótipos de item

Exclua dois protótipos de item.<br>
Protótipos de item dependentes são removidos automaticamente se o item mestre ou o protótipo de item for excluído.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "itemprototype.delete",
    "params": [
        "27352",
        "27356"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "prototypeids": [
            "27352",
            "27356"
        ]
    },
    "id": 1
}
```

[comment]: # ({/f3f0bac3-0c135019})

[comment]: # ({8cee4f1f-8cee4f1f})
### Fonte

CItemPrototype::delete() in
*ui/include/classes/api/services/CItemPrototype.php*.

[comment]: # ({/8cee4f1f-8cee4f1f})

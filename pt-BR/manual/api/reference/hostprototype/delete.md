[comment]: # ({8f15992f-8f15992f})
# hostprototype.delete

[comment]: # ({/8f15992f-8f15992f})

[comment]: # ({7dc64059-f7c792a6})
### Descrição

`object hostprototype.delete(array hostPrototypeIds)`

Este método permite excluir protótipos de host.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/7dc64059-f7c792a6})

[comment]: # ({65284f99-65284f99})
### Parâmetros

`(array)` IDs dos protótipos de host a serem excluídos.

[comment]: # ({/65284f99-65284f99})

[comment]: # ({78e6f07c-78e6f07c})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host excluído
protótipos sob a propriedade `hostids`.

[comment]: # ({/78e6f07c-78e6f07c})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({01ce9708-48be53a2})
#### Excluindo múltiplos protótipos de host

Exclua dois protótipos de host.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostprototype.delete",
    "params": [
        "10103",
        "10105"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "hostids": [
            "10103",
            "10105"
        ]
    },
    "id": 1
}
```

[comment]: # ({/01ce9708-48be53a2})

[comment]: # ({dd993f84-dd993f84})
### Fonte

CHostPrototype::delete() in
*ui/include/classes/api/services/CHostPrototype.php*.

[comment]: # ({/dd993f84-dd993f84})

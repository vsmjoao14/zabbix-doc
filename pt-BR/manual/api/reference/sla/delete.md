[comment]: # ({bd64f320-bf12fc32})
# sla.delete

[comment]: # ({/bd64f320-bf12fc32})

[comment]: # ({a0011f22-8ea5261f})
### Descrição

`object sla.delete(array slaids)`

Este método permite excluir entradas de SLA.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/a0011f22-8ea5261f})

[comment]: # ({a9a79673-7af05f92})
### Parâmetros

`(array)` IDs dos SLAs a serem excluídos.

[comment]: # ({/a9a79673-7af05f92})

[comment]: # ({9b9adfaa-23960c29})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos SLAs excluídos
na propriedade `slaids`.

[comment]: # ({/9b9adfaa-23960c29})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({4eeafec1-5036ec70})
#### Excluindo vários SLAs

Exclua duas entradas de SLA.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "sla.delete",
    "params": [
        "4",
        "5"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "slaids": [
            "4",
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/4eeafec1-5036ec70})

[comment]: # ({20f60157-c99e5046})
### Fonte

CSla::delete() em *ui/include/classes/api/services/CSla.php*.

[comment]: # ({/20f60157-c99e5046})

[comment]: # ({bf12fc32-bf12fc32})
# service.delete

[comment]: # ({/bf12fc32-bf12fc32})

[comment]: # ({78088b4b-8ea5261f})
### Descrição

`object service.delete(array serviceIds)`

Este método permite excluir serviços.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/78088b4b-8ea5261f})

[comment]: # ({7af05f92-7af05f92})
### Parâmetros

`(array)` IDs dos serviços a serem excluídos.

[comment]: # ({/7af05f92-7af05f92})

[comment]: # ({23960c29-23960c29})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos serviços excluídos na propriedade `serviceids`.

[comment]: # ({/23960c29-23960c29})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({16e82f40-5036ec70})
#### Excluindo vários serviços

Exclua dois serviços.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "service.delete",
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
        "serviceids": [
            "4",
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/16e82f40-5036ec70})

[comment]: # ({c99e5046-c99e5046})
### Fonte

CService::delete() in *ui/include/classes/api/services/CService.php*.

[comment]: # ({/c99e5046-c99e5046})

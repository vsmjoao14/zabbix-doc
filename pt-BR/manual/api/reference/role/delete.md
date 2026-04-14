[comment]: # ({cc40eabf-cc40eabf})
# role.delete

[comment]: # ({/cc40eabf-cc40eabf})

[comment]: # ({55e0b409-c4fe1cb7})
### Descrição

`object role.delete(array roleids)`

Este método permite excluir funções.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/55e0b409-c4fe1cb7})

[comment]: # ({3eacfbc2-3eacfbc2})
### Parâmetros

`(array)` IDs das funções a serem excluídas.

[comment]: # ({/3eacfbc2-3eacfbc2})

[comment]: # ({ba69c118-ba69c118})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos papéis excluídos na propriedade `roleids`.

[comment]: # ({/ba69c118-ba69c118})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({ff0acc64-4fc52493})
#### Excluindo múltiplas funções de usuário

Exclua duas funções de usuário.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "role.delete",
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
        "roleids": [
            "4",
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/ff0acc64-4fc52493})

[comment]: # ({32808752-32808752})
### Fonte

CRole::delete() in *ui/include/classes/api/services/CRole.php*.

[comment]: # ({/32808752-32808752})

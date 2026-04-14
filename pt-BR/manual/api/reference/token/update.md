[comment]: # ({7063b41c-7063b41c})
# token.update

[comment]: # ({/7063b41c-7063b41c})

[comment]: # ({677d903b-f2679bab})
### Descrição

`object token.update(object/array tokens)`

Este método permite atualizar tokens existentes.

::: noteclassic
A permissão *Gerenciar tokens de API* [permission](/manual/web_interface/frontend_sections/users/user_roles#configuration) é necessária para a função de usuário gerenciar tokens de outros usuários.
:::

[comment]: # ({/677d903b-f2679bab})

[comment]: # ({416a8426-416a8426})
### Parâmetros  
  
`(object/array)` Propriedades do token a serem atualizadas.  
  
A propriedade `tokenid` deve ser definida para cada token, todas as outras propriedades são opcionais. Apenas as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

O método aceita tokens com as [propriedades de token padrão](object).

[comment]: # ({/416a8426-416a8426})

[comment]: # ({d0adc398-d0adc398})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos tokens atualizados na propriedade `tokenids`.

[comment]: # ({/d0adc398-d0adc398})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({305dae6e-4f041664})
#### Remover expiração do token

Remove a data de expiração do token.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "token.update",
    "params": {
        "tokenid": "2",
        "expires_at": "0"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "tokenids": [
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/305dae6e-4f041664})

[comment]: # ({63651b34-63651b34})
### Fonte

CToken::update() in *ui/include/classes/api/services/CToken.php*.

[comment]: # ({/63651b34-63651b34})

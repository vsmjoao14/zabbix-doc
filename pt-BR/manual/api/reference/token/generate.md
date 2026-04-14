[comment]: # ({4480ea6d-4480ea6d})
# token.generate

[comment]: # ({/4480ea6d-4480ea6d})

[comment]: # ({7d5e371f-3f13b874})
### Descrição

`object token.generate(array tokenids)`

Este método permite gerar tokens.

::: noteclassic
A permissão *Gerenciar tokens de API* [permission](/manual/web_interface/frontend_sections/users/user_roles#configuration) é necessária para que a função de usuário gerencie tokens de outros usuários.
:::

::: noteimportant
Um token pode ser gerado por este método somente se ele tiver sido [criado](create).
:::

[comment]: # ({/7d5e371f-3f13b874})

[comment]: # ({db2ee95a-db2ee95a})
### Parâmetros  
  
`(array)` IDs dos tokens a serem gerados.

[comment]: # ({/db2ee95a-db2ee95a})

[comment]: # ({27f911c0-101a0040})
### Valores de retorno

`(array)` Retorna um array de objetos contendo o ID do token gerado na propriedade `tokenid` e a string de autorização gerada na propriedade `token`.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tokenid|ID|ID do token.|
|token|string|A string de autorização gerada para este token.|

[comment]: # ({/27f911c0-101a0040})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({7c083659-c0623539})
#### Gerar múltiplos tokens

Gere dois tokens.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "token.generate",
    "params": [
        "1",
        "2"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "tokenid": "1",
            "token": "bbcfce79a2d95037502f7e9a534906d3466c9a1484beb6ea0f4e7be28e8b8ce2"
        },
        {
            "tokenid": "2",
            "token": "fa1258a83d518eabd87698a96bd7f07e5a6ae8aeb8463cae33d50b91dd21bd6d"
        }
    ],
    "id": 1
}
```

[comment]: # ({/7c083659-c0623539})

[comment]: # ({39ba5785-39ba5785})
### Fonte

CToken::generate() in *ui/include/classes/api/services/CToken.php*.

[comment]: # ({/39ba5785-39ba5785})

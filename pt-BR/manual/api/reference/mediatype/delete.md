[comment]: # ({03fad7e1-03fad7e1})
# mediatype.delete

[comment]: # ({/03fad7e1-03fad7e1})

[comment]: # ({a647c5bd-3ee75870})
### Descrição

`object mediatype.delete(array mediaTypeIds)`

Este método permite excluir tipos de mídia.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/a647c5bd-3ee75870})

[comment]: # ({854e3ea2-854e3ea2})
### Parâmetros

`(array)` IDs dos tipos de mídia a serem excluídos.

[comment]: # ({/854e3ea2-854e3ea2})

[comment]: # ({ade2598d-ade2598d})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos tipos de mídia excluídos na propriedade `mediatypeids`.

[comment]: # ({/ade2598d-ade2598d})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({abc79d72-09d9ff4a})
#### Excluindo múltiplos tipos de mídia

Exclua dois tipos de mídia.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "mediatype.delete",
    "params": [
        "3",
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
        "mediatypeids": [
            "3",
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/abc79d72-09d9ff4a})

[comment]: # ({68bd428e-68bd428e})
### Fonte

CMediaType::delete() in
*ui/include/classes/api/services/CMediaType.php*.

[comment]: # ({/68bd428e-68bd428e})

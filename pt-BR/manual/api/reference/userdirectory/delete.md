[comment]: # ({f61ef399-f9e8f670})
# userdirectory.delete

[comment]: # ({/f61ef399-f9e8f670})

[comment]: # ({9833a850-b5ff62ed})
### Descrição

`object userdirectory.delete(array userDirectoryIds)`

Este método permite excluir diretórios de usuários. O diretório de usuários não pode ser excluído quando é usado diretamente por pelo menos um grupo de usuários.<br>
O diretório de usuários padrão do LDAP não pode ser excluído quando `authentication.ldap_configured` está definido como 1 ou quando restam mais diretórios de usuários.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
:::

[comment]: # ({/9833a850-b5ff62ed})

[comment]: # ({1e1862ff-90e6a45f})
### Parâmetros

`(array)` IDs dos diretórios de usuários a serem excluídos.

[comment]: # ({/1e1862ff-90e6a45f})

[comment]: # ({71d313b7-e48d17a6})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos diretórios de usuários excluídos na propriedade `userdirectoryids`.

[comment]: # ({/71d313b7-e48d17a6})

[comment]: # ({b41637d2-94dc6263})
### Exemplos

[comment]: # ({/b41637d2-94dc6263})

[comment]: # ({93ba09bc-ec4f71a7})
#### Excluindo vários diretórios de usuários

Exclua dois diretórios de usuários.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "userdirectory.delete",
    "params": [
        "2",
        "12"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "userdirectoryids": [
            "2",
            "12"
        ]
    },
    "id": 1
}
```

[comment]: # ({/93ba09bc-ec4f71a7})

[comment]: # ({7d9028d5-1eee2f52})
### Fonte

CUserDirectory::delete() in *ui/include/classes/api/services/CUserDirectory.php*.

[comment]: # ({/7d9028d5-1eee2f52})

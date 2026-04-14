[comment]: # ({46b153da-46b153da})
# image.delete

[comment]: # ({/46b153da-46b153da})

[comment]: # ({0a94a9d5-60f587fa})
### Descrição

`object image.delete(array imageIds)`

Este método permite excluir imagens.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/0a94a9d5-60f587fa})

[comment]: # ({c7ef61f7-c7ef61f7})
### Parâmetros

`(array)` IDs das imagens a serem excluídas.

[comment]: # ({/c7ef61f7-c7ef61f7})

[comment]: # ({4b3e57f6-4b3e57f6})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs das imagens excluídas
sob a propriedade `imageids`.

[comment]: # ({/4b3e57f6-4b3e57f6})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({caf12312-925dee02})
#### Excluir várias imagens

Exclua duas imagens.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "image.delete",
    "params": [
        "188",
        "192"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "imageids": [
            "188",
            "192"
        ]
    },
    "id": 1
}
```

[comment]: # ({/caf12312-925dee02})

[comment]: # ({dfdead8e-dfdead8e})
### Fonte

CImage::delete() em *ui/include/classes/api/services/CImage.php*.

[comment]: # ({/dfdead8e-dfdead8e})

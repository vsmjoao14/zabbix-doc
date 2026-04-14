[comment]: # ({d229f871-d229f871})
# imagem.atualização

[comment]: # ({/d229f871-d229f871})

[comment]: # ({71734a46-71e9b7b3})
### Descrição

`object image.update(object/array images)`

Este método permite atualizar imagens existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/71734a46-71e9b7b3})

[comment]: # ({137e0fc6-b1c7183d})
### Parâmetros

`(object/array)` Propriedades da imagem a serem atualizadas.

A propriedade `imageid` deve ser definida para cada imagem, todas as outras propriedades são opcionais.
Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

O método aceita imagens com as [propriedades padrão da imagem](object#image).

[comment]: # ({/137e0fc6-b1c7183d})

[comment]: # ({a4a768f8-a4a768f8})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs das imagens atualizadas
sob a propriedade `imageids`.

[comment]: # ({/a4a768f8-a4a768f8})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({3929ab3b-4aaa0fb1})
#### Renomear imagem

Renomear imagem para "Cloud icon".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "image.update",
    "params": {
        "imageid": "2",
        "name": "Cloud icon"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "imageids": [
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/3929ab3b-4aaa0fb1})

[comment]: # ({5590c086-5590c086})
### Fonte

CImage::update() em *ui/include/classes/api/services/CImage.php*.

[comment]: # ({/5590c086-5590c086})

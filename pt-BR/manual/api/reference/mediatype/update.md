[comment]: # ({97b0e55a-97b0e55a})
# mediatype.update

[comment]: # ({/97b0e55a-97b0e55a})

[comment]: # ({6519686e-4cbfe789})
### Descrição

`object mediatype.update(object/array mediaTypes)`

Este método permite atualizar tipos de mídia existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/6519686e-4cbfe789})

[comment]: # ({84f0242f-7db8f4bd})
### Parâmetros

`(object/array)` Propriedades do tipo de mídia a serem atualizadas.

A propriedade `mediatypeid` deve ser definida para cada tipo de mídia, todas as outras propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão do tipo de mídia](object#media-type), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|message\_templates|array|[Modelos de mensagem](object#message-template) para substituir os modelos de mensagem atuais.|

[comment]: # ({/84f0242f-7db8f4bd})

[comment]: # ({665d000d-665d000d})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos tipos de mídia atualizados na propriedade `mediatypeids`.

[comment]: # ({/665d000d-665d000d})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({740b73a6-8d3ba0cc})
#### Habilitando um tipo de mídia

Habilite um tipo de mídia, ou seja, defina seu status como "0".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "mediatype.update",
    "params": {
        "mediatypeid": "6",
        "status": "0"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "mediatypeids": [
            "6"
        ]
    },
    "id": 1
}
```

[comment]: # ({/740b73a6-8d3ba0cc})

[comment]: # ({b9cdc31e-b9cdc31e})
### Fonte

CMediaType::update() in
*ui/include/classes/api/services/CMediaType.php*.

[comment]: # ({/b9cdc31e-b9cdc31e})

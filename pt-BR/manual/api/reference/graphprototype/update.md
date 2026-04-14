[comment]: # ({a23a9b82-a23a9b82})
## graphprototype.update

[comment]: # ({/a23a9b82-a23a9b82})

[comment]: # ({02aaf7f4-5ac42d98})
### Descrição

`object graphprototype.update(object/array graphPrototypes)`

Este método permite atualizar protótipos de gráficos existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/02aaf7f4-5ac42d98})

[comment]: # ({78c21aa0-c4171dc6})
### Parâmetros

`(object/array)` Propriedades do protótipo de gráfico a serem atualizadas.

A propriedade `graphid` deve ser definida para cada protótipo de gráfico, todas as outras propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão do protótipo de gráfico](object#graph-prototype), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|gitems|array|[Itens do gráfico](/manual/api/reference/graphitem/object) para substituir os itens de gráfico existentes. Se um item de gráfico tiver a propriedade `gitemid` definida, ele será atualizado; caso contrário, um novo item de gráfico será criado.|

[comment]: # ({/78c21aa0-c4171dc6})

[comment]: # ({8d626778-8d626778})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do gráfico atualizado
protótipos sob a propriedade `graphids`.

[comment]: # ({/8d626778-8d626778})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({5121447c-c044eff0})
#### Alterando o tamanho de um protótipo de gráfico

Altere o tamanho de um protótipo de gráfico para 1100 por 400 pixels.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "graphprototype.update",
    "params": {
        "graphid": "439",
        "width": 1100,
        "height": 400
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "graphids": [
            "439"
        ]
    },
    "id": 1
}
```

[comment]: # ({/5121447c-c044eff0})

[comment]: # ({743007eb-743007eb})
### Fonte

CGraphPrototype::update() em
*ui/include/classes/api/services/CGraphPrototype.php*.

[comment]: # ({/743007eb-743007eb})

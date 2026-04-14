[comment]: # ({94ac227e-94ac227e})
# iconmap.create

[comment]: # ({/94ac227e-94ac227e})

[comment]: # ({730f61ef-ac3800fa})
### Descrição

`object iconmap.create(object/array iconMaps)`

Este método permite criar novos mapas de ícones.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/730f61ef-ac3800fa})

[comment]: # ({99f08175-ca8671b9})
### Parâmetros

`(object/array)` Mapas de ícones a serem criados.

Além das [propriedades padrão do mapa de ícones](object#icon-map), o
método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|mappings|array|[Mapeamentos de ícones](/manual/api/reference/iconmap/object#icon-mapping) a serem criados para o mapa de ícones.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/99f08175-ca8671b9})

[comment]: # ({9dbb2dc6-9dbb2dc6})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos mapas de ícones criados
sob a propriedade `iconmapids`. A ordem dos IDs retornados corresponde
a ordem dos mapas de ícones passados.

[comment]: # ({/9dbb2dc6-9dbb2dc6})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({df976371-39a9c07f})
#### Criar um mapa de ícones

Crie um mapa de ícones para exibir hosts de diferentes tipos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "iconmap.create",
    "params": {
        "name": "Type icons",
        "default_iconid": "2",
        "mappings": [
            {
                "inventory_link": 1,
                "expression": "server",
                "iconid": "3"
            },
            {
                "inventory_link": 1,
                "expression": "switch",
                "iconid": "4"
            }
        ]
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "iconmapids": [
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/df976371-39a9c07f})

[comment]: # ({ab16f1c6-8df05cf6})
### Veja também

-   [Mapeamento de ícones](object#icon-mapping)

[comment]: # ({/ab16f1c6-8df05cf6})

[comment]: # ({25aae98d-25aae98d})
### Fonte

CIconMap::create() em *ui/include/classes/api/services/CIconMap.php*.

[comment]: # ({/25aae98d-25aae98d})

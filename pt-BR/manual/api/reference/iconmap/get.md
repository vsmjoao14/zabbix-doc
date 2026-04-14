[comment]: # ({8e76cf8c-8e76cf8c})
# iconmap.get

[comment]: # ({/8e76cf8c-8e76cf8c})

[comment]: # ({587ef10e-04265e54})
### Descrição

`integer/array iconmap.get(object parameters)`

O método permite recuperar mapas de ícones de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/587ef10e-04265e54})

[comment]: # ({06564ccd-efcde208})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|iconmapids|ID/array|Retornar apenas mapas de ícones com os IDs fornecidos.|
|sysmapids|ID/array|Retornar apenas mapas de ícones que são usados nos mapas fornecidos.|
|selectMappings|query|Retornar uma propriedade [`mappings`](/manual/api/reference/iconmap/object#icon-mapping) com os mapeamentos de ícones usados.|
|sortfield|string/array|Ordenar o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `iconmapid`, `name`.|
|countOutput|boolean|Estes parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
|editable|boolean|^|
|excludeSearch|boolean|^|
|filter|object|^|
|limit|integer|^|
|output|query|^|
|preservekeys|boolean|^|
|search|object|^|
|searchByAny|boolean|^|
|searchWildcardsEnabled|boolean|^|
|sortorder|string/array|^|
|startSearch|boolean|^|

[comment]: # ({/06564ccd-efcde208})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno

`(integer/array)` Retorna:

- uma matriz de objetos;
- a contagem de objetos recuperados, se o parâmetro `countOutput` tiver
    sido usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({a464c76b-016ff9fc})
#### Recuperar um mapa de ícones

Recupere todos os dados sobre o mapa de ícones "3".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "iconmap.get",
    "params": {
        "iconmapids": "3",
        "output": "extend",
        "selectMappings": "extend"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "mappings": [
                {
                    "iconmappingid": "3",
                    "iconmapid": "3",
                    "iconid": "6",
                    "inventory_link": "1",
                    "expression": "server",
                    "sortorder": "0"
                },
                {
                    "iconmappingid": "4",
                    "iconmapid": "3",
                    "iconid": "10",
                    "inventory_link": "1",
                    "expression": "switch",
                    "sortorder": "1"
                }
            ],
            "iconmapid": "3",
            "name": "Host type icons",
            "default_iconid": "2"
        }
    ],
    "id": 1
}
```

[comment]: # ({/a464c76b-016ff9fc})

[comment]: # ({ab16f1c6-8df05cf6})
### Veja também

-   [Mapeamento de ícones](object#icon-mapping)

[comment]: # ({/ab16f1c6-8df05cf6})

[comment]: # ({2420d0f0-2420d0f0})
### Fonte

CIconMap::get() em *ui/include/classes/api/services/CIconMap.php*.

[comment]: # ({/2420d0f0-2420d0f0})

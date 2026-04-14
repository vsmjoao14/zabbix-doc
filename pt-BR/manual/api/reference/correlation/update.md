[comment]: # ({c71a2e54-c71a2e54})
# correlation.update

[comment]: # ({/c71a2e54-c71a2e54})

[comment]: # ({277763f5-b9562236})
### Descrição

`object correlation.update(object/array correlations)`

Este método permite atualizar correlações existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/277763f5-b9562236})

[comment]: # ({97b738cd-326bc80e})
### Parâmetros

`(object/array)` Propriedades de correlação a serem atualizadas.

A propriedade `correlationid` deve ser definida para cada correlação, todas as outras propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão de correlação](object#correlation), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|filter|object|Objeto [Correlation filter](/manual/api/reference/correlation/object#correlation-filter) para substituir o filtro atual.|
|operations|array|[Correlation operations](/manual/api/reference/correlation/object#correlation-operation) para substituir as operações existentes.|

[comment]: # ({/97b738cd-326bc80e})

[comment]: # ({13e1dc13-13e1dc13})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do
correlações sob a propriedade `correlationids`.

[comment]: # ({/13e1dc13-13e1dc13})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({801b5d8b-67bb2dfb})
#### Desabilitar correlação

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "correlation.update",
    "params": {
        "correlationid": "1",
        "status": "1"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "correlationids": [
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/801b5d8b-67bb2dfb})

[comment]: # ({df1d1004-d6ef1778})
#### Substituir condições, mas manter o método de avaliação

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "correlation.update",
    "params": {
        "correlationid": "1",
        "filter": {
            "conditions": [
                {
                    "type": 3,
                    "oldtag": "error",
                    "newtag": "ok"
                }
            ]
        }
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "correlationids": [
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/df1d1004-d6ef1778})

[comment]: # ({1341f8b4-e7d15410})
### Veja também

-   [Filtro de correlação](object#correlation-filter)
-   [Operação de correlação](object#correlation-operation)

[comment]: # ({/1341f8b4-e7d15410})

[comment]: # ({40fa665f-40fa665f})
### Fonte

CCorrelation::update() em
*ui/include/classes/api/services/CCorrelation.php*.

[comment]: # ({/40fa665f-40fa665f})

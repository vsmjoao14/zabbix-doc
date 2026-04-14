[comment]: # ({fbeccd23-fbeccd23})
#Método correlation.create

[comment]: # ({/fbeccd23-fbeccd23})

[comment]: # ({1535d316-c06fb521})
### Descrição

`object correlation.create(object/array correlations)`

Este método permite criar novas correlações.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de
usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/1535d316-c06fb521})

[comment]: # ({6d265c94-8a55e636})
### Parâmetros

`(object/array)` Correlações a serem criadas.

Além das [propriedades padrão de correlação](object#correlation), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|operations|array|[Operações de correlação](/manual/api/reference/correlation/object#correlation-operation) a serem criadas para a correlação.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|filter|object|Objeto [filtro de correlação](/manual/api/reference/correlation/object#correlation-filter) para a correlação.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/6d265c94-8a55e636})

[comment]: # ({88660193-88660193})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do
correlações sob a propriedade `correlationids`. A ordem do
os IDs retornados correspondem à ordem das correlações passadas.

[comment]: # ({/88660193-88660193})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({fd8f48d5-7325d5f8})
#### Criar uma nova correlação de tag de evento

Crie uma correlação usando o método de avaliação `AND/OR` com uma condição
e uma operação. Por padrão, a correlação será ativada.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "correlation.create",
    "params": {
        "name": "new event tag correlation",
        "filter": {
            "evaltype": 0,
            "conditions": [
                {
                    "type": 1,
                    "tag": "ok"
                }
            ]
        },
        "operations": [
            {
                "type": 0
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
        "correlationids": [
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/fd8f48d5-7325d5f8})

[comment]: # ({ce260e09-a12df7f6})
#### Usando um filtro de expressão personalizada

Crie uma correlação que usará uma condição de filtro personalizada. Os
IDs de fórmula "A" ou "B" foram escolhidos arbitrariamente. O tipo de condição será
"Grupo de hosts" com o operador "<>".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "correlation.create",
    "params": {
        "name": "new host group correlation",
        "description": "a custom description",
        "status": 0,
        "filter": {
            "evaltype": 3,
            "formula": "A or B",
            "conditions": [
                {
                    "type": 2,
                    "operator": 1,
                    "formulaid": "A"
                },
                {
                    "type": 2,
                    "operator": 1,
                    "formulaid": "B"
                }
            ]
        },
        "operations": [
            {
                "type": 1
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
        "correlationids": [
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/ce260e09-a12df7f6})

[comment]: # ({1341f8b4-e7d15410})
### Veja também

-   [Filtro de correlação](object#correlation-filter)
-   [Operação de correlação](object#correlation-operation)

[comment]: # ({/1341f8b4-e7d15410})

[comment]: # ({934ba89b-934ba89b})
### Fonte

CCorrelation::create() em
*ui/include/classes/api/services/CCorrelation.php*.

[comment]: # ({/934ba89b-934ba89b})

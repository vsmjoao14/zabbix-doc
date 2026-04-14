[comment]: # ({669b84c5-669b84c5})
# trend.get

[comment]: # ({/669b84c5-669b84c5})

[comment]: # ({65bf5802-b49a69bd})
### Descrição

`integer/array trend.get(object parameters)`

O método permite recuperar dados de tendência de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/65bf5802-b49a69bd})

[comment]: # ({6f974ceb-e33350ec})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|itemids|ID/array|Retorna apenas tendências com os IDs de item fornecidos.|
|time\_from|timestamp|Retorna apenas valores que foram coletados após ou no horário fornecido.|
|time\_till|timestamp|Retorna apenas valores que foram coletados antes ou no horário fornecido.|
|countOutput|boolean|Conta o número de objetos recuperados.|
|limit|integer|Limita a quantidade de objetos recuperados.|
|output|query|Define as propriedades do [objeto Trend](/manual/api/reference/trend/object) a serem retornadas.|

[comment]: # ({/6f974ceb-e33350ec})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno  
  
`(integer/array)` Retorna:  
  
- uma matriz de objetos;  
- a contagem de objetos recuperados, se o parâmetro `countOutput` foi usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({27c6d8d0-98fd9c3f})
#### Recuperando dados de tendência do item

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "trend.get",
    "params": {
        "output": [
            "itemid",
            "clock",
            "num",
            "value_min",
            "value_avg",
            "value_max"
        ],
        "itemids": [
            "23715"
        ],
        "limit": "1"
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
            "itemid": "23715",
            "clock": "1446199200",
            "num": "60",
            "value_min": "0.165",
            "value_avg": "0.2168",
            "value_max": "0.35"
        }
    ],
    "id": 1
}
```

[comment]: # ({/27c6d8d0-98fd9c3f})

[comment]: # ({852a9753-852a9753})
### Fonte

CTrend::get() in *ui/include/classes/api/services/CTrend.php*.

[comment]: # ({/852a9753-852a9753})

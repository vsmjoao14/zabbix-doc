[comment]: # ({d632e1b8-d632e1b8})
# token.get

[comment]: # ({/d632e1b8-d632e1b8})

[comment]: # ({980bb7e6-980bb7e6})
### Descrição  
  
`integer/array token.get(object parameters)`  
  
O método permite recuperar tokens de acordo com os parâmetros fornecidos.  
  
::: noteclassic  
Apenas o tipo de usuário *Super admin* tem permissão para visualizar tokens para outros usuários.
:::

[comment]: # ({/980bb7e6-980bb7e6})

[comment]: # ({aa38fce3-cc094e72})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tokenids|ID/array|Retornar apenas tokens com os IDs fornecidos.|
|userids|ID/array|Retornar apenas tokens criados para os usuários fornecidos.|
|token|string|Retornar apenas tokens criados para o *Auth token* fornecido.|
|valid\_at|timestamp|Retornar apenas tokens que são válidos (não expirados) na data e hora fornecidas.|
|expired\_at|timestamp|Retornar apenas tokens que estão expirados (não válidos) na data e hora fornecidas.|
|sortfield|string/array|Ordenar o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `tokenid`, `name`, `lastaccess`, `status`, `expires_at`, `created_at`.|
|countOutput|boolean|Esses parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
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

[comment]: # ({/aa38fce3-cc094e72})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno  
  
`(integer/array)` Retorna:  
  
- uma matriz de objetos;  
- a contagem de objetos recuperados, se o parâmetro `countOutput` foi usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({f8520490-66760f5f})
#### Recuperar um token

Recupere todos os dados do token com o ID "2".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "token.get",
    "params": {
        "output": "extend",
        "tokenids": "2"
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
            "tokenid": "1",
            "name": "The Token",
            "description": "",
            "userid": "1",
            "lastaccess": "0",
            "status": "0",
            "expires_at": "1609406220",
            "created_at": "1611239454",
            "creator_userid": "1"
        }
    ],
    "id": 1
}
```

[comment]: # ({/f8520490-66760f5f})

[comment]: # ({5cf2ab45-5cf2ab45})
### Fonte

CToken::get() in *ui/include/classes/api/services/CToken.php*.

[comment]: # ({/5cf2ab45-5cf2ab45})

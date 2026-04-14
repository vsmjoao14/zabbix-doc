[comment]: # ({30b4a228-30b4a228})
#dservice.get

[comment]: # ({/30b4a228-30b4a228})

[comment]: # ({93275110-84c200be})
### Descrição

`integer/array dservice.get(object parameters)`

O método permite recuperar serviços descobertos de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/93275110-84c200be})

[comment]: # ({bc4bd8fa-cdd07a5d})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|dserviceids|ID/array|Retorna apenas os serviços descobertos com os IDs fornecidos.|
|dhostids|ID/array|Retorna apenas os serviços descobertos que pertencem aos hosts descobertos fornecidos.|
|dcheckids|ID/array|Retorna apenas os serviços descobertos que foram detectados pelas verificações de descoberta fornecidas.|
|druleids|ID/array|Retorna apenas os serviços descobertos que foram detectados pelas regras de descoberta fornecidas.|
|selectDRules|query|Retorna uma propriedade [`drules`](/manual/api/reference/drule/object) com um array das regras de descoberta que detectaram o serviço.|
|selectDHosts|query|Retorna uma propriedade [`dhosts`](/manual/api/reference/dhost/object) com um array dos hosts descobertos aos quais o serviço pertence.|
|selectHosts|query|Retorna uma propriedade [`hosts`](/manual/api/reference/host/object) com os hosts com o mesmo endereço IP e proxy que o serviço.<br><br>Suporta `count`.|
|limitSelects|integer|Limita o número de registros retornados por subconsultas.<br><br>Aplica-se às seguintes subconsultas:<br>`selectHosts` - o resultado será ordenado por `hostid`.|
|sortfield|string/array|Ordena o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `dserviceid`, `dhostid`, `ip`.|
|countOutput|boolean|Esses parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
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

[comment]: # ({/bc4bd8fa-cdd07a5d})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno

`(integer/array)` Retorna:

- uma matriz de objetos;
- a contagem de objetos recuperados, se o parâmetro `countOutput` tiver
    sido usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
#### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({b65bc2ec-09e9b2a3})
#### Recuperar serviços descobertos em um host

Recupera todos os serviços descobertos detectados no host descoberto "11".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "dservice.get",
    "params": {
        "output": "extend",
        "dhostids": "11"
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
            "dserviceid": "12",
            "dhostid": "11",
            "value": "",
            "port": "80",
            "status": "1",
            "lastup": "0",
            "lastdown": "1348650607",
            "dcheckid": "5",
            "ip": "192.168.1.134",
            "dns": "john.local"
        },
        {
            "dserviceid": "13",
            "dhostid": "11",
            "value": "",
            "port": "21",
            "status": "1",
            "lastup": "0",
            "lastdown": "1348650610",
            "dcheckid": "6",
            "ip": "192.168.1.134",
            "dns": "john.local"
        }
    ],
    "id": 1
}
```

[comment]: # ({/b65bc2ec-09e9b2a3})

[comment]: # ({6c01021b-2647a177})
### Veja também

-   [Host descoberto](/manual/api/reference/dhost/object#discovered-host)
-   [Verificação de descoberta](/manual/api/reference/dcheck/object#discovery-check)
-   [Host](/manual/api/reference/host/object#host)

[comment]: # ({/6c01021b-2647a177})

[comment]: # ({76ef9e21-76ef9e21})
### Fonte

CDService::get() em *ui/include/classes/api/services/CDService.php*.

[comment]: # ({/76ef9e21-76ef9e21})

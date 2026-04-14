[comment]: # ({d981e093-d981e093})
# task.get

[comment]: # ({/d981e093-d981e093})

[comment]: # ({f5b508b8-79cf46cd})
### Descrição

`integer/array task.get(object parameters)`

O método permite recuperar tarefas de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/f5b508b8-79cf46cd})

[comment]: # ({d9cfd806-cd6e3f53})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|taskids|ID/array|Retornar apenas tarefas com os IDs fornecidos.|
|output|query|Esses parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
|preservekeys|boolean|^|

[comment]: # ({/d9cfd806-cd6e3f53})

[comment]: # ({e1126edc-e1126edc})
### Valores de retorno

`(integer/array)` Retorna um array de objetos.

[comment]: # ({/e1126edc-e1126edc})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({47c016bb-8d9c84cb})
#### Recuperar tarefa por ID

Recupere todos os dados sobre a tarefa com o ID "1".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "task.get",
    "params": {
        "output": "extend",
        "taskids": "1"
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
            "taskid": "1",
            "type": "7",
            "status": "3",
            "clock": "1601039076",
            "ttl": "3600",
            "proxyid": null,
            "request": {
                "alerting": {
                    "stats": [
                        "alerts"
                    ],
                    "top": {
                        "media.alerts": 10
                    }
                },
                "lld": {
                    "stats": "extend",
                    "top": {
                        "values": 5
                    }
                }
            },
            "result": {
                "data": {
                    "alerting": {
                        "alerts": 0,
                        "top": {
                            "media.alerts": []
                        },
                        "time": 0.000663
                    },
                    "lld": {
                        "rules": 0,
                        "values": 0,
                        "top": {
                            "values": []
                        },
                        "time": 0.000442
                    }
                },
                "status": "0"
            }
        }
    ],
    "id": 1
}
```

[comment]: # ({/47c016bb-8d9c84cb})

[comment]: # ({58f08e8d-e1d2d11a})
### Veja também

-   [Task](/manual/api/reference/task/object)
-   [Objeto de solicitação 'Executar agora'](/manual/api/reference/task/object#execute-now-request-object)
-   [Objeto de solicitação 'Atualizar configuração do proxy'](/manual/api/reference/task/object#refresh-proxy-configuration-request-object)
-   [Objeto de solicitação 'Informações de diagnóstico'](/manual/api/reference/task/object#diagnostic-information-request-object)

[comment]: # ({/58f08e8d-e1d2d11a})

[comment]: # ({85e7fa97-85e7fa97})
### Fonte

CTask::get() in *ui/include/classes/api/services/CTask.php*.

[comment]: # ({/85e7fa97-85e7fa97})

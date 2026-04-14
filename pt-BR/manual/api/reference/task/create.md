[comment]: # ({c9bc126a-c9bc126a})
# task.create

[comment]: # ({/c9bc126a-c9bc126a})

[comment]: # ({51f95788-0e3179d3})
### Descrição

`object task.create(object/array tasks)`

Este método permite criar tarefas.

::: noteclassic
Este método está disponível para usuários de qualquer tipo (para usuários do tipo *Admin* e *User* desde o Zabbix 7.0.19).
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/51f95788-0e3179d3})

[comment]: # ({8628e056-2574c234})
### Parâmetros

`(object/array)` Uma tarefa a ser criada.

O método aceita tarefas com as [propriedades padrão da tarefa](object#task-object).

Observe que tarefas 'Executar agora' podem ser criadas apenas para os seguintes tipos de items/regras de descoberta:

-   Zabbix agent (passivo)
-   Verificação simples
-   SNMP agent (v1/v2/v3)
-   Zabbix internal
-   Verificação externa
-   Monitor de banco de dados
-   HTTP agent
-   IPMI agent
-   SSH agent
-   TELNET agent
-   JMX agent
-   Calculado
-   Item dependente
-   Script
-   Navegador

Se o item/regra de descoberta for do tipo "Item dependente", então seu item mestre também deve ser um dos tipos acima.

[comment]: # ({/8628e056-2574c234})

[comment]: # ({ab87ce2a-ab87ce2a})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs das tarefas criadas na propriedade `taskids`. Uma tarefa é criada para cada item e regra de descoberta de baixo nível. A ordem dos IDs retornados corresponde à ordem dos `itemids` passados.

[comment]: # ({/ab87ce2a-ab87ce2a})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({69ebf78a-5c5fa6f1})
#### Criando uma tarefa

Crie uma tarefa 'Executar agora' para um item e uma regra de descoberta de baixo nível.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "task.create",
    "params": [
        {
            "type": 6,
            "request": {
                "itemid": "10092"
            }
        },
        {
            "type": 6,
            "request": {
                "itemid": "10093"
            }
        }
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "taskids": [
            "1",
            "2"
        ]
    },
    "id": 1
}
```

Crie uma tarefa 'Atualizar configuração do proxy' para dois proxies.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "task.create",
    "params": [
        {
            "type": 2,
            "request": {
                "proxyids": ["10459", "10460"]
            }
        }
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "taskids": [
            "1"
        ]
    },
    "id": 1
}
```

Crie uma tarefa 'Informações de diagnóstico'.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "task.create",
    "params": [
        {
            "type": 1,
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
            "proxyid": 0
        }
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "taskids": [
            "3"
        ]
    },
    "id": 1
}
```

[comment]: # ({/69ebf78a-5c5fa6f1})

[comment]: # ({58f08e8d-d87c906b})
### Veja também

-   [Task](/manual/api/reference/task/object)
-   [Objeto de solicitação 'Executar agora'](/manual/api/reference/task/object#execute-now-request-object)
-   [Objeto de solicitação 'Atualizar configuração do proxy'](/manual/api/reference/task/object#refresh-proxy-configuration-request-object)
-   [Objeto de solicitação 'Informações de diagnóstico'](/manual/api/reference/task/object#diagnostic-information-request-object)

[comment]: # ({/58f08e8d-d87c906b})

[comment]: # ({be350bd3-be350bd3})
### Fonte

CTask::create() in *ui/include/classes/api/services/CTask.php*.

[comment]: # ({/be350bd3-be350bd3})

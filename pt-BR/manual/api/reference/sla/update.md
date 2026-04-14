[comment]: # ({b6bdd5f4-cd4a930c})
# sla.update

[comment]: # ({/b6bdd5f4-cd4a930c})

[comment]: # ({074629bc-79afe9b7})
### Descrição

`object sla.update(object/array slaids)`

Este método permite atualizar entradas de SLA existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/074629bc-79afe9b7})

[comment]: # ({2463ebdb-5fb5ebb3})
### Parâmetros

`(object/array)` Propriedades do SLA a serem atualizadas.

A propriedade `slaid` deve ser definida para cada SLA, todas as outras
propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas
as outras permanecerão inalteradas.

Além das [propriedades padrão do SLA](object#sla), o
método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|service\_tags|array|[Tags de serviço do SLA](/manual/api/reference/sla/object#sla-service-tag) para substituir as tags de serviço do SLA atuais.|
|schedule|array|[Agenda do SLA](/manual/api/reference/sla/object#sla-schedule) para substituir a atual.<br>Especificar o parâmetro como vazio será interpretado como uma agenda 24x7.|
|excluded\_downtimes|array|[Períodos de inatividade excluídos do SLA](/manual/api/reference/sla/object#sla-excluded-downtime) para substituir os atuais.|

[comment]: # ({/2463ebdb-5fb5ebb3})

[comment]: # ({cc2d3849-9465ee4d})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos SLAs atualizados na propriedade `slaids`.

[comment]: # ({/cc2d3849-9465ee4d})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({860f242f-b9918036})
#### Atualizando tags de serviço

Faça com que o SLA com ID "5" seja calculado em intervalos mensais para serviços relacionados a NoSQL,
sem alterar sua programação ou períodos de inatividade excluídos; defina o SLO para 95%.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "sla.update",
    "params": [
        {
            "slaid": "5",
            "name": "NoSQL Database engines",
            "slo": "95",
            "period": 2,
            "service_tags": [
                {
                    "tag": "database",
                    "operator": "0",
                    "value": "redis"
                },
                {
                    "tag": "database",
                    "operator": "0",
                    "value": "mongodb"
                }
            ]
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
        "slaids": [
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/860f242f-b9918036})

[comment]: # ({a10de477-263b1baa})
#### Alterando o agendamento de um SLA

Altere o SLA com ID "5" para um agendamento 24x7.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "sla.update",
    "params": {
        "slaid": "5",
        "schedule": []
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "slaids": [
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/a10de477-263b1baa})

[comment]: # ({05c8308e-d4685b1d})
#### Alterando os períodos de indisponibilidade excluídos para um SLA

Adicione um período de indisponibilidade planejado de 4 horas para upgrade de RAM em 6 de abril de 2022,
mantendo (precisa ser definido novamente) uma atualização de software previamente existente planejada para 4 de julho
para o SLA com ID "5".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "sla.update",
    "params": {
        "slaid": "5",
        "excluded_downtimes": [
            {
                "name": "Software version upgrade rollout",
                "period_from": "1648760400",
                "period_to": "1648764900"
            },
            {
                "name": "RAM upgrade",
                "period_from": "1649192400",
                "period_to": "1649206800"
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
        "slaids": [
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/05c8308e-d4685b1d})

[comment]: # ({099777f0-fd1b6894})
### Fonte

CSla::update() em *ui/include/classes/api/services/CSla.php*.

[comment]: # ({/099777f0-fd1b6894})

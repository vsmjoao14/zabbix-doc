[comment]: # ({35eb8af0-f5d7e62f})
# sla.create

[comment]: # ({/35eb8af0-f5d7e62f})

[comment]: # ({52bc5931-c44d5a50})
### Descrição

`object sla.create(object/array SLAs)`

Este método permite criar novos objetos de SLA.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/52bc5931-c44d5a50})

[comment]: # ({bdf1088b-69be5e01})
### Parâmetros

`(object/array)` Objetos de SLA a serem criados.

Além das [propriedades padrão de SLA](object#sla), o
método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|service_tags|array|[Tags de serviço de SLA](/manual/api/reference/sla/object#sla-service-tag) a serem criadas para o SLA.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|schedule|array|[Agenda de SLA](/manual/api/reference/sla/object#sla-schedule) a ser criada para o SLA.<br>Especificar um parâmetro vazio será interpretado como uma agenda 24x7.<br>Padrão: agenda 24x7.|
|excluded_downtimes|array|[Períodos de inatividade excluídos do SLA](/manual/api/reference/sla/object#sla-excluded-downtime) a serem criados para o SLA.|

[comment]: # ({/bdf1088b-69be5e01})

[comment]: # ({49fa241a-f5eb6cfd})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos SLAs criados
na propriedade `slaids`. A ordem dos IDs retornados corresponde
à ordem dos SLAs passados.

[comment]: # ({/49fa241a-f5eb6cfd})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({4591adda-fc6bed3c})
#### Criando um SLA

Instrua a criar uma entrada de SLA para:
* acompanhar o tempo de atividade dos serviços relacionados ao SQL-engine;
* agendamento personalizado de todos os dias da semana, excluindo a última hora do sábado;
* uma data efetiva para o último dia do ano de 2022;
* com 1 hora e 15 minutos de tempo de inatividade planejado começando à meia-noite do dia 4 de julho;
* o cálculo do relatório semanal de SLA estará ativado;
* o SLO mínimo aceitável será de 99,9995%.

[comment]: # ({/4591adda-fc6bed3c})

[comment]: # ({ce7393a0-18749288})
[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "sla.create",
    "params": [
        {
            "name": "Database Uptime",
            "slo": "99.9995",
            "period": "1",
            "timezone": "America/Toronto",
            "description": "Provide excellent uptime for main database engines.",
            "effective_date": 1672444800,
            "status": 1,
            "schedule": [
                {
                    "period_from": 0,
                    "period_to": 601200
                }
            ],
            "service_tags": [
                {
                    "tag": "database",
                    "operator": "0",
                    "value": "mysql"
                },
                {
                    "tag": "database",
                    "operator": "0",
                    "value": "postgresql"
                }
            ],
            "excluded_downtimes": [
                {
                    "name": "Software version upgrade rollout",
                    "period_from": "1648760400",
                    "period_to": "1648764900"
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

[comment]: # ({/ce7393a0-18749288})

[comment]: # ({b5a2d850-fda6729e})
### Fonte

CSla::create() em *ui/include/classes/api/services/CSla.php*.

[comment]: # ({/b5a2d850-fda6729e})

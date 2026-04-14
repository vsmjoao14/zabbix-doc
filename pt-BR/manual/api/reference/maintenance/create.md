[comment]: # ({f47b150e-f47b150e})
# maintenance.create

[comment]: # ({/f47b150e-f47b150e})

[comment]: # ({a2eec896-e8498ebc})
### Descrição

`object maintenance.create(object/array maintenances)`

Este método permite criar novas manutenções.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/a2eec896-e8498ebc})

[comment]: # ({f16fbd3a-6c14daac})
### Parâmetros

`(object/array)` Manutenções a serem criadas.

Além das [propriedades padrão de manutenção](object#maintenance), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groups|object/array|[Grupos de hosts](/manual/api/reference/hostgroup/object) que passarão por manutenção.<br><br>Os grupos de hosts devem ter apenas a propriedade `groupid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se `hosts` não estiver definido|
|hosts|object/array|[Hosts](/manual/api/reference/host/object) que passarão por manutenção.<br><br>Os hosts devem ter apenas a propriedade `hostid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se `groups` não estiver definido|
|timeperiods|object/array|[Períodos de tempo](/manual/api/reference/maintenance/object#time-period) de manutenção.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|tags|object/array|[Tags de problema](/manual/api/reference/maintenance/object#problem-tag).<br><br>Define quais problemas devem ser suprimidos.<br>Se nenhuma tag for fornecida, todos os problemas ativos de manutenção do host serão suprimidos.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se `maintenance_type` do [objeto Maintenance](object#maintenance) estiver definido como "com coleta de dados"|
|groupids<br>(obsoleto)|array|Este parâmetro está obsoleto, por favor use `groups` em seu lugar.<br>IDs dos grupos de hosts que passarão por manutenção.|
|hostids<br>(obsoleto)|array|Este parâmetro está obsoleto, por favor use `hosts` em seu lugar.<br>IDs dos hosts que passarão por manutenção.|

[comment]: # ({/f16fbd3a-6c14daac})

[comment]: # ({48c4869c-48c4869c})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs das manutenções criadas na 
propriedade `maintenanceids`. A ordem dos IDs retornados corresponde à 
ordem da manutenção aprovada.

[comment]: # ({/48c4869c-48c4869c})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({f3843348-bb812c67})
#### Criando uma manutenção

Crie uma manutenção com coleta de dados para o grupo de hosts com ID "2" e com
tags de problema **service:mysqld** e **error**. Ela deve estar ativa de
17.03.2026 até 17.03.2027, entrar em vigor todo domingo às 18:00 e durar
uma hora.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "maintenance.create",
    "params": {
        "name": "Sunday maintenance",
        "active_since": 1773720240,
        "active_till": 1805256240,
        "tags_evaltype": 0,
        "groups": [
            {"groupid": "2"}
        ],
        "timeperiods": [
            {
                "period": 3600,
                "timeperiod_type": 3,
                "start_time": 64800,
                "every": 1,
                "dayofweek": 64
            }
        ],
        "tags": [
            {
                "tag": "service",
                "operator": "0",
                "value": "mysqld"
            },
            {
                "tag": "error",
                "operator": "2",
                "value": ""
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
        "maintenanceids": [
            "3"
        ]
    },
    "id": 1
}
```

[comment]: # ({/f3843348-bb812c67})

[comment]: # ({db5fcf06-82b3ef0e})
### Veja também

-   [Período de tempo](object#time-period)

[comment]: # ({/db5fcf06-82b3ef0e})

[comment]: # ({3e3a556f-3e3a556f})
### Fonte

CMaintenance::create() in
*ui/include/classes/api/services/CMaintenance.php*.

[comment]: # ({/3e3a556f-3e3a556f})

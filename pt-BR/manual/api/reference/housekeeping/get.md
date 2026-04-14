[comment]: # ({8a5e44d6-8a5e44d6})
# housekeeping.get

[comment]: # ({/8a5e44d6-8a5e44d6})

[comment]: # ({20b555a9-695e57b4})
### Descrição

`object housekeeping.get(object parameters)`

O método permite recuperar o objeto housekeeping de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/20b555a9-695e57b4})

[comment]: # ({3a8de98a-24b20f8d})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta apenas um parâmetro.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|output|query|Este parâmetro é descrito no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|

[comment]: # ({/3a8de98a-24b20f8d})

[comment]: # ({490df090-490df090})
### Valores de retorno

`(object)` Retorna o objeto de limpeza.

[comment]: # ({/490df090-490df090})

[comment]: # ({99d91711-1d4e9444})
### Exemplos

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "housekeeping.get",
    "params": {
        "output": "extend"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "hk_events_mode": "1",
        "hk_events_trigger": "365d",
        "hk_events_service": "1d",
        "hk_events_internal": "1d",
        "hk_events_discovery": "1d",
        "hk_events_autoreg": "1d",
        "hk_services_mode": "1",
        "hk_services": "365d",
        "hk_audit_mode": "1",
        "hk_audit": "31d",
        "hk_sessions_mode": "1",
        "hk_sessions": "365d",
        "hk_history_mode": "1",
        "hk_history_global": "0",
        "hk_history": "31d",
        "hk_trends_mode": "1",
        "hk_trends_global": "0",
        "hk_trends": "365d",
        "db_extension": "",
        "compression_status": "0",
        "compress_older": "7d"
    },
    "id": 1
}
```

[comment]: # ({/99d91711-1d4e9444})

[comment]: # ({523212cf-523212cf})
### Fonte

CHhousekeeping ::get() in
*ui/include/classes/api/services/CHousekeeping.php*.

[comment]: # ({/523212cf-523212cf})

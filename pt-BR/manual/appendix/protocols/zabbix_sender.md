[comment]: # ({055a69af-df0deee4})
# 5 Protocolo do Zabbix sender

[comment]: # ({/055a69af-df0deee4})

[comment]: # ({83ba3915-ea58f0b6})
#### Visão geral

O Zabbix server e o Zabbix proxy usam um protocolo de comunicação baseado em JSON para receber dados do Zabbix sender.
Os dados podem ser recebidos com a ajuda de um [item trapper](/manual/config/items/itemtypes/trapper) ou de um [item HTTP agent](/manual/config/items/itemtypes/http) com trapping habilitado.

As mensagens de solicitação e resposta devem começar com [header e comprimento dos dados](/manual/appendix/protocols/header_datalen).

[comment]: # ({/83ba3915-ea58f0b6})

[comment]: # ({7afaeb19-51cd3761})
#### Requisição do Zabbix sender

```json
{
    "request": "sender data",
    "data": [
        {
            "host": "<hostname>",
            "key": "trap",
            "value": "test value"
        }
    ]
}
```

[comment]: # ({/7afaeb19-51cd3761})

[comment]: # ({17f05fdd-c4e3e287})
#### Resposta do Zabbix server

```json
{
    "response": "success",
    "info": "processed: 1; failed: 0; total: 1; seconds spent: 0.060753"
}
```

[comment]: # ({/17f05fdd-c4e3e287})

[comment]: # ({1d84472a-64bfec01})
#### Requisição do Zabbix sender com timestamp

Alternativamente, o Zabbix sender pode enviar uma requisição com timestamp e nanossegundos.

```json
{
    "request": "sender data",
    "data": [
        {
            "host": "<hostname>",
            "key": "trap",
            "value": "test value",
            "clock": 1516710794,
            "ns": 592397170
        },
        {
            "host": "<hostname>",
            "key": "trap",
            "value": "test value",
            "clock": 1516710795,
            "ns": 192399456
        }
    ],
    "clock": 1516712029,
    "ns": 873386094
}
```

[comment]: # ({/1d84472a-64bfec01})

[comment]: # ({bd158420-c71e91fd})
#### Resposta do Zabbix server

```json
{
    "response": "success",
    "info": "processed: 2; failed: 0; total: 2; seconds spent: 0.060904"
}
```

[comment]: # ({/bd158420-c71e91fd})

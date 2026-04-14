[comment]: # ({ce3b3e73-ce3b3e73})
## host.create

[comment]: # ({/ce3b3e73-ce3b3e73})

[comment]: # ({a2bcf5e3-2e20b613})
### Descrição

`object host.create(object/array hosts)`

Este método permite criar novos hosts.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/a2bcf5e3-2e20b613})

[comment]: # ({3830aeb6-48df9d2f})
### Parâmetros

`(object/array)` Hosts a serem criados.

Além das [propriedades padrão do host](object#host), o método
aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groups|object/array|[Grupos de hosts](/manual/api/reference/hostgroup/object) aos quais o host será adicionado.<br><br>Os grupos de hosts devem ter apenas a propriedade `groupid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|interfaces|object/array|[Interfaces](/manual/api/reference/hostinterface/object) a serem criadas para o host.|
|tags|object/array|[Tags do host](/manual/api/reference/host/object#host-tag).|
|templates|object/array|[Templates](/manual/api/reference/template/object) a serem vinculados ao host.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.|
|macros|object/array|[Macros de usuário](/manual/api/reference/usermacro/object) a serem criadas para o host.|
|inventory|object|Propriedades do [inventário do host](/manual/api/reference/host/object#host-inventory).|

[comment]: # ({/3830aeb6-48df9d2f})

[comment]: # ({de799b9d-de799b9d})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos hosts criados
sob a propriedade `hostids`. A ordem dos IDs retornados corresponde à
ordem dos hosts passados.

[comment]: # ({/de799b9d-de799b9d})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({5fdc5df1-26320041})
#### Criando um host

Crie um host chamado "Linux server" com uma interface IP e tags, adicione-o a um grupo, vincule um template a ele e defina os endereços MAC no inventário do host.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.create",
    "params": {
        "host": "Linux server",
        "interfaces": [
            {
                "type": 1,
                "main": 1,
                "useip": 1,
                "ip": "192.168.3.1",
                "dns": "",
                "port": "10050"
            }
        ],
        "groups": [
            {
                "groupid": "50"
            }
        ],
        "tags": [
            {
                "tag": "host-name",
                "value": "linux-server"
            }
        ],
        "templates": [
            {
                "templateid": "20045"
            }
        ],
        "macros": [
            {
                "macro": "{$USER_ID}",
                "value": "123321"
            },
            {
                "macro": "{$USER_LOCATION}",
                "value": "0:0:0",
                "description": "latitude, longitude and altitude coordinates"
            }
        ],
        "inventory_mode": 0,
        "inventory": {
            "macaddress_a": "01234",
            "macaddress_b": "56768"
        }
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "hostids": [
            "107819"
        ]
    },
    "id": 1
}
```

[comment]: # ({/5fdc5df1-26320041})

[comment]: # ({0ae07890-9572ca08})
#### Criando um host com interface SNMP

Crie um host chamado "SNMP host" com uma interface SNMPv3 com detalhes.

[Request](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.create",
    "params": {
        "host": "SNMP host",
        "interfaces": [
            {
                "type": 2,
                "main": 1,
                "useip": 1,
                "ip": "127.0.0.1",
                "dns": "",
                "port": "161",
                "details": {
                    "version": 3,
                    "bulk": 0,
                    "securityname": "mysecurityname",
                    "contextname": "",
                    "securitylevel": 1
                }
            }
        ],
        "groups": [
            {
                "groupid": "4"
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
        "hostids": [
            "10658"
        ]
    },
    "id": 1
}
```

[comment]: # ({/0ae07890-9572ca08})

[comment]: # ({44acfb2a-4c198338})
#### Criando um host com criptografia PSK

Crie um host chamado "PSK host" com criptografia PSK configurada.
Observe que o host deve ser [pré-configurado para usar PSK](/manual/encryption/using_pre_shared_keys#configuring-psk-for-server-agent-communication-example).

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.create",
    "params": {
        "host": "PSK host",
        "interfaces": [
            {
                "type": 1,
                "ip": "192.168.3.1",
                "dns": "",
                "port": "10050",
                "useip": 1,
                "main": 1
            }
        ],
        "groups": [
            {
                "groupid": "2"
            }
        ],
        "tls_accept": 2,
        "tls_connect": 2,
        "tls_psk_identity": "PSK 001",
        "tls_psk": "1f87b595725ac58dd977beef14b97461a7c1045b9a1c963065002c5473194952"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "hostids": [
            "10590"
        ]
    },
    "id": 1
}
```

[comment]: # ({/44acfb2a-4c198338})

[comment]: # ({46a2cfaa-14d80b7d})
#### Criando um host monitorado por um proxy

Crie um host que será monitorado pelo proxy com ID "1".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.create",
    "params": {
        "host": "Host monitored by proxy",
        "groups": [
            {
                "groupid": "2"
            }
        ],
        "monitored_by": 1,
        "proxyid": 1
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "hostids": [
            "10591"
        ]
    },
    "id": 1
}
```

[comment]: # ({/46a2cfaa-14d80b7d})

[comment]: # ({4b4ad6bd-472519f8})
#### Criando um host monitorado por um grupo de proxy

Crie um host que será monitorado por um grupo de proxy com ID "1".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.create",
    "params": {
        "host": "Host monitored by proxy group",
        "groups": [
            {
                "groupid": "2"
            }
        ],
        "monitored_by": 2,
        "proxy_groupid": 1
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "hostids": [
            "10592"
        ]
    },
    "id": 1
}
```

[comment]: # ({/4b4ad6bd-472519f8})

[comment]: # ({2b047796-203ca033})
### Veja também

-   [Grupo de hosts](/manual/api/reference/hostgroup/object#host-group)
-   [Template](/manual/api/reference/template/object#template)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)
-   [Interface de host](/manual/api/reference/hostinterface/object#host-interface)
-   [Inventário de host](object#host-inventory)
-   [Tag de host](object#host-tag)
-   [Proxy](/manual/api/reference/proxy/object#proxy)
-   [Grupo de proxies](/manual/api/reference/proxygroup/object#proxy-group)

[comment]: # ({/2b047796-203ca033})

[comment]: # ({f7e47995-f7e47995})
### Fonte

CHost::create() em *ui/include/classes/api/services/CHost.php*.

[comment]: # ({/f7e47995-f7e47995})

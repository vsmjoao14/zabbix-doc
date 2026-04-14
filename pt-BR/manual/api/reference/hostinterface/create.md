[comment]: # ({0bfa3a60-0bfa3a60})
## hostinterface.create

[comment]: # ({/0bfa3a60-0bfa3a60})

[comment]: # ({c7c96547-e87d74af})
### Descrição

`object hostinterface.create(object/array hostInterfaces)`

Este método permite criar novas interfaces de host.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/c7c96547-e87d74af})

[comment]: # ({28a24291-e81b8e01})
### Parâmetros

`(object/array)` Interfaces de host a serem criadas.

O método aceita interfaces de host com as [propriedades padrão da interface de host](object#host-interface).

[comment]: # ({/28a24291-e81b8e01})

[comment]: # ({4b59ae6b-4b59ae6b})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host criado
interfaces sob a propriedade `interfaceids`. A ordem do retorno
Os IDs correspondem à ordem das interfaces de host passadas.

[comment]: # ({/4b59ae6b-4b59ae6b})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({12d64d13-150295f4})
#### Criar uma nova interface

Crie uma interface de agent secundária de IP no host "30052".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostinterface.create",
    "params": {
        "hostid": "30052",
        "main": "0",
        "type": "1",
        "useip": "1",
        "ip": "127.0.0.1",
        "dns": "",
        "port": "10050"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "interfaceids": [
            "30062"
        ]
    },
    "id": 1
}
```

[comment]: # ({/12d64d13-150295f4})

[comment]: # ({50caf3a1-c22176c4})
#### Criar uma interface com detalhes SNMP

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostinterface.create",
    "params": {
        "hostid": "10456",
        "main": "0",
        "type": "2",
        "useip": "1",
        "ip": "127.0.0.1",
        "dns": "",
        "port": "1601",
        "details": {
            "version": "2",
            "bulk": "1",
            "community": "{$SNMP_COMMUNITY}"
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
        "interfaceids": [
            "30063"
        ]
    },
    "id": 1
}
```

[comment]: # ({/50caf3a1-c22176c4})

[comment]: # ({9afed0b0-9afed0b0})
### Veja também

- [hostinterface.massadd](massadd)
- [host.massadd](/manual/api/reference/host/massadd)

[comment]: # ({/9afed0b0-9afed0b0})

[comment]: # ({5b41f219-5b41f219})
### Fonte

CHostInterface::create() em
*ui/include/classes/api/services/CHostInterface.php*.

[comment]: # ({/5b41f219-5b41f219})

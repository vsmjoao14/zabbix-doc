[comment]: # ({9230837a-9230837a})
## hostinterface.massremove

[comment]: # ({/9230837a-9230837a})

[comment]: # ({75214f21-4559aff6})
### Descrição

`object hostinterface.massremove(object parameters)`

Este método permite remover interfaces de host dos hosts fornecidos.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/75214f21-4559aff6})

[comment]: # ({a7252dca-8970fdbb})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos hosts a serem atualizados e
as interfaces a serem removidas.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|interfaces|object/array|[Interfaces de host](/manual/api/reference/hostinterface/object) a serem removidas dos hosts fornecidos.<br><br>O objeto de interface de host deve ter apenas as propriedades `ip`, `dns` e `port` definidas.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|hostids|ID/array|IDs dos hosts a serem atualizados.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/a7252dca-8970fdbb})

[comment]: # ({61a8b976-61a8b976})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host excluído
interfaces sob a propriedade `interfaceids`.

[comment]: # ({/61a8b976-61a8b976})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({c2d2ec7c-cceffaf2})
#### Removendo interfaces

Remove a interface SNMP "127.0.0.1" de dois hosts.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostinterface.massremove",
    "params": {
        "hostids": [
            "30050",
            "30052"
        ],
        "interfaces": {
            "dns": "",
            "ip": "127.0.0.1",
            "port": "161"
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
            "30069",
            "30070"
        ]
    },
    "id": 1
}
```

[comment]: # ({/c2d2ec7c-cceffaf2})

[comment]: # ({a3245281-a3245281})
### Veja também

- [hostinterface.delete](excluir)
- [host.massremove](/manual/api/reference/host/massremove)

[comment]: # ({/a3245281-a3245281})

[comment]: # ({6853cf7a-6853cf7a})
### Fonte

CHostInterface::massRemove() em
*ui/include/classes/api/services/CHostInterface.php*.

[comment]: # ({/6853cf7a-6853cf7a})

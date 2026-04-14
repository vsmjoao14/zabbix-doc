[comment]: # ({fff19f5f-fff19f5f})
## hostinterface.massadd

[comment]: # ({/fff19f5f-fff19f5f})

[comment]: # ({5e6b661e-30999da7})
### Descrição

`object hostinterface.massadd(object parameters)`

Este método permite adicionar simultaneamente interfaces de host a vários hosts.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/5e6b661e-30999da7})

[comment]: # ({682252be-35c0864e})
### Parâmetros

`(object)` Parâmetros contendo as interfaces de host a serem criadas nos hosts fornecidos.

O método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|interfaces|object/array|[Interfaces de host](/manual/api/reference/hostinterface/object) a serem criadas nos hosts fornecidos.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|hosts|object/array|[Hosts](/manual/api/reference/host/object) a serem atualizados.<br><br>Os hosts devem ter apenas a propriedade `hostid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/682252be-35c0864e})

[comment]: # ({88283807-88283807})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host criado
interfaces sob a propriedade `interfaceids`.

[comment]: # ({/88283807-88283807})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({707ed219-ad87458a})
#### Criando interfaces

Crie uma interface em dois hosts.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostinterface.massadd",
    "params": {
        "hosts": [
            {
                "hostid": "30050"
            },
            {
                "hostid": "30052"
            }
        ],
        "interfaces": {
            "dns": "",
            "ip": "127.0.0.1",
            "main": 0,
            "port": "10050",
            "type": 1,
            "useip": 1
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

[comment]: # ({/707ed219-ad87458a})

[comment]: # ({a2a46209-a2a46209})
### Veja também

- [hostinterface.create](criar)
- [host.massadd](/manual/api/reference/host/massadd)
- [Host](/manual/api/reference/host/object#host)

[comment]: # ({/a2a46209-a2a46209})

[comment]: # ({9b65afcc-9b65afcc})
### Fonte

CHostInterface::massAdd() em
*ui/include/classes/api/services/CHostInterface.php*.

[comment]: # ({/9b65afcc-9b65afcc})

[comment]: # ({92a86fab-92a86fab})
# proxy.update

[comment]: # ({/92a86fab-92a86fab})

[comment]: # ({dc390ed1-381a99b9})
### Descrição

`object proxy.update(object/array proxies)`

Este método permite atualizar proxies existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/dc390ed1-381a99b9})

[comment]: # ({a2aae7a9-4d6a0721})
### Parâmetros

`(object/array)` Propriedades do proxy a serem atualizadas.

A propriedade `proxyid` deve ser definida para cada proxy, todas as outras propriedades são opcionais. Somente as propriedades passadas
serão atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão do proxy](object#proxy), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|hosts|array|[Hosts](/manual/api/reference/host/object) a serem monitorados pelo proxy.<br>Se um host já for monitorado por um proxy diferente, ele será reatribuído ao proxy atual.<br><br>Os hosts devem ter apenas a propriedade `hostid` definida.|

[comment]: # ({/a2aae7a9-4d6a0721})

[comment]: # ({3cd30381-bab02241})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos proxies atualizados na propriedade `proxyids`.

[comment]: # ({/3cd30381-bab02241})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({f3b77dc6-3613ce9a})
#### Alterar hosts monitorados por um proxy

Atualize o proxy para monitorar os dois hosts fornecidos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "proxy.update",
    "params": {
        "proxyid": "10293",
        "hosts": [
            {
                "hostid": "10294"
            },
            {
                "hostid": "10295"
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
        "proxyids": [
            "10293"
        ]
    },
    "id": 1
}
```

[comment]: # ({/f3b77dc6-3613ce9a})

[comment]: # ({4d08d07f-f06b99dc})
#### Alterar o status do proxy

Altere o proxy para um proxy ativo e renomeie-o para "Active proxy".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "proxy.update",
    "params": {
        "proxyid": "10293",
        "name": "Active proxy",
        "operating_mode": "0"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "proxyids": [
            "10293"
        ]
    },
    "id": 1
}
```

[comment]: # ({/4d08d07f-f06b99dc})

[comment]: # ({25ad64e6-005925e5})
#### Adicionar um proxy a um grupo de proxy

Atualize o proxy com ID "5" e adicione-o ao grupo de proxy com ID "1".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "proxy.create",
    "params": {
        "proxyid": "5",
        "proxy_groupid": "1",
        "local_address": "127.0.0.1"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "proxyids": [
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/25ad64e6-005925e5})

[comment]: # ({ffb6ee14-273e0fd8})
### Veja também

-   [Host](/manual/api/reference/host/object#host)
-   [Grupo de proxy](/manual/api/reference/proxygroup/object#proxy-group)

[comment]: # ({/ffb6ee14-273e0fd8})

[comment]: # ({8237a78a-8237a78a})
### Fonte

CProxy::update() in *ui/include/classes/api/services/CProxy.php*.

[comment]: # ({/8237a78a-8237a78a})

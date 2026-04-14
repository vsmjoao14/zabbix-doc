[comment]: # ({07099686-07099686})
# proxy.create

[comment]: # ({/07099686-07099686})

[comment]: # ({31fbd044-e0abed38})
### Descrição

`object proxy.create(object/array proxies)`

Este método permite criar novos proxies.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/31fbd044-e0abed38})

[comment]: # ({a829480f-fc26a415})
### Parâmetros

`(object/array)` Proxies a serem criados.

Além das [propriedades padrão do proxy](object#proxy), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|hosts|array|[Hosts](/manual/api/reference/host/object) a serem monitorados pelo proxy.<br>Se um host já estiver sendo monitorado por um proxy diferente, ele será reatribuído ao proxy atual.<br><br>Os hosts devem ter apenas a propriedade `hostid` definida.|

[comment]: # ({/a829480f-fc26a415})

[comment]: # ({41544960-606a1465})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos proxies criados na propriedade `proxyids`. A ordem dos IDs retornados corresponde à ordem dos proxies passados.

[comment]: # ({/41544960-606a1465})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({764b3ef4-86fb9238})
#### Criar um proxy ativo

Crie um proxy de ação "Proxy ativo" e atribua um host para ser monitorado por ele.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "proxy.create",
    "params": {
        "name": "Active proxy",
        "operating_mode": "0",
        "hosts": [
            {
                "hostid": "10279"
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
            "10280"
        ]
    },
    "id": 1
}
```

[comment]: # ({/764b3ef4-86fb9238})

[comment]: # ({d78d12a8-8e1098f9})
#### Criar um proxy passivo

Crie um proxy passivo "Passive proxy" e atribua dois hosts para serem monitorados por ele.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "proxy.create",
    "params": {
        "name": "Passive proxy",
        "operating_mode": "1",
        "address": "127.0.0.1",
        "port": "10051",
        "hosts": [
            {
                "hostid": "10192"
            },
            {
                "hostid": "10139"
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
            "10284"
        ]
    },
    "id": 1
}
```

[comment]: # ({/d78d12a8-8e1098f9})

[comment]: # ({592f2c7c-10f6235e})
#### Criando um proxy e adicionando-o a um grupo de proxies

Crie um proxy ativo "Active proxy" e adicione-o ao grupo de proxies com ID "1".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "proxy.create",
    "params": {
        "name": "Active proxy",
        "proxy_groupid": "1",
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
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/592f2c7c-10f6235e})

[comment]: # ({ffb6ee14-273e0fd8})
### Veja também

-   [Host](/manual/api/reference/host/object#host)
-   [Grupo de proxy](/manual/api/reference/proxygroup/object#proxy-group)

[comment]: # ({/ffb6ee14-273e0fd8})

[comment]: # ({453e4545-453e4545})
### Fonte

CProxy::create() in *ui/include/classes/api/services/CProxy.php*.

[comment]: # ({/453e4545-453e4545})

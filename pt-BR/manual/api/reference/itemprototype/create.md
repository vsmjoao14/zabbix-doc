[comment]: # ({450c25c2-450c25c2})
# itemprototype.create

[comment]: # ({/450c25c2-450c25c2})

[comment]: # ({95b293d4-0ad3a6f6})
### Descrição

`object itemprototype.create(object/array itemPrototypes)`

Este método permite criar novos protótipos de item.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/95b293d4-0ad3a6f6})

[comment]: # ({f92fc348-56c4ce2f})
### Parâmetros

`(object/array)` Prototipo de item a ser criado.

Além das [propriedades padrão do protótipo de item](object#item-prototype), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|ruleid|ID|ID da [regra LLD](/manual/api/reference/discoveryrule/object#lld-rule) à qual o item pertence.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|preprocessing|array|Opções de [pré-processamento do protótipo de item](/manual/api/reference/itemprototype/object#item-prototype-preprocessing).|
|tags|array|[Tags do protótipo de item](/manual/api/reference/itemprototype/object#item-prototype-tag).|

[comment]: # ({/f92fc348-56c4ce2f})

[comment]: # ({4682a6ee-4682a6ee})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do item criado
protótipos sob a propriedade `itemids`. A ordem dos IDs retornados
corresponde à ordem dos protótipos de itens passados.

[comment]: # ({/4682a6ee-4682a6ee})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({a96d5464-9956fee4})
#### Criando um protótipo de item

Crie um protótipo de item para monitorar o espaço livre em disco em um sistema de arquivos descoberto.
Os itens descobertos devem ser itens numéricos do agent Zabbix atualizados a cada 30 segundos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "itemprototype.create",
    "params": {
        "name": "Free disk space on {#FSNAME}",
        "key_": "vfs.fs.size[{#FSNAME},free]",
        "hostid": "10197",
        "ruleid": "27665",
        "type": 0,
        "value_type": 3,
        "interfaceid": "112",
        "delay": "30s"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "27666"
        ]
    },
    "id": 1
}
```

[comment]: # ({/a96d5464-9956fee4})

[comment]: # ({b8963302-d22f43ae})
#### Criando um protótipo de item com pré-processamento

Crie um item usando alteração por segundo e um multiplicador personalizado como um segundo passo.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "itemprototype.create",
    "params": {
        "name": "Incoming network traffic on {#IFNAME}",
        "key_": "net.if.in[{#IFNAME}]",
        "hostid": "10001",
        "ruleid": "27665",
        "type": 0,
        "value_type": 3,
        "delay": "60s",
        "units": "bps",
        "interfaceid": "1155",
        "preprocessing": [
            {
                "type": 10,
                "params": "",
                "error_handler": 0,
                "error_handler_params": ""
            },
            {
                "type": 1,
                "params": "8",
                "error_handler": 2,
                "error_handler_params": "10"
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
        "itemids": [
            "44211"
        ]
    },
    "id": 1
}
```

[comment]: # ({/b8963302-d22f43ae})

[comment]: # ({7962580a-76dad6d6})
#### Criando um protótipo de item dependente

Crie um protótipo de item dependente para o protótipo de item mestre com ID 44211.
Somente dependências no mesmo host (template/regra de descoberta) são permitidas,
portanto, o item mestre e o item dependente devem ter o mesmo hostid e ruleid.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "itemprototype.create",
    "params": {
      "hostid": "10001",
      "ruleid": "27665",
      "name": "Dependent test item prototype",
      "key_": "dependent.prototype",
      "type": 18,
      "master_itemid": "44211",
      "value_type": 3
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "44212"
        ]
    },
    "id": 1
}
```

[comment]: # ({/7962580a-76dad6d6})

[comment]: # ({8b7da656-94e7709f})
#### Criar protótipo de item HTTP agent

Crie um protótipo de item com URL usando macro de usuário, campos de consulta e cabeçalhos personalizados.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "itemprototype.create",
    "params": {
        "type": "19",
        "hostid": "10254",
        "ruleid": "28256",
        "interfaceid": "2",
        "name": "api item prototype example",
        "key_": "api_http_item",
        "value_type": 3,
        "url": "{$URL_PROTOTYPE}",
        "query_fields": [
            {
                "name": "min",
                "value": "10"
            },
            {
                "name": "max",
                "value" "100"
            }
        ],
        "headers": [
            {
                "name": "X-Source",
                "value": "api"
            }
        ],
        "delay": "35"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "28305"
        ]
    },
    "id": 1
}
```

[comment]: # ({/8b7da656-94e7709f})

[comment]: # ({c3cae877-9e8477fc})
#### Criar protótipo de item de script

Crie uma coleta de dados simples usando um protótipo de item de script.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "itemprototype.create",
    "params": {
        "name": "Script example",
        "key_": "custom.script.itemprototype",
        "hostid": "12345",
        "type": 21,
        "value_type": 4,
        "params": "var request = new HttpRequest();\nreturn request.post(\"https://postman-echo.com/post\", JSON.parse(value));",
        "parameters": [
            {
                "name": "host",
                "value": "{HOST.CONN}"
            }
        ],
        "timeout": "6s",
        "delay": "30s"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "itemids": [
            "23865"
        ]
    },
    "id": 1
}
```

[comment]: # ({/c3cae877-9e8477fc})

[comment]: # ({4f193e2e-4f193e2e})
### Fonte

CItemPrototype::create() in
*ui/include/classes/api/services/CItemPrototype.php*.

[comment]: # ({/4f193e2e-4f193e2e})

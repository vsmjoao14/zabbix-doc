[comment]: # ({34f25b55-34f25b55})
# apiinfo.versão

[comment]: # ({/34f25b55-34f25b55})

[comment]: # ({bc32199a-bc32199a})
### Descrição

`string apiinfo.version(array)`

Este método permite recuperar a versão da API do Zabbix.

::: não importante
Este método está disponível apenas para não autenticados
usuários e deve ser chamado sem o parâmetro `auth` no JSON-RPC
solicitação.
:::

[comment]: # ({/bc32199a-bc32199a})

[comment]: # ({4fa8a419-4fa8a419})
### Parâmetros

`(array)` O método aceita um array vazio.

[comment]: # ({/4fa8a419-4fa8a419})

[comment]: # ({53521d11-53521d11})
### Valores de retorno

`(string)` Retorna a versão da API do Zabbix.

::: dica
A partir do Zabbix 2.0.4 a versão da API
corresponde à versão do Zabbix.
:::

[comment]: # ({/53521d11-53521d11})

[comment]: # ({b41637d2-b41637d2})
#### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({aeb6b774-6ba4bdd0})
#### Recuperando a versão da API

Recupera a versão da API do Zabbix.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "apiinfo.version",
    "params": [],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": "7.0.0",
    "id": 1
}
```

[comment]: # ({/aeb6b774-6ba4bdd0})

[comment]: # ({25499b5e-25499b5e})
### Fonte

CAPIInfo::version() em *ui/include/classes/api/services/CAPIInfo.php*.

[comment]: # ({/25499b5e-25499b5e})

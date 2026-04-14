[comment]: # ({6698fb90-6698fb90})
# valuemap.create

[comment]: # ({/6698fb90-6698fb90})

[comment]: # ({34b10afc-37547a16})
### Descrição

`object valuemap.create(object/array valuemaps)`

Este método permite criar novos mapas de valores.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/34b10afc-37547a16})

[comment]: # ({82893d24-efa9b6ec})
### Parâmetros

`(object/array)` Mapas de valores a serem criados.

O método aceita mapas de valores com as [propriedades padrão do mapa de valores](object#value-map).

[comment]: # ({/82893d24-efa9b6ec})

[comment]: # ({6809040a-6809040a})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos mapas de valores criados na propriedade `valuemapids`. A ordem dos IDs retornados corresponde à ordem dos mapas de valores passados.

[comment]: # ({/6809040a-6809040a})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({07a2014d-ace763eb})
#### Criando um mapa de valores

Crie um mapa de valores com dois mapeamentos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "valuemap.create",
    "params": {
        "hostid": "50009",
        "name": "Service state",
        "mappings": [
            {
                "type": "1",
                "value": "1",
                "newvalue": "Up"
            },
            {
                "type": "5",
                "newvalue": "Down"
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
        "valuemapids": [
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/07a2014d-ace763eb})

[comment]: # ({58f99a13-58f99a13})
### Fonte

CValueMap::create() in *ui/include/classes/api/services/CValueMap.php*.

[comment]: # ({/58f99a13-58f99a13})

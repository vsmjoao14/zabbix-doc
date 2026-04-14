[comment]: # ({000fdd04-000fdd04})
## graph.create

[comment]: # ({/000fdd04-000fdd04})

[comment]: # ({c0a9ce2e-e0ee1e5d})
### Descrição

`object graph.create(object/array graphs)`

Este método permite criar novos gráficos.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/c0a9ce2e-e0ee1e5d})

[comment]: # ({80694c55-fc8b02f4})
### Parâmetros

`(object/array)` Gráficos a serem criados.

Além das [propriedades padrão do gráfico](object#graph), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|gitems|array|[Itens do gráfico](/manual/api/reference/graphitem/object) a serem criados para o gráfico.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/80694c55-fc8b02f4})

[comment]: # ({d64b873d-d64b873d})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos gráficos criados
sob a propriedade `graphids`. A ordem dos IDs retornados corresponde à
ordem dos gráficos passados.

[comment]: # ({/d64b873d-d64b873d})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({a5d4a0e3-cd12048c})
#### Criando um gráfico

Crie um gráfico com dois items.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "graph.create",
    "params": {
        "name": "MySQL bandwidth",
        "width": 900,
        "height": 200,
        "gitems": [
            {
                "itemid": "22828",
                "color": "00AA00"
            },
            {
                "itemid": "22829",
                "color": "3333FF"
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
        "graphids": [
            "652"
        ]
    },
    "id": 1
}
```

[comment]: # ({/a5d4a0e3-cd12048c})

[comment]: # ({9c4b324a-88266563})
### Veja também

-   [Item de gráfico](/manual/api/reference/graphitem/object#graph-item)

[comment]: # ({/9c4b324a-88266563})

[comment]: # ({4e535c8e-4e535c8e})
### Fonte

CGraph::create() em *ui/include/classes/api/services/CGraph.php*.

[comment]: # ({/4e535c8e-4e535c8e})

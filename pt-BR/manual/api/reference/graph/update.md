[comment]: # ({d2516189-d2516189})
# graph.update

[comment]: # ({/d2516189-d2516189})

[comment]: # ({5971d417-992bc0de})
### Descrição

`object graph.update(object/array graphs)`

Este método permite atualizar gráficos existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/5971d417-992bc0de})

[comment]: # ({93450c39-72c99624})
### Parâmetros

`(object/array)` Propriedades do gráfico a serem atualizadas.

A propriedade `graphid` deve ser definida para cada gráfico, todas as outras propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão do gráfico](object#graph), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|gitems|array|[Itens do gráfico](/manual/api/reference/graphitem/object) para substituir os itens do gráfico existentes. Se um item do gráfico tiver a propriedade `gitemid` definida, ele será atualizado; caso contrário, um novo item do gráfico será criado.|

[comment]: # ({/93450c39-72c99624})

[comment]: # ({9a0b4500-9a0b4500})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos gráficos atualizados
sob a propriedade `graphids`.

[comment]: # ({/9a0b4500-9a0b4500})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({fdd1e9a6-7b33f5ce})
#### Definindo o máximo para a escala Y

Defina o máximo da escala Y para um valor fixo de 100.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "graph.update",
    "params": {
        "graphid": "439",
        "ymax_type": 1,
        "yaxismax": 100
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
            "439"
        ]
    },
    "id": 1
}
```

[comment]: # ({/fdd1e9a6-7b33f5ce})

[comment]: # ({84b1446b-84b1446b})
### Fonte

CGraph::update() em *ui/include/classes/api/services/CGraph.php*.

[comment]: # ({/84b1446b-84b1446b})

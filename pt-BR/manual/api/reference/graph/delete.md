[comment]: # ({cf547db2-cf547db2})
# graph.delete

[comment]: # ({/cf547db2-cf547db2})

[comment]: # ({f46de7e0-c740de99})
### Descrição

`object graph.delete(array graphIds)`

Este método permite excluir gráficos.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/f46de7e0-c740de99})

[comment]: # ({54514063-54514063})
### Parâmetros

`(array)` IDs dos gráficos a serem excluídos.

[comment]: # ({/54514063-54514063})

[comment]: # ({eb5c8bd8-eb5c8bd8})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos gráficos excluídos
sob a propriedade `graphids`.

[comment]: # ({/eb5c8bd8-eb5c8bd8})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({44ebaf66-3a78f2ec})
#### Excluindo múltiplos gráficos

Exclua dois gráficos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "graph.delete",
    "params": [
        "652",
        "653"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "graphids": [
            "652",
            "653"
        ]
    },
    "id": 1
}
```

[comment]: # ({/44ebaf66-3a78f2ec})

[comment]: # ({e06af123-e06af123})
### Fonte

CGraph::delete() em *ui/include/classes/api/services/CGraph.php*.

[comment]: # ({/e06af123-e06af123})

[comment]: # ({576421be-576421be})
## graphprototype.create

[comment]: # ({/576421be-576421be})

[comment]: # ({e23e6a64-fc8d3493})
### Descrição

`object graphprototype.create(object/array graphPrototypes)`

Este método permite criar novos protótipos de gráficos.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/e23e6a64-fc8d3493})

[comment]: # ({807fd05e-9beca929})
### Parâmetros

`(object/array)` Protótipos de gráficos a serem criados.

Além das [propriedades padrão do protótipo de gráfico](object#graph-prototype), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|gitems|array|[Itens de gráfico](/manual/api/reference/graphitem/object) a serem criados para os protótipos de gráficos. Os itens de gráfico podem referenciar tanto items quanto protótipos de item, mas pelo menos um protótipo de item deve estar presente.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/807fd05e-9beca929})

[comment]: # ({f1317691-f1317691})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do gráfico criado
protótipos sob a propriedade `graphids`. A ordem dos IDs retornados
corresponde à ordem dos protótipos de grafos passados.

[comment]: # ({/f1317691-f1317691})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({89fcb1e2-24ec4c22})
#### Criando um protótipo de gráfico

Crie um protótipo de gráfico com dois items.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "graphprototype.create",
    "params": {
        "name": "Disk space usage {#FSNAME}",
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

[comment]: # ({/89fcb1e2-24ec4c22})

[comment]: # ({9c4b324a-88266563})
### Veja também

-   [Item de gráfico](/manual/api/reference/graphitem/object#graph-item)

[comment]: # ({/9c4b324a-88266563})

[comment]: # ({c4b4834a-c4b4834a})
### Fonte

CGraphPrototype::create() in
*ui/include/classes/api/services/CGraphPrototype.php*.

[comment]: # ({/c4b4834a-c4b4834a})

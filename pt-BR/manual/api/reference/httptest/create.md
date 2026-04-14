[comment]: # ({3c277f74-3c277f74})
# httptest.create

[comment]: # ({/3c277f74-3c277f74})

[comment]: # ({9408d3d8-c4bddb28})
### Descrição

`object httptest.create(object/array webScenarios)`

Este método permite criar novos cenários web.

::: noteclassic
A criação de um cenário web criará automaticamente um conjunto de
[itens de monitoramento web](/manual/web_monitoring/items).
:::

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/9408d3d8-c4bddb28})

[comment]: # ({1f4a424e-5bd5a38b})
### Parâmetros

`(object/array)` Cenários web a serem criados.

Além das [propriedades padrão do cenário web](object#web-scenario), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|steps|array|[Etapas do cenário](/manual/api/reference/httptest/object#scenario-step).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|tags|array|[Tags do cenário web](/manual/api/reference/httptest/object#web-scenario-tag).|

[comment]: # ({/1f4a424e-5bd5a38b})

[comment]: # ({0f4da548-0f4da548})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos cenários 
da web criados na propriedade `httptestids`. A ordem dos 
IDs retornados corresponde à ordem dos cenários da Web passados.

[comment]: # ({/0f4da548-0f4da548})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({5125d2fe-0b10bb11})
#### Criando um cenário web

Crie um cenário web para monitorar a página inicial da empresa. O cenário
terá duas etapas, para verificar a página inicial e a página "Sobre" e
certificar-se de que elas retornam o código de status HTTP 200.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "httptest.create",
    "params": {
        "name": "Homepage check",
        "hostid": "10085",
        "steps": [
            {
                "name": "Homepage",
                "url": "http://example.com",
                "status_codes": "200",
                "no": 1
            },
            {
                "name": "Homepage / About",
                "url": "http://example.com/about",
                "status_codes": "200",
                "no": 2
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
        "httptestids": [
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/5125d2fe-0b10bb11})

[comment]: # ({a776cebb-e8ca015f})
### Veja também

-   [Etapa do cenário](object#scenario-step)

[comment]: # ({/a776cebb-e8ca015f})

[comment]: # ({6b938292-6b938292})
### Fonte

CHttpTest::create() in *ui/include/classes/api/services/CHttpTest.php*.

[comment]: # ({/6b938292-6b938292})

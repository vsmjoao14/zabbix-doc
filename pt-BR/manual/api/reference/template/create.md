[comment]: # ({7f5b147d-7f5b147d})
# template.create

[comment]: # ({/7f5b147d-7f5b147d})

[comment]: # ({82525ddb-d9142f8c})
### Descrição

`object template.create(object/array templates)`

Este método permite criar novas templates.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/82525ddb-d9142f8c})

[comment]: # ({0309410d-95e9c6ad})
### Parâmetros

`(object/array)` Templates a serem criados.

Além das [propriedades padrão do template](object#template), o
método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groups|object/array|[Grupos de template](/manual/api/reference/templategroup/object) aos quais o template será adicionado.<br><br>Os grupos de template devem ter apenas a propriedade `groupid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|tags|object/array|[Tags de template](/manual/api/reference/template/object#template-tag).|
|templates|object/array|[Templates](/manual/api/reference/template/object) a serem vinculados ao template.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.|
|macros|object/array|[Macros de usuário](/manual/api/reference/usermacro/object) a serem criadas para o template.|

[comment]: # ({/0309410d-95e9c6ad})

[comment]: # ({68ed5aa8-68ed5aa8})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos templates criados na propriedade `templateids`. A ordem dos IDs retornados corresponde à ordem dos modelos passados.

[comment]: # ({/68ed5aa8-68ed5aa8})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({47ddcd78-104d61d1})
#### Criando um template

Crie um template com tags e vincule dois templates a este template.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.create",
    "params": {
        "host": "Linux template",
        "groups": {
            "groupid": 1
        },
        "templates": [
            {
                "templateid": "11115"
            },
            {
                "templateid": "11116"
            }
        ],
        "tags": [
            {
                "tag": "host-name",
                "value": "{HOST.NAME}"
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
        "templateids": [
            "11117"
        ]
    },
    "id": 1
}
```

[comment]: # ({/47ddcd78-104d61d1})

[comment]: # ({15290398-15290398})
### Fonte

CTemplate::create() in *ui/include/classes/api/services/CTemplate.php*.

[comment]: # ({/15290398-15290398})

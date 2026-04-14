[comment]: # ({f5d7e62f-f5d7e62f})
# service.create

[comment]: # ({/f5d7e62f-f5d7e62f})

[comment]: # ({b56f2d44-c44d5a50})
### Descrição

`object service.create(object/array services)`

Este método permite criar novos serviços.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/b56f2d44-c44d5a50})

[comment]: # ({9e858498-69be5e01})
### Parâmetros

`(object/array)` serviços a serem criados.

Além das [propriedades padrão do serviço](object#service), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|children|array|[Serviços](/manual/api/reference/service/object#service) filhos a serem vinculados ao serviço.<br><br>Os serviços filhos devem ter apenas a propriedade `serviceid` definida.|
|parents|array|[Serviços](/manual/api/reference/service/object#service) pais a serem vinculados ao serviço.<br><br>Os serviços pais devem ter apenas a propriedade `serviceid` definida.|
|tags|array|[Tags de serviço](/manual/api/reference/service/object#service-tag) a serem criadas para o serviço.|
|problem\_tags|array|[Tags de problema](/manual/api/reference/service/object#problem-tag) a serem criadas para o serviço.|
|status\_rules|array|[Regras de status](/manual/api/reference/service/object#status-rule) a serem criadas para o serviço.|

[comment]: # ({/9e858498-69be5e01})

[comment]: # ({f5eb6cfd-f5eb6cfd})
Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos serviços criados na propriedade `serviceids`. A ordem dos IDs retornados corresponde à ordem dos serviços passados

[comment]: # ({/f5eb6cfd-f5eb6cfd})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({42d64619-fc6bed3c})
#### Criando um serviço

Crie um serviço que será alternado para o estado de problema, se pelo menos um
filho tiver um problema.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "service.create",
    "params": {
        "name": "Server 1",
        "algorithm": 1,
        "sortorder": 1
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "serviceids": [
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/42d64619-fc6bed3c})

[comment]: # ({fda6729e-fda6729e})
### Fonte

CService::create() in *ui/include/classes/api/services/CService.php*.

[comment]: # ({/fda6729e-fda6729e})

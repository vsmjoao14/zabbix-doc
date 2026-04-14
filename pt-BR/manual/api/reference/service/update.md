[comment]: # ({cd4a930c-cd4a930c})
# service.update

[comment]: # ({/cd4a930c-cd4a930c})

[comment]: # ({5044bc6a-79afe9b7})
### Descrição

`object service.update(object/array services)`

Este método permite atualizar serviços existentes.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para obter mais informações.
:::

[comment]: # ({/5044bc6a-79afe9b7})

[comment]: # ({7f072363-5fb5ebb3})
### Parâmetros

`(object/array)` propriedades do serviço a serem atualizadas.

A propriedade `serviceid` deve ser definida para cada serviço, todas as outras
propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas
as outras permanecerão inalteradas.

Além das [propriedades padrão do serviço](object#service), o
método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|children|array|[Serviços](/manual/api/reference/service/object#service) filhos para substituir os serviços filhos atuais.<br><br>Os serviços filhos devem ter apenas a propriedade `serviceid` definida.|
|parents|array|[Serviços](/manual/api/reference/service/object#service) pais para substituir os serviços pais atuais.<br><br>Os serviços pais devem ter apenas a propriedade `serviceid` definida.|
|tags|array|[Tags de serviço](/manual/api/reference/service/object#service-tag) para substituir as tags de serviço atuais.|
|problem\_tags|array|[Tags de problema](/manual/api/reference/service/object#problem-tag) para substituir as tags de problema atuais.|
|status\_rules|array|[Regras de status](/manual/api/reference/service/object#status-rule) para substituir as regras de status atuais.|

[comment]: # ({/7f072363-5fb5ebb3})

[comment]: # ({9465ee4d-9465ee4d})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos serviços atualizados na propriedade `serviceids`.

[comment]: # ({/9465ee4d-9465ee4d})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({3db3fe16-b9918036})
#### Definindo o pai para um serviço

Torne o serviço com ID "3" o pai do serviço com ID "5".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "service.update",
    "params": {
        "serviceid": "5",
        "parents": [
            {
                "serviceid": "3"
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
        "serviceids": [
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/3db3fe16-b9918036})

[comment]: # ({96cfca7d-263b1baa})
#### Adicionando um downtime agendado

Adicione um downtime para o serviço com ID "4" agendado semanalmente de segunda-feira
22:00 até terça-feira 10:00.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "service.update",
    "params": {
        "serviceid": "4",
        "times": [
            {
                "type": "1",
                "ts_from": "165600",
                "ts_to": "201600"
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
        "serviceids": [
            "4"
        ]
    },
    "id": 1
}
```

[comment]: # ({/96cfca7d-263b1baa})

[comment]: # ({fd1b6894-fd1b6894})
### Fonte

CService::update() in *ui/include/classes/api/services/CService.php*.

[comment]: # ({/fd1b6894-fd1b6894})

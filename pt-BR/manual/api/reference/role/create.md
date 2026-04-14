[comment]: # ({312e3a40-312e3a40})
# role.create

[comment]: # ({/312e3a40-312e3a40})

[comment]: # ({58ce01b8-17ca7358})
### Descrição

`object role.create(object/array roles)`

Este método permite criar novas funções.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/58ce01b8-17ca7358})

[comment]: # ({f7c817e8-be3f23e2})
### Parâmetros

`(object/array)` Funções a serem criadas.

Além das [propriedades padrão da função](object#role), o método
aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|rules|array|[Regras de função](object#role-rules) a serem criadas para a função.|

[comment]: # ({/f7c817e8-be3f23e2})

[comment]: # ({f343e9f2-f343e9f2})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos papéis criados na propriedade `roleids`. A ordem dos IDs retornados corresponde à ordem das funções passadas.

[comment]: # ({/f343e9f2-f343e9f2})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({060c032d-7e61457f})
#### Criando uma função

Crie uma função com o tipo "Usuário" e acesso negado a dois elementos da interface do usuário.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "role.create",
    "params": {
        "name": "Operator",
        "type": "1",
        "rules": {
            "ui": [
                {
                    "name": "monitoring.hosts",
                    "status": "0"
                },
                {
                    "name": "monitoring.maps",
                    "status": "0"
                }
            ]
        }
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "roleids": [
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/060c032d-7e61457f})

[comment]: # ({41ff46f7-c3d5b904})
### Veja também

-   [Regras de função](object#role-rules)
-   [Elemento da interface](object#ui-element)
-   [Módulo](object#module)
-   [Ação](object#action)

[comment]: # ({/41ff46f7-c3d5b904})

[comment]: # ({4b30d86c-4b30d86c})
### Fonte

CRole::create() in *ui/include/classes/api/services/CRole.php*.

[comment]: # ({/4b30d86c-4b30d86c})

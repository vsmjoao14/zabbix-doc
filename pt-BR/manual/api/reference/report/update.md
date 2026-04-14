[comment]: # ({fde2c9b2-fde2c9b2})
# report.update

[comment]: # ({/fde2c9b2-fde2c9b2})

[comment]: # ({4abe9d67-3aeb5e9e})
### Descrição

`object report.update(object/array reports)`

Este método permite atualizar relatórios agendados existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/4abe9d67-3aeb5e9e})

[comment]: # ({ee7a5928-e2e33f61})
### Parâmetros

`(object/array)` Propriedades do relatório agendado a serem atualizadas.

A propriedade `reportid` deve ser definida para cada relatório agendado, todas as outras propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão do relatório agendado](object#report), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|users|object/array|[Usuários](object#users) para substituir os usuários atuais atribuídos ao relatório agendado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se `user_groups` não estiver definido|
|user\_groups|object/array|[Grupos de usuários](object#user-groups) para substituir os grupos de usuários atuais atribuídos ao relatório agendado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se `users` não estiver definido|

[comment]: # ({/ee7a5928-e2e33f61})

[comment]: # ({de75bc91-de75bc91})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos relatórios programados atualizados na propriedade `reportids`.

[comment]: # ({/de75bc91-de75bc91})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({b38759b3-3f9e0b32})
#### Desabilitando relatório agendado

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "report.update",
    "params": {
        "reportid": "1",
        "status": "0"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "reportids": [
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/b38759b3-3f9e0b32})

[comment]: # ({24bb6b3b-c52572c8})
### Veja também

-   [Usuários](object#users)
-   [Grupos de usuários](object#user-groups)

[comment]: # ({/24bb6b3b-c52572c8})

[comment]: # ({74d81ce5-74d81ce5})
### Fonte

CReport::update() in *ui/include/classes/api/services/CReport.php*.

[comment]: # ({/74d81ce5-74d81ce5})

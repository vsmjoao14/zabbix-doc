[comment]: # ({e4b5aac4-e4b5aac4})
# action.update

[comment]: # ({/e4b5aac4-e4b5aac4})

[comment]: # ({753e174e-b1673b49})
### Descrição

`object action.update(object/array actions)`

Este método permite atualizar ações existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/753e174e-b1673b49})

[comment]: # ({b2bf859d-703e85ce})
### Parâmetros

`(object/array)` Propriedades da ação a serem atualizadas.

A propriedade `actionid` deve ser definida para cada ação, todas as outras
propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas
as outras permanecerão inalteradas.

Além das [propriedades padrão da ação](object#action), o
método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|filter|object|Objeto [filtro de ação](/manual/api/reference/action/object#action-filter) para substituir o filtro atual.|
|operations|array|[Operações de ação](/manual/api/reference/action/object#action-operation) para substituir as operações existentes.|
|recovery\_operations|array|[Operações de recuperação de ação](/manual/api/reference/action/object#action-recovery-operation) para substituir as operações de recuperação existentes.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se `eventsource` do [objeto Action](/manual/api/reference/action/object#action) estiver definido como "evento criado por um trigger", "evento interno" ou "evento criado na atualização do status do serviço"|
|update\_operations|array|[Operações de atualização de ação](/manual/api/reference/action/object#action-update-operation) para substituir as operações de atualização existentes.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se `eventsource` do [objeto Action](/manual/api/reference/action/object#action) estiver definido como "evento criado por um trigger" ou "evento criado na atualização do status do serviço"|

[comment]: # ({/b2bf859d-703e85ce})

[comment]: # ({8cbaa103-8cbaa103})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs das ações atualizadas
sob a propriedade `actionids`.

[comment]: # ({/8cbaa103-8cbaa103})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({6695ece3-77b78ec5})
#### Desabilitar ação

Desabilite uma ação, ou seja, defina seu status como "1".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "action.update",
    "params": {
        "actionid": "2",
        "status": "1"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "actionids": [
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/6695ece3-77b78ec5})

[comment]: # ({7ab40057-755496f7})
### Veja também

-   [Filtro de ação](object#action-filter)
-   [Operação de ação](object#action-operation)

[comment]: # ({/7ab40057-755496f7})

[comment]: # ({df9f1d35-df9f1d35})
### Fonte

CAction::update() em *ui/include/classes/api/services/CAction.php*.

[comment]: # ({/df9f1d35-df9f1d35})

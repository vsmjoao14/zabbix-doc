[comment]: # ({8703e8df-8703e8df})
# hostgroup.massremove

[comment]: # ({/8703e8df-8703e8df})

[comment]: # ({626e115a-bcf1ded4})
### Descrição

`object hostgroup.massremove(object parameters)`

Este método permite remover objetos relacionados de vários grupos de hosts.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/626e115a-bcf1ded4})

[comment]: # ({474e0105-6b7b7475})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos grupos de hosts a serem atualizados
e os objetos que devem ser removidos.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groupids|ID/array|IDs dos grupos de hosts a serem atualizados.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|hostids|ID/array|IDs dos [hosts](/manual/api/reference/host/object) a serem removidos de todos os grupos de hosts.|

[comment]: # ({/474e0105-6b7b7475})

[comment]: # ({736f3b05-736f3b05})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host atualizado
grupos sob a propriedade `groupids`.

[comment]: # ({/736f3b05-736f3b05})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({31b87672-cf36d4e8})
#### Removendo hosts de grupos de hosts

Remova dois hosts dos grupos de hosts fornecidos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostgroup.massremove",
    "params": {
        "groupids": [
            "5",
            "6"
        ],
        "hostids": [
            "30050",
            "30001"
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
        "groupids": [
            "5",
            "6"
        ]
    },
    "id": 1
}
```

[comment]: # ({/31b87672-cf36d4e8})

[comment]: # ({3700b99d-3700b99d})
### Fonte

CHostGroup::massRemove() in
*ui/include/classes/api/services/CHostGroup.php*.

[comment]: # ({/3700b99d-3700b99d})

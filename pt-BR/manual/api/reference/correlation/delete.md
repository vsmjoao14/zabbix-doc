[comment]: # translation:outdated

[comment]: # ({89029829-89029829})
Método correlation.delete

[comment]: # ({/89029829-89029829})

[comment]: # ({89774c86-4922e104})
### Descrição

`correlação de objeto.delete(ids de correlação de matriz)`

Este método permite excluir correlações.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Ver
[Do utilizador
funções](/manual/web_interface/frontend_sections/administration/user_roles)
Para maiores informações.
:::

[comment]: # ({/89774c86-4922e104})

[comment]: # ({b445698c-b445698c})
### Parâmetros

`(array)` IDs das correlações a serem excluídas.

[comment]: # ({/b445698c-b445698c})

[comment]: # ({855af217-855af217})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do
correlações sob a propriedade `correlationids`.

[comment]: # ({/855af217-855af217})

[comment]: # ({c9f65268-c9f65268})
#### Exemplos

[comment]: # ({/c9f65268-c9f65268})

[comment]: # ({a7a7df8b-bfc49991})
#### Excluir várias correlações

Delete duas correlações.

Solicitação:

``` {.java}
{
    "jsonrpc": "2.0",
    "método": "correlação.excluir",
    "parâmetros": [
        "1",
        "2"
    ],
    "auth": "343baad4f88b4106b9b5961e77437688",
    "id": 1
}
```

Resposta:

``` {.java}
{
    "jsonrpc": "2.0",
    "resultado": {
        "correlaionídeos": [
            "1",
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/a7a7df8b-bfc49991})

[comment]: # ({b0713c0f-b0713c0f})
### Fonte

CCorrelation::delete() em
*ui/include/classes/api/services/CCorrelation.php*.

[comment]: # ({/b0713c0f-b0713c0f})

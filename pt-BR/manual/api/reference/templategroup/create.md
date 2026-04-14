[comment]: # ({c5e721d8-f9e8f670})
# templategroup.create

[comment]: # ({/c5e721d8-f9e8f670})

[comment]: # ({e21431df-b5ff62ed})
### Descrição

`object templategroup.create(object/array templateGroups)`

Este método permite criar novos grupos de templates.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/e21431df-b5ff62ed})

[comment]: # ({5b95c872-6102edd8})
### Parâmetros

`(object/array)` Grupos de template a serem criados. O método aceita grupos de template
com as [propriedades padrão de grupo de template](object#template-group).

[comment]: # ({/5b95c872-6102edd8})

[comment]: # ({cd6782ad-76d53254})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos grupos de template criados na propriedade `groupids`. A ordem dos IDs retornados corresponde à ordem dos grupos de template passados.

[comment]: # ({/cd6782ad-76d53254})

[comment]: # ({b41637d2-e8653e4d})
### Exemplos

[comment]: # ({/b41637d2-e8653e4d})

[comment]: # ({c2e0e8c7-1aca44e8})
#### Criando um grupo de templates

Crie um grupo de templates chamado "Templates/Databases".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "templategroup.create",
    "params": {
        "name": "Templates/Databases"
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
            "107820"
        ]
    },
    "id": 1
}
```

[comment]: # ({/c2e0e8c7-1aca44e8})

[comment]: # ({f3aa7eca-225e8cd3})
### Fonte

CTemplateGroup::create() em
*ui/include/classes/api/services/CTemplateGroup.php*.

[comment]: # ({/f3aa7eca-225e8cd3})

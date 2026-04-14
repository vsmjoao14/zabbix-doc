[comment]: # ({a7242998-a7242998})
# template.delete

[comment]: # ({/a7242998-a7242998})

[comment]: # ({f2213dc2-484b4ad2})
### Descrição

`object template.delete(array templateIds)`

Este método permite excluir templates.

Excluir um template causará a exclusão de todas as entidades do template (items,
triggers, gráficos, etc.). Para deixar as entidades do template nos hosts, mas
excluir o template em si, primeiro desvincule o template dos hosts necessários usando um destes métodos:
[template.update](/manual/api/reference/template/update),
[template.massupdate](/manual/api/reference/template/massupdate),
[host.update](/manual/api/reference/host/update),
[host.massupdate](/manual/api/reference/host/massupdate).

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/f2213dc2-484b4ad2})

[comment]: # ({1fbebaa3-1fbebaa3})
### Parâmetros

`(array)` IDs dos templates a serem deletados.

[comment]: # ({/1fbebaa3-1fbebaa3})

[comment]: # ({fdd33aa6-fdd33aa6})
### Retorno de valores

`(object)` Retorna um objeto contendo os IDs dos templates deletados na propriedade 
`templateids`.

[comment]: # ({/fdd33aa6-fdd33aa6})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({e1eb8f52-3c8960bb})
#### Excluindo múltiplos templates

Exclua dois templates.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.delete",
    "params": [
        "13",
        "32"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "templateids": [
            "13",
            "32"
        ]
    },
    "id": 1
}
```

[comment]: # ({/e1eb8f52-3c8960bb})

[comment]: # ({bfde186e-bfde186e})
### Fonte

CTemplate::delete() in *ui/include/classes/api/services/CTemplate.php*.

[comment]: # ({/bfde186e-bfde186e})

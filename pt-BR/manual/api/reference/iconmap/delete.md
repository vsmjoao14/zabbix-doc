[comment]: # ({5c9f356a-5c9f356a})
# iconmap.delete

[comment]: # ({/5c9f356a-5c9f356a})

[comment]: # ({463105c4-5e250e88})
### Descrição

`object iconmap.delete(array iconMapIds)`

Este método permite excluir mapas de ícones.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/463105c4-5e250e88})

[comment]: # ({f911029a-f911029a})
### Parâmetros

`(array)` IDs dos mapas de ícones a serem excluídos.

[comment]: # ({/f911029a-f911029a})

[comment]: # ({44afa603-44afa603})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos mapas de ícones excluídos
sob a propriedade `iconmapids`.

[comment]: # ({/44afa603-44afa603})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({fdda7695-c7690d07})
#### Excluir vários mapas de ícones

Exclua dois mapas de ícones.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "iconmap.delete",
    "params": [
        "2",
        "5"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "iconmapids": [
            "2",
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/fdda7695-c7690d07})

[comment]: # ({6198efd4-6198efd4})
### Fonte

CIconMap::delete() em *ui/include/classes/api/services/CIconMap.php*.

[comment]: # ({/6198efd4-6198efd4})

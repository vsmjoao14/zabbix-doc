[comment]: # ({59b410c0-59b410c0})
#hostinterface.update

[comment]: # ({/59b410c0-59b410c0})

[comment]: # ({ff3d5f77-253ed57f})
### Descrição

`object hostinterface.update(object/array hostInterfaces)`

Este método permite atualizar interfaces de host existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/ff3d5f77-253ed57f})

[comment]: # ({cafa0d92-a99ac0ad})
### Parâmetros

`(object/array)` [Propriedades da interface do host](object#host-interface) a serem atualizadas.

A propriedade `interfaceid` deve ser definida para cada interface do host, todas as outras propriedades são opcionais. Somente as propriedades fornecidas serão atualizadas, todas as outras permanecerão inalteradas.

[comment]: # ({/cafa0d92-a99ac0ad})

[comment]: # ({d3be3202-d3be3202})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host atualizado
interfaces sob a propriedade `interfaceids`.

[comment]: # ({/d3be3202-d3be3202})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({d6135bbd-eb8b35e8})
#### Alterando a porta da interface do host

Altere a porta de uma interface do host.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostinterface.update",
    "params": {
        "interfaceid": "30048",
        "port": "30050"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "interfaceids": [
            "30048"
        ]
    },
    "id": 1
}
```

[comment]: # ({/d6135bbd-eb8b35e8})

[comment]: # ({97e4c8d0-97e4c8d0})
### Fonte

CHostInterface::update() em
*ui/include/classes/api/services/CHostInterface.php*.

[comment]: # ({/97e4c8d0-97e4c8d0})

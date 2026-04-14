[comment]: # ({f1e165e2-f1e165e2})
# usermacro.createglobal

[comment]: # ({/f1e165e2-f1e165e2})

[comment]: # ({c29b0af1-2655f9fe})
### Descrição

`object usermacro.createglobal(object/array globalMacros)`

Este método permite criar novas macros globais.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/c29b0af1-2655f9fe})

[comment]: # ({ed922cbf-3bf123cd})
### Parâmetros

`(object/array)` Macros globais a serem criadas.

O método aceita macros globais com as [propriedades padrão de macro global](object#global-macro).

[comment]: # ({/ed922cbf-3bf123cd})

[comment]: # ({0b8f323a-0b8f323a})
### Valores de retorno
  
`(object)` Retorna um objeto contendo os IDs das macros globais criadas sob a propriedade `globalmacroids`. A ordem dos IDs retornados corresponde à ordem das macros globais passadas.

[comment]: # ({/0b8f323a-0b8f323a})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({e95df171-752894f1})
#### Criando uma macro global

Crie uma macro global "{$SNMP\_COMMUNITY}" com valor "public".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usermacro.createglobal",
    "params":  {
        "macro": "{$SNMP_COMMUNITY}",
        "value": "public"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "globalmacroids": [
            "6"
        ]
    },
    "id": 1
}
```

[comment]: # ({/e95df171-752894f1})

[comment]: # ({7b4f640f-7b4f640f})
### Fonte

CUserMacro::createGlobal() in
*ui/include/classes/api/services/CUserMacro.php*.

[comment]: # ({/7b4f640f-7b4f640f})

[comment]: # ({83b3ff24-83b3ff24})
# usermacro.create

[comment]: # ({/83b3ff24-83b3ff24})

[comment]: # ({51763cd1-db3d5c68})
### Descrição

`object usermacro.create(object/array hostMacros)`

Este método permite criar novas macros de host.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/51763cd1-db3d5c68})

[comment]: # ({12133973-7c7df9b5})
### Parâmetros

`(object/array)` Macros de host a serem criadas.

O método aceita macros de host com as [propriedades padrão de macro de host](object#host-macro).

[comment]: # ({/12133973-7c7df9b5})

[comment]: # ({bd0c3c49-bd0c3c49})
### Valores de retorno
  
`(object)` Retorna um objeto contendo os IDs das macros de host criadas sob a propriedade `hostmacroids`. A ordem dos IDs retornados corresponde à ordem das macros de host passadas.

[comment]: # ({/bd0c3c49-bd0c3c49})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({b1d03639-7c0da88a})
#### Criando uma macro de host

Crie uma macro de host "{$SNMP\_COMMUNITY}" com o valor "public" no host
"10198".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usermacro.create",
    "params": {
        "hostid": "10198",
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
        "hostmacroids": [
            "11"
        ]
    },
    "id": 1
}
```

[comment]: # ({/b1d03639-7c0da88a})

[comment]: # ({084b8f3c-084b8f3c})
### Fonte

CUserMacro::create() in
*ui/include/classes/api/services/CUserMacro.php*.

[comment]: # ({/084b8f3c-084b8f3c})

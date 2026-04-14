[comment]: # ({04928fa3-04928fa3})
# discoveryrule.copy

[comment]: # ({/04928fa3-04928fa3})

[comment]: # ({4ab80a1a-9c0108a2})
::: notaimportante
Este método está obsoleto e será removido no futuro.
Em vez disso, pode configurar regras LLD em modelos e aplicar esses modelos a outros modelos ou anfitriões, copiando efetivamente as regras LLD para os alvos especificados.
:::

[comment]: # ({/4ab80a1a-9c0108a2})

[comment]: # ({67be7f89-8ae93b5b})
### Descrição

`object discoveryrule.copy(object parameters)`

Este método permite copiar regras LLD com todos os protótipos para os hosts fornecidos.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/67be7f89-8ae93b5b})

[comment]: # ({f027c7b5-47295f20})
### Parâmetros

`(object)` Parâmetros que definem as regras de LLD a serem copiadas e os hosts de destino.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|discoveryids|array|IDs das [regras de LLD](/manual/api/reference/discoveryrule/object#lld-rule) a serem copiadas.|
|hostids|array|IDs dos [hosts](/manual/api/reference/host/object#host) para os quais as regras de LLD serão copiadas.|

[comment]: # ({/f027c7b5-47295f20})

[comment]: # ({b8760eee-b8760eee})
### Valores de retorno

`(boolean)` Retorna `true` se a cópia foi bem sucedida.

[comment]: # ({/b8760eee-b8760eee})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({4bc5adc2-91be874e})
#### Copiar uma regra de LLD para vários hosts

Copie uma regra de LLD para dois hosts.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "discoveryrule.copy",
    "params": {
        "discoveryids": [
            "27426"
        ],
        "hostids": [
            "10196",
            "10197"
        ]
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": true,
    "id": 1
}
```

[comment]: # ({/4bc5adc2-91be874e})

[comment]: # ({823f655b-8870f994})
### Fonte

CDiscoveryRule::copy() em
*ui/include/classes/api/services/CDiscoveryRule.php*.

[comment]: # ({/823f655b-8870f994})

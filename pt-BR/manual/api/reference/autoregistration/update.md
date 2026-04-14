[comment]: # ({38f2889f-38f2889f})
# autoregistration.update

[comment]: # ({/38f2889f-38f2889f})

[comment]: # ({011d2d29-13c79ed6})
### Descrição

`object autoregistration.update(object autoregistration)`

Este método permite atualizar um registro automático existente.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/011d2d29-13c79ed6})

[comment]: # ({5d041d55-dc051772})
### Parâmetros

`(object)` [Propriedades de autorregistro](object#autoregistration) a serem atualizadas.

[comment]: # ({/5d041d55-dc051772})

[comment]: # ({4bb135e8-4bb135e8})
### Valores de retorno

`(boolean )` Retorna boolean true como resultado de uma atualização bem-sucedida.

[comment]: # ({/4bb135e8-4bb135e8})

[comment]: # ({5b287322-d84ea91e})
### Exemplos

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "autoregistration.update",
    "params": {
        "tls_accept": "3",
        "tls_psk_identity": "PSK 001",
        "tls_psk": "11111595725ac58dd977beef14b97461a7c1045b9a1c923453302c5473193478"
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

[comment]: # ({/5b287322-d84ea91e})

[comment]: # ({0e014313-0e014313})
### Fonte

CAutoregistration::update() em
*ui/include/classes/api/services/CAutoregistration.php*.

[comment]: # ({/0e014313-0e014313})

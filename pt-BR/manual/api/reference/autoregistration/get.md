[comment]: # ({8b0c7f00-8b0c7f00})
# autoregistration.get

[comment]: # ({/8b0c7f00-8b0c7f00})

[comment]: # ({a0c78d0c-c6a45cf0})
### Descrição

`object autoregistration.get(object parameters)`

O método permite recuperar o objeto de auto-registro de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/a0c78d0c-c6a45cf0})

[comment]: # ({3a8de98a-24b20f8d})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta apenas um parâmetro.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|output|query|Este parâmetro é descrito no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|

[comment]: # ({/3a8de98a-24b20f8d})

[comment]: # ({805927e0-805927e0})
### Valores de retorno

`(object)` Retorna o objeto de registro automático.

[comment]: # ({/805927e0-805927e0})

[comment]: # ({caa89384-1f25ddf1})
### Exemplos

[Requisição](/manual/api#performing-requests):

```json
{
   "jsonrpc": "2.0",
    "method": "autoregistration.get",
    "params": {
        "output": "extend"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "tls_accept": "3"
    },
    "id": 1
}
```

[comment]: # ({/caa89384-1f25ddf1})

[comment]: # ({c74f8347-c74f8347})
### Fonte

CAutoregistration::get() in
*ui/include/classes/api/services/CAutoregistration.php*.

[comment]: # ({/c74f8347-c74f8347})

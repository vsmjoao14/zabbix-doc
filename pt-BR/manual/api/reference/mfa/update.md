[comment]: # ({f912816c-e746444a})
# mfa.update

[comment]: # ({/f912816c-e746444a})

[comment]: # ({1b80078d-ee53ce7f})
### Descrição

`object mfa.update(object/array MFA methods)`

Este método permite atualizar métodos MFA existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/1b80078d-ee53ce7f})

[comment]: # ({868e083d-f56c8360})
### Parâmetros

`(object/array)` Propriedades do método MFA a serem atualizadas.

A propriedade `mfaid` deve ser definida para cada item, todas as outras propriedades são opcionais.
Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

O método aceita métodos MFA com as [propriedades padrão do método MFA](/manual/api/reference/mfa/object#mfa).

[comment]: # ({/868e083d-f56c8360})

[comment]: # ({58808643-bef7411b})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos métodos MFA atualizados na propriedade `mfaids`.

[comment]: # ({/58808643-bef7411b})

[comment]: # ({b41637d2-d2694a5b})
### Exemplos

[comment]: # ({/b41637d2-d2694a5b})

[comment]: # ({67a32e97-293227b3})
#### Atualizando as propriedades do método

Atualize a função hash para gerar códigos TOTP e o comprimento do código de verificação para o método MFA "Zabbix TOTP" que utiliza senhas descartáveis baseadas em tempo (TOTP).

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "mfa.update",
    "params": {
        "mfaid": "1",
        "hash_function": 3,
        "code_length": 8
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "mfaids": [
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/67a32e97-293227b3})

[comment]: # ({d257758d-55e7adae})
### Fonte

CMfa::update() em *ui/include/classes/api/services/CMfa.php*.

[comment]: # ({/d257758d-55e7adae})

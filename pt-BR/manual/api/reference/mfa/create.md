[comment]: # ({6a21ab39-3ac6704c})
# mfa.create

[comment]: # ({/6a21ab39-3ac6704c})

[comment]: # ({40aabbb7-b5627910})
### Descrição

`object mfa.create(object/array Métodos MFA)`

Este método permite criar novos métodos MFA.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/40aabbb7-b5627910})

[comment]: # ({abca8999-ea339a55})
### Parâmetros

`(object/array)` Métodos MFA a serem criados.

O método aceita métodos MFA com as [propriedades padrão do método MFA](/manual/api/reference/mfa/object#mfa).

[comment]: # ({/abca8999-ea339a55})

[comment]: # ({3bbabc9e-8025b2cc})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos métodos MFA criados na propriedade `mfaids`.
A ordem dos IDs retornados corresponde à ordem dos itens passados.

[comment]: # ({/3bbabc9e-8025b2cc})

[comment]: # ({b41637d2-d25cc781})
### Exemplos

[comment]: # ({/b41637d2-d25cc781})

[comment]: # ({3dbb4346-b7ca3116})
#### Criando métodos de MFA

Crie um método de MFA "Zabbix TOTP" utilizando senhas únicas baseadas em tempo (TOTP), com a função hash para gerar códigos TOTP definida como SHA-1 e o comprimento do código de verificação definido como 6 dígitos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "mfa.create",
    "params": {
        "type": 1,
        "name": "Zabbix TOTP",
        "hash_function": 1,
        "code_length": 6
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

[comment]: # ({/3dbb4346-b7ca3116})

[comment]: # ({fcaf7dc4-0bb24199})
### Fonte

CMfa::create() em *ui/include/classes/api/services/CMfa.php*.

[comment]: # ({/fcaf7dc4-0bb24199})

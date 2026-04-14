[comment]: # ({ca1ffead-f9e8f670})
# userdirectory.update

[comment]: # ({/ca1ffead-f9e8f670})

[comment]: # ({e12dcb91-b5ff62ed})
### Descrição

`object userdirectory.update(object/array userDirectory)`

Este método permite atualizar diretórios de usuários existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
:::

[comment]: # ({/e12dcb91-b5ff62ed})

[comment]: # ({2530a9ee-d99c84a0})
### Parâmetros

`(object/array)` [Propriedades do diretório de usuário](object#user-directory) a serem atualizadas.

A propriedade `userdirectoryid` deve ser definida para cada diretório de usuário, todas as outras propriedades são opcionais.
Apenas as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

[comment]: # ({/2530a9ee-d99c84a0})

[comment]: # ({e5397fc6-e6134a80})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos diretórios de usuários atualizados
na propriedade `userdirectoryids`.

[comment]: # ({/e5397fc6-e6134a80})

[comment]: # ({b41637d2-8e924efa})
### Exemplos

[comment]: # ({/b41637d2-8e924efa})

[comment]: # ({4e45c74e-27b63737})
##### Atualizar a senha de bind para o diretório de usuários

Defina uma nova senha de bind para um diretório de usuários.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "userdirectory.update",
    "params": {
        "userdirectoryid": "3",
        "bind_password": "newldappassword"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "userdirectoryids": [
            "3"
        ]
    },
    "id": 1
}
```

[comment]: # ({/4e45c74e-27b63737})

[comment]: # ({f837b087-7e502f9e})
##### Atualizar mapeamentos para diretório de usuários

Atualize os mapeamentos de grupos de provisionamento e mapeamentos de tipos de mídia para o diretório de usuários "2".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "userdirectory.update",
    "params": {
        "userdirectoryid": "2",
        "provision_media": [
                {
                    "userdirectory_mediaid": "2"
                }
            ],
            "provision_groups": [
                {
                    "name": "Zabbix administrators",
                    "roleid": "2",
                    "user_groups": [
                        {
                            "usrgrpid": "7"
                        },
                        {
                            "usrgrpid": "8"
                        },
                        {
                            "usrgrpid": "11"
                        }
                    ]
                }
            ]
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "userdirectoryids": [
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/f837b087-7e502f9e})

[comment]: # ({954e7426-33fc154f})
### Fonte

CUserDirectory::update() em *ui/include/classes/api/services/CUserDirectory.php*.

[comment]: # ({/954e7426-33fc154f})

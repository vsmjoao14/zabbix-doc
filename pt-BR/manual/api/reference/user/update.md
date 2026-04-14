[comment]: # ({084d9051-084d9051})
# user.update

[comment]: # ({/084d9051-084d9051})

[comment]: # ({131691fb-dbc24bad})
### Descrição

`object user.update(object/array users)`

Este método permite atualizar usuários existentes.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões
para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

::: noteclassic
A força da senha do usuário é validada de acordo com as
regras de política de senha definidas pela API de Autenticação. Veja [API de Autenticação](/manual/api/reference/authentication)
para mais informações.
:::

[comment]: # ({/131691fb-dbc24bad})

[comment]: # ({7e3aeefe-3b478f18})
### Parâmetros

`(object/array)` Propriedades do usuário a serem atualizadas.

A propriedade `userid` deve ser definida para cada usuário, todas as outras propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão do usuário](object#user), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|current_passwd|string|Senha atual do usuário.<br><br>O valor deste parâmetro pode ser uma string vazia se o usuário estiver vinculado a um [diretório de usuários](/manual/api/reference/userdirectory/object).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *somente escrita*<br>- *obrigatório* se `passwd` do [objeto User](object#user) estiver definido e o usuário alterar sua própria senha|
|usrgrps|array|[Grupos de usuários](/manual/api/reference/usergroup/object#user-group) para substituir os grupos de usuários existentes.<br><br>Os grupos de usuários devem ter apenas a propriedade `usrgrpid` definida.|
|medias|array|[Mídias do usuário](/manual/api/reference/user/object#media) para substituir as mídias existentes não provisionadas. As mídias provisionadas podem ser omitidas ao atualizar as mídias.|

[comment]: # ({/7e3aeefe-3b478f18})

[comment]: # ({4c3fb877-4c3fb877})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos usuários atualizados
na propriedade `userids`.

[comment]: # ({/4c3fb877-4c3fb877})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({9e930c76-c0483e48})
#### Renomeando um usuário

Renomeie um usuário para John Doe.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "user.update",
    "params": {
        "userid": "1",
        "name": "John",
        "surname": "Doe"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "userids": [
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/9e930c76-c0483e48})

[comment]: # ({d54d987f-7ae4c491})
#### Alterando a função do usuário

Altere a função de um usuário.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "user.update",
    "params": {
        "userid": "12",
        "roleid": "6"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "userids": [
            "12"
        ]
    },
    "id": 1
}
```

[comment]: # ({/d54d987f-7ae4c491})

[comment]: # ({1083dc26-1083dc26})
### Veja também

-   [Autenticação](/manual/api/reference/authentication)

[comment]: # ({/1083dc26-1083dc26})

[comment]: # ({bbd5a07f-bbd5a07f})
### Fonte

CUser::update() in *ui/include/classes/api/services/CUser.php*.

[comment]: # ({/bbd5a07f-bbd5a07f})

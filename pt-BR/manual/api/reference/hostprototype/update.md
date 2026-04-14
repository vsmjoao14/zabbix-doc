[comment]: # ({c0df6427-c0df6427})
# hostprototype.update

[comment]: # ({/c0df6427-c0df6427})

[comment]: # ({7da22d8d-796670ab})
### Descrição

`object hostprototype.update(object/array hostPrototypes)`

Este método permite atualizar protótipos de host existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/7da22d8d-796670ab})

[comment]: # ({0881900c-50727275})
### Parâmetros

`(object/array)` Propriedades do protótipo de host a serem atualizadas.

A propriedade `hostid` deve ser definida para cada protótipo de host, todas as outras propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão do protótipo de host](object#host-prototype), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groupLinks|array|[Vínculos de grupo](/manual/api/reference/hostprototype/object#group-link) para substituir os vínculos de grupo atuais no protótipo de host.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *somente leitura* para objetos herdados|
|groupPrototypes|array|[Protótipos de grupo](/manual/api/reference/hostprototype/object#group-prototype) para substituir os protótipos de grupo existentes no protótipo de host.<br><br>Todos os protótipos de grupo que não estiverem listados na solicitação serão removidos.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *somente leitura* para objetos herdados|
|macros|object/array|[Macros de usuário](/manual/api/reference/usermacro/object) para substituir as macros de usuário atuais.<br>Todas as macros que não estiverem listadas na solicitação serão removidas.|
|tags|object/array|[Tags do protótipo de host](/manual/api/reference/hostprototype/object#host-prototype-tag) para substituir as tags atuais.<br>Todas as tags que não estiverem listadas na solicitação serão removidas.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *somente leitura* para objetos herdados|
|interfaces|object/array|[Interfaces personalizadas](/manual/api/reference/hostprototype/object#custom-interface) do protótipo de host para substituir as interfaces atuais.<br>O objeto de interface personalizada deve conter todos os seus parâmetros.<br>Todas as interfaces que não estiverem listadas na solicitação serão removidas.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se `custom_interfaces` do [objeto protótipo de host](/manual/api/reference/usermacro/object#host-prototype) estiver definido como "usar interfaces personalizadas dos protótipos de host"<br>- *somente leitura* para objetos herdados|
|templates|object/array|[Templates](/manual/api/reference/template/object) para substituir os templates atualmente vinculados.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.|

[comment]: # ({/0881900c-50727275})

[comment]: # ({c97defa2-c97defa2})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host atualizado
protótipos sob a propriedade `hostids`.

[comment]: # ({/c97defa2-c97defa2})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({b9437ec2-9e34a671})
#### Desabilitando um protótipo de host

Desabilite um protótipo de host, ou seja, defina seu status como "1".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostprototype.update",
    "params": {
        "hostid": "10092",
        "status": 1
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "hostids": [
            "10092"
        ]
    },
    "id": 1
}
```

[comment]: # ({/b9437ec2-9e34a671})

[comment]: # ({4592dcdd-440003e2})
#### Atualizando tags de protótipos de host

Substitua as tags do protótipo de host por novas.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostprototype.update",
    "params": {
        "hostid": "10092",
        "tags": [
            {
                "tag": "datacenter",
                "value": "{#DATACENTER.NAME}"
            },
            {
                "tag": "instance-type",
                "value": "{#INSTANCE_TYPE}"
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
        "hostids": [
            "10092"
        ]
    },
    "id": 1
}
```

[comment]: # ({/4592dcdd-440003e2})

[comment]: # ({5195d3ed-7a7b18a4})
#### Atualizando interfaces personalizadas de protótipos de host

Substitua as interfaces herdadas por interfaces personalizadas de protótipos de host.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostprototype.update",
    "params": {
        "hostid": "10092",
        "custom_interfaces": "1",
        "interfaces": [
            {
                "main": "1",
                "type": "2",
                "useip": "1",
                "ip": "127.0.0.1",
                "dns": "",
                "port": "161",
                "details": {
                    "version": "2",
                    "bulk": "1",
                    "community": "{$SNMP_COMMUNITY}"
                }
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
        "hostids": [
            "10092"
        ]
    },
    "id": 1
}
```

[comment]: # ({/5195d3ed-7a7b18a4})

[comment]: # ({508c69b6-c4a38bf3})
### Veja também

-   [Vínculo de grupo](object#group-link)
-   [Protótipo de grupo](object#group-prototype)
-   [Tag de protótipo de host](object#host-prototype-tag)
-   [Interface personalizada](object#custom-interface)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)

[comment]: # ({/508c69b6-c4a38bf3})

[comment]: # ({a380e3fb-a380e3fb})
### Fonte

CHostPrototype::update() em
*ui/include/classes/api/services/CHostPrototype.php*.

[comment]: # ({/a380e3fb-a380e3fb})

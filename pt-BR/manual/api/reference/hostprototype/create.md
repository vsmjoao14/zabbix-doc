[comment]: # ({984854ac-984854ac})
# hostprototype.create

[comment]: # ({/984854ac-984854ac})

[comment]: # ({3e4ca937-3ddb6b5d})
### Descrição

`object hostprototype.create(object/array hostPrototypes)`

Este método permite criar novos protótipos de host.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/3e4ca937-3ddb6b5d})

[comment]: # ({26303e78-c4127cc1})
### Parâmetros

`(object/array)` Protótipos de host a serem criados.

Além das [propriedades padrão do protótipo de host](object#host-prototype), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groupLinks|array|[Vínculos de grupo](/manual/api/reference/hostprototype/object#group-link) a serem criados para o protótipo de host.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|ruleid|ID|ID da regra LLD à qual o protótipo de host pertence.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|groupPrototypes|array|[Protótipos de grupo](/manual/api/reference/hostprototype/object#group-prototype) a serem criados para o protótipo de host.|
|macros|object/array|[Macros de usuário](/manual/api/reference/usermacro/object) a serem criadas para o protótipo de host.|
|tags|object/array|[Tags do protótipo de host](/manual/api/reference/hostprototype/object#host-prototype-tag).|
|interfaces|object/array|[Interfaces personalizadas](/manual/api/reference/hostprototype/object#custom-interface) do protótipo de host.|
|templates|object/array|[Templates](/manual/api/reference/template/object) a serem vinculados ao protótipo de host.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.|

[comment]: # ({/26303e78-c4127cc1})

[comment]: # ({b9613119-b9613119})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do host criado
protótipos sob a propriedade `hostids`. A ordem dos IDs retornados
corresponde à ordem dos protótipos de host passados.

[comment]: # ({/b9613119-b9613119})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({3f491456-0ce023ac})
#### Criando um protótipo de host

Crie um protótipo de host "{\#VM.NAME}" na regra LLD "23542" com um protótipo de grupo
"{\#HV.NAME}", par de tags "datacenter": "{\#DATACENTER.NAME}"
e interface SNMPv2 personalizada 127.0.0.1:161 com comunidade
{$SNMP\_COMMUNITY}. Vincule-o ao grupo de hosts "2".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostprototype.create",
    "params": {
        "host": "{#VM.NAME}",
        "ruleid": "23542",
        "custom_interfaces": "1",
        "groupLinks": [
            {
                "groupid": "2"
            }
        ],
        "groupPrototypes": [
            {
                "name": "{#HV.NAME}"
            }
        ],
        "tags": [
            {
                "tag": "datacenter",
                "value": "{#DATACENTER.NAME}"
            }
        ],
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
            "10103"
        ]
    },
    "id": 1
}
```

[comment]: # ({/3f491456-0ce023ac})

[comment]: # ({508c69b6-c4a38bf3})
### Veja também

-   [Vínculo de grupo](object#group-link)
-   [Protótipo de grupo](object#group-prototype)
-   [Tag de protótipo de host](object#host-prototype-tag)
-   [Interface personalizada](object#custom-interface)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)

[comment]: # ({/508c69b6-c4a38bf3})

[comment]: # ({4d10a354-4d10a354})
### Fonte

CHostPrototype::create() em
*ui/include/classes/api/services/CHostPrototype.php*.

[comment]: # ({/4d10a354-4d10a354})

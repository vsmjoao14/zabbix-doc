[comment]: # ({02ea8022-02ea8022})
# usermacro.get

[comment]: # ({/02ea8022-02ea8022})

[comment]: # ({78b5ab06-28befc82})
### Descrição

`integer/array usermacro.get(object parameters)`

O método permite recuperar macros de host e globais de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/78b5ab06-28befc82})

[comment]: # ({665d8bba-141835f9})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|globalmacro|flag|Retorna macros globais em vez de macros de host.|
|globalmacroids|ID/array|Retorna apenas macros globais com os IDs fornecidos.|
|groupids|ID/array|Retorna apenas macros de host que pertencem a hosts ou templates dos grupos de hosts ou grupos de templates fornecidos.|
|hostids|ID/array|Retorna apenas macros que pertencem aos hosts ou templates fornecidos.|
|hostmacroids|ID/array|Retorna apenas macros de host com os IDs fornecidos.|
|inherited|boolean|Se definido como `true`, retorna apenas macros de usuário de protótipo de host herdadas de um template.|
|selectHostGroups|query|Retorna grupos de hosts aos quais a macro de host pertence na propriedade [`hostgroups`](/manual/api/reference/hostgroup/object).<br><br>Usado apenas ao recuperar macros de host.|
|selectHosts|query|Retorna hosts aos quais a macro de host pertence na propriedade [`hosts`](/manual/api/reference/host/object).<br><br>Usado apenas ao recuperar macros de host.|
|selectTemplateGroups|query|Retorna grupos de templates aos quais a macro de template pertence na propriedade [`templategroups`](/manual/api/reference/templategroup/object).<br><br>Usado apenas ao recuperar macros de template.|
|selectTemplates|query|Retorna templates aos quais a macro de host pertence na propriedade [`templates`](/manual/api/reference/template/object).<br><br>Usado apenas ao recuperar macros de host.|
|sortfield|string/array|Ordena o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `macro`.|
|countOutput|boolean|Esses parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
|editable|boolean|^|
|excludeSearch|boolean|^|
|filter|object|^|
|limit|integer|^|
|output|query|^|
|preservekeys|boolean|^|
|search|object|^|
|searchByAny|boolean|^|
|searchWildcardsEnabled|boolean|^|
|sortorder|string/array|^|
|startSearch|boolean|^|
|selectGroups<br>(obsoleto)|query|Este parâmetro está obsoleto, por favor use `selectHostGroups` ou `selectTemplateGroups` em seu lugar.<br>Retorna grupos de hosts e grupos de templates aos quais a macro de host pertence na propriedade `groups`.<br><br>Usado apenas ao recuperar macros de host.|

[comment]: # ({/665d8bba-141835f9})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno

`(integer/array)` Retorna:

-   um array de objetos;
-   a contagem de objetos recuperados, se o parâmetro `countOutput`
    tiver sido usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({4540e2f0-7089e052})
#### Recuperando macros de host para um host

Recupere todas as macros de host definidas para o host "10198".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usermacro.get",
    "params": {
        "output": "extend",
        "hostids": "10198"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "hostmacroid": "9",
            "hostid": "10198",
            "macro": "{$INTERFACE}",
            "value": "eth0",
            "description": "",
            "type": "0",
            "automatic": "0"
        },
        {
            "hostmacroid": "11",
            "hostid": "10198",
            "macro": "{$SNMP_COMMUNITY}",
            "value": "public",
            "description": "",
            "type": "0",
            "automatic": "0"
        }
    ],
    "id": 1
}
```

[comment]: # ({/4540e2f0-7089e052})

[comment]: # ({93c3e1f5-29b64a7a})
#### Recuperando macros globais

Recupere todas as macros globais.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usermacro.get",
    "params": {
        "output": "extend",
        "globalmacro": true
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "globalmacroid": "6",
            "macro": "{$SNMP_COMMUNITY}",
            "value": "public",
            "description": "",
            "type": "0"
        }
    ],
    "id": 1
}
```

[comment]: # ({/93c3e1f5-29b64a7a})

[comment]: # ({26db0ec2-26db0ec2})
### Fonte

CUserMacro::get() in *ui/include/classes/api/services/CUserMacro.php*.

[comment]: # ({/26db0ec2-26db0ec2})

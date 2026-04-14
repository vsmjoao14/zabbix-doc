[comment]: # ({896915aa-896915aa})
# template.get

[comment]: # ({/896915aa-896915aa})

[comment]: # ({808af69c-4e400711})
### Descrição

`integer/array template.get(object parameters)`

O método permite recuperar templates de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/808af69c-4e400711})

[comment]: # ({d3a12b20-97f0e40b})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|templateids|ID/array|Retorna apenas templates com os IDs de template fornecidos.|
|groupids|ID/array|Retorna apenas templates que pertencem aos grupos de templates fornecidos.|
|parentTemplateids|ID/array|Retorna apenas templates aos quais o template fornecido está vinculado.|
|hostids|ID/array|Retorna apenas templates que estão vinculados aos hosts/templates fornecidos.|
|graphids|ID/array|Retorna apenas templates que contêm os gráficos fornecidos.|
|itemids|ID/array|Retorna apenas templates que contêm os items fornecidos.|
|triggerids|ID/array|Retorna apenas templates que contêm os triggers fornecidos.|
|with\_items|flag|Retorna apenas templates que possuem items.|
|with\_triggers|flag|Retorna apenas templates que possuem triggers.|
|with\_graphs|flag|Retorna apenas templates que possuem gráficos.|
|with\_httptests|flag|Retorna apenas templates que possuem cenários web.|
|evaltype|integer|[Método de avaliação](/manual/web_interface/frontend_sections/data_collection/hosts#using-filter) da tag.<br><br>Valores possíveis:<br>0 - *(padrão)* E/Ou;<br>2 - Ou.|
|tags|object/array|Retorna apenas templates com as tags fornecidas.<br>Formato: `[{"tag": "<tag>", "value": "<valor>", "operator": "<operador>"}, ...]`.<br>Um array vazio retorna todos os templates.<br><br>Valores possíveis para [operator](/manual/web_interface/frontend_sections/data_collection/hosts#using-filter):<br>0 - *(padrão)* Contém;<br>1 - Igual;<br>2 - Não contém;<br>3 - Diferente;<br>4 - Existe;<br>5 - Não existe.|
|selectTags|query|Retorna as tags do template na propriedade [`tags`](/manual/api/reference/template/object#template-tag).|
|selectHosts|query|Retorna os hosts que estão vinculados ao template na propriedade [`hosts`](/manual/api/reference/host/object).<br><br>Suporta `count`.|
|selectTemplateGroups|query|Retorna os grupos de templates aos quais o template pertence na propriedade [`templategroups`](/manual/api/reference/templategroup/object).|
|selectTemplates|query|Retorna os templates aos quais o template fornecido está vinculado na propriedade [`templates`](/manual/api/reference/template/object).<br><br>Suporta `count`.|
|selectParentTemplates|query|Retorna os templates que estão vinculados ao template fornecido na propriedade `parentTemplates`.<br><br>Suporta `count`.|
|selectHttpTests|query|Retorna os cenários web do template na propriedade [`httpTests`](/manual/api/reference/httptest/object).<br><br>Suporta `count`.|
|selectItems|query|Retorna os items do template na propriedade [`items`](/manual/api/reference/item/object).<br><br>Suporta `count`.|
|selectDiscoveries|query|Retorna as descobertas de baixo nível do template na propriedade `discoveries`.<br><br>Suporta `count`.|
|selectTriggers|query|Retorna os triggers do template na propriedade [`triggers`](/manual/api/reference/trigger/object).<br><br>Suporta `count`.|
|selectGraphs|query|Retorna os gráficos do template na propriedade [`graphs`](/manual/api/reference/graph/object).<br><br>Suporta `count`.|
|selectMacros|query|Retorna as macros do template na propriedade [`macros`](/manual/api/reference/usermacro/object#host-macro).|
|selectDashboards|query|Retorna os dashboards do template na propriedade [`dashboards`](/manual/api/reference/templatedashboard/object).<br><br>Suporta `count`.|
|selectValueMaps|query|Retorna uma propriedade [`valuemaps`](/manual/api/reference/valuemap/object) com os mapas de valores do template.|
|limitSelects|integer|Limita o número de registros retornados por subconsultas.<br><br>Aplica-se às seguintes subconsultas:<br>`selectTemplates` - os resultados serão ordenados por `name`;<br>`selectHosts` - ordenados por `host`;<br>`selectParentTemplates` - ordenados por `host`;<br>`selectItems` - ordenados por `name`;<br>`selectDiscoveries` - ordenados por `name`;<br>`selectTriggers` - ordenados por `description`;<br>`selectGraphs` - ordenados por `name`;<br>`selectDashboards` - ordenados por `name`.|
|sortfield|string/array|Ordena o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `hostid`, `host`, `name`, `status`.|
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
|selectGroups<br>(obsoleto)|query|Este parâmetro está obsoleto, por favor use `selectTemplateGroups` em seu lugar.<br>Retorna os grupos de templates aos quais o template pertence na propriedade [`groups`](/manual/api/reference/templategroup/object).|

[comment]: # ({/d3a12b20-97f0e40b})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno

`(integer/array)` Retorna ou:

-   uma matriz de objetos;
-   contagem de objetos recuperados, se o `countOutput` parâmetro tiver
    sido usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({dfae5d3a-7e546e9a})
#### Recuperando templates pelo nome

Recupere todos os dados sobre dois templates chamados "Linux" e "Windows".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.get",
    "params": {
        "output": "extend",
        "filter": {
            "host": [
                "Linux",
                "Windows"
            ]
        }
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
            "proxyid": "0",
            "host": "Linux",
            "status": "3",
            "disable_until": "0",
            "error": "",
            "available": "0",
            "errors_from": "0",
            "lastaccess": "0",
            "ipmi_authtype": "0",
            "ipmi_privilege": "2",
            "ipmi_username": "",
            "ipmi_password": "",
            "ipmi_disable_until": "0",
            "ipmi_available": "0",
            "snmp_disable_until": "0",
            "snmp_available": "0",
            "maintenanceid": "0",
            "maintenance_status": "0",
            "maintenance_type": "0",
            "maintenance_from": "0",
            "ipmi_errors_from": "0",
            "snmp_errors_from": "0",
            "ipmi_error": "",
            "snmp_error": "",
            "jmx_disable_until": "0",
            "jmx_available": "0",
            "jmx_errors_from": "0",
            "jmx_error": "",
            "name": "Linux",
            "flags": "0",
            "templateid": "10001",
            "description": "",
            "tls_connect": "1",
            "tls_accept": "1",
            "tls_issuer": "",
            "tls_subject": "",
            "tls_psk_identity": "",
            "tls_psk": "",
            "uuid": "282ffe33afc74cccaf1524d9aa9dc502"
        },
        {
            "proxyid": "0",
            "host": "Windows",
            "status": "3",
            "disable_until": "0",
            "error": "",
            "available": "0",
            "errors_from": "0",
            "lastaccess": "0",
            "ipmi_authtype": "0",
            "ipmi_privilege": "2",
            "ipmi_username": "",
            "ipmi_password": "",
            "ipmi_disable_until": "0",
            "ipmi_available": "0",
            "snmp_disable_until": "0",
            "snmp_available": "0",
            "maintenanceid": "0",
            "maintenance_status": "0",
            "maintenance_type": "0",
            "maintenance_from": "0",
            "ipmi_errors_from": "0",
            "snmp_errors_from": "0",
            "ipmi_error": "",
            "snmp_error": "",
            "jmx_disable_until": "0",
            "jmx_available": "0",
            "jmx_errors_from": "0",
            "jmx_error": "",
            "name": "Windows",
            "flags": "0",
            "templateid": "10081",
            "description": "",
            "tls_connect": "1",
            "tls_accept": "1",
            "tls_issuer": "",
            "tls_subject": "",
            "tls_psk_identity": "",
            "tls_psk": "",
            "uuid": "522d17e1834049be879287b7c0518e5d"
        }
    ],
    "id": 1
}
```

[comment]: # ({/dfae5d3a-7e546e9a})

[comment]: # ({4e2a2df6-84d0cbf3})
#### Recuperando grupos de templates

Recupere os grupos de templates dos quais o template "Linux by Zabbix agent" é membro.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.get",
    "params": {
        "output": ["hostid"],
        "selectTemplateGroups": "extend",
        "filter": {
            "host": [
                "Linux by Zabbix agent"
            ]
        }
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
            "templateid": "10001",
            "templategroups": [
                {
                    "groupid": "10",
                    "name": "Templates/Operating systems",
                    "uuid": "846977d1dfed4968bc5f8bdb363285bc"
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/4e2a2df6-84d0cbf3})

[comment]: # ({ce53b2e1-a8599e09})
#### Recuperando hosts por template

Recupere hosts que tenham o template "10001" (*Linux por Zabbix agent*) vinculado a eles.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.get",
    "params": {
        "output": "templateid",
        "templateids": "10001",
        "selectHosts": ["hostid", "name"]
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
            "templateid": "10001",
            "hosts": [
                {
                    "hostid": "10084",
                    "name": "Zabbix server"
                },
                {
                    "hostid": "10603",
                    "name": "Host 1"
                },
                {
                    "hostid": "10604",
                    "name": "Host 2"
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/ce53b2e1-a8599e09})

[comment]: # ({3380e3c0-0fe2d603})
#### Pesquisando por tags de template

Recupere templates que possuem a tag "host-name" igual a "{HOST.NAME}".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.get",
    "params": {
        "output": ["hostid"],
        "selectTags": "extend",
        "evaltype": 0,
        "tags": [
            {
                "tag": "host-name",
                "value": "{HOST.NAME}",
                "operator": 1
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
    "result": [
        {
            "hostid": "10402",
            "tags": [
                {
                    "tag": "host-name",
                    "value": "{HOST.NAME}"
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/3380e3c0-0fe2d603})

[comment]: # ({a0ef7cf5-ee3fc022})
### Veja também

-   [Grupo de templates](/manual/api/reference/templategroup/object#template-group)
-   [Template](object#template)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)
-   [Interface de host](/manual/api/reference/hostinterface/object#host-interface)

[comment]: # ({/a0ef7cf5-ee3fc022})

[comment]: # ({4fdbde5d-4fdbde5d})
### Fonte

CTemplate::get() in *ui/include/classes/api/services/CTemplate.php*.

[comment]: # ({/4fdbde5d-4fdbde5d})

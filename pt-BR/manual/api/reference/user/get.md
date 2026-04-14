[comment]: # ({2485e0f7-2485e0f7})
# user.get

[comment]: # ({/2485e0f7-2485e0f7})

[comment]: # ({5aeb1b12-36f89e39})
### Descrição

`integer/array user.get(object parameters)`

O método permite recuperar usuários de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/5aeb1b12-36f89e39})

[comment]: # ({c985f118-888512e9})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

::: noteclassic
A partir do Zabbix 7.0.9, ao solicitar informações de mídia, permissões ou função do usuário, usuários do tipo *Admin* e *User* podem recuperar dados apenas sobre seu próprio usuário.
Para um exemplo, consulte [Recuperando usuários como *Admin*](#retrieving-users-as-admin).
:::

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|mediaids|ID/array|Retorna apenas usuários que utilizam a mídia informada.|
|mediatypeids|ID/array|Retorna apenas usuários que utilizam os tipos de mídia informados.|
|userids|ID/array|Retorna apenas usuários com os IDs informados.|
|usrgrpids|ID/array|Retorna apenas usuários que pertencem aos grupos de usuários informados.|
|getAccess|flag|Adiciona informações adicionais sobre as permissões do usuário.<br><br>Adiciona as seguintes propriedades para cada usuário:<br>`gui_access` - `(integer)` método de autenticação do usuário no frontend. Consulte a propriedade `gui_access` do [objeto grupo de usuários](/manual/api/reference/usergroup/object#user-group) para uma lista de valores possíveis.<br>`debug_mode` - `(integer)` indica se o debug está habilitado para o usuário. Valores possíveis: 0 - debug desabilitado, 1 - debug habilitado.<br>`users_status` - `(integer)` indica se o usuário está desabilitado. Valores possíveis: 0 - usuário habilitado, 1 - usuário desabilitado.|
|selectMedias|query|Retorna as mídias utilizadas pelo usuário na propriedade [`medias`](/manual/api/reference/user/object#media).|
|selectMediatypes|query|Retorna os tipos de mídia utilizados pelo usuário na propriedade [`mediatypes`](/manual/api/reference/mediatype/object).<br><br>Consulte [`mediatype.get`](/manual/api/reference/mediatype/get) para restrições baseadas no tipo de usuário.|
|selectUsrgrps|query|Retorna os grupos de usuários aos quais o usuário pertence na propriedade [`usrgrps`](/manual/api/reference/usergroup/object).<br><br>Consulte [`usergroup.get`](/manual/api/reference/usergroup/get) para restrições baseadas no tipo de usuário.|
|selectRole|query|Retorna a função do usuário na propriedade [`role`](/manual/api/reference/role/object#role).|
|filter|object|Retorna apenas os resultados que correspondem exatamente ao filtro informado.<br><br>Aceita um objeto, onde as chaves são nomes de propriedades e os valores são um único valor ou um array de valores para correspondência.<br><br>Não suporta propriedades do tipo de dado `text` [data type](/manual/api/reference_commentary#data-types).<br><br>Propriedades possíveis do [objeto User](/manual/api/reference/user/object) para usuários do tipo *Admin* e *User* ao solicitar dados de usuários em seu grupo de usuários (desde o Zabbix 7.0.9): `userid`, `name`, `surname`, `username`.|
|output|query|Propriedades do [objeto User](/manual/api/reference/user/object) a serem retornadas.<br><br>Desde o Zabbix 7.0.9, usuários do tipo *Admin* e *User* podem recuperar apenas as seguintes propriedades:<br>- Para seu próprio usuário: `userid`, `attempt_clock`, `attempt_failed`, `attempt_ip`, `autologin`, `autologout`, `lang`, `name`, `provisioned`, `refresh`, `roleid`, `rows_per_page`, `surname`, `theme`, `timezone`, `url`, `username`.<br>- Para usuários em seu grupo de usuários: `userid`, `name`, `surname`, `username`.<br><br>Padrão: `extend`.|
|search|object|Retorna resultados que correspondam ao padrão informado (case-insensitive).<br><br>Aceita um objeto, onde as chaves são nomes de propriedades e os valores são strings a serem pesquisadas. Se nenhuma opção adicional for informada, será realizada uma busca `LIKE "%…%"`.<br><br>Suporta apenas propriedades dos tipos de dado `string` e `text` [data type](/manual/api/reference_commentary#data-types).<br><br>Propriedades possíveis do [objeto User](/manual/api/reference/user/object) para usuários do tipo *Admin* e *User* ao solicitar dados de usuários em seu grupo de usuários (desde o Zabbix 7.0.9): `name`, `surname`, `username`.|
|sortfield|string/array|Ordena o resultado pelas propriedades informadas.<br><br>Valores possíveis: `userid`, `username`.|
|countOutput|boolean|Esses parâmetros estão descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
|editable|boolean|^|
|excludeSearch|boolean|^|
|limit|integer|^|
|preservekeys|boolean|^|
|searchByAny|boolean|^|
|searchWildcardsEnabled|boolean|^|
|sortorder|string/array|^|
|startSearch|boolean|^|

[comment]: # ({/c985f118-888512e9})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno  
  
`(integer/array)` Retorna:  
  
- uma array de objetos;
- a contagem de objetos recuperados, se o parâmetro `countOutput` foi usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({6a55e19e-7b5c610b})
#### Recuperando usuários

Recupere todos os usuários configurados.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "user.get",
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
    "result": [
        {
            "userid": "1",
            "username": "Admin",
            "name": "Zabbix",
            "surname": "Administrator",
            "url": "",
            "autologin": "1",
            "autologout": "0",
            "lang": "en_US",
            "refresh": "0s",
            "theme": "default",
            "attempt_failed": "0",
            "attempt_ip": "",
            "attempt_clock": "0",
            "rows_per_page": "50",
            "timezone": "default",
            "roleid": "3",
            "userdirectoryid": "0",
            "ts_provisioned": "0"
        },
        {
            "userid": "2",
            "username": "guest",
            "name": "",
            "surname": "",
            "url": "",
            "autologin": "0",
            "autologout": "15m",
            "lang": "default",
            "refresh": "30s",
            "theme": "default",
            "attempt_failed": "0",
            "attempt_ip": "",
            "attempt_clock": "0",
            "rows_per_page": "50",
            "timezone": "default",
            "roleid": "4",
            "userdirectoryid": "0",
            "ts_provisioned": "0"
        },
        {
            "userid": "3",
            "username": "user",
            "name": "Zabbix",
            "surname": "User",
            "url": "",
            "autologin": "0",
            "autologout": "0",
            "lang": "ru_RU",
            "refresh": "15s",
            "theme": "dark-theme",
            "attempt_failed": "0",
            "attempt_ip": "",
            "attempt_clock": "0",
            "rows_per_page": "100",
            "timezone": "default",
            "roleid": "1",
            "userdirectoryid": "0",
            "ts_provisioned": "0"
        }
    ],
    "id": 1
}
```

[comment]: # ({/6a55e19e-7b5c610b})

[comment]: # ({93e2b113-18cd65ae})
#### Recuperando usuários como *Admin*

Como um usuário do tipo *Admin*, recupere dados detalhados sobre seu próprio usuário e dados limitados para usuários em seu grupo de usuários.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "user.get",
    "params": {
        "output": "extend",
        "getAccess": true,
        "selectMedias": "extend",
        "selectMediatypes": "extend",
        "selectUsrgrps": "extend",
        "selectRole": "extend"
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
            "userid": "1",
            "username": "Admin",
            "name": "Zabbix",
            "surname": "Administrator",
            "usrgrps": [
                {
                    "usrgrpid": "7",
                    "name": "Zabbix administrators",
                    "gui_access": "0",
                    "users_status": "0",
                    "debug_mode": "0",
                    "mfa_status": "0"
                }
            ]
        },
        {
            "userid": "3",
            "username": "database-admin",
            "name": "John",
            "surname": "Doe",
            "url": "",
            "autologin": "0",
            "autologout": "0",
            "lang": "default",
            "refresh": "30s",
            "theme": "default",
            "attempt_failed": "0",
            "attempt_ip": "",
            "attempt_clock": "0",
            "rows_per_page": "50",
            "timezone": "default",
            "roleid": "2",
            "provisioned": "0",
            "gui_access": "0",
            "debug_mode": "0",
            "users_status": "0",
            "usrgrps": [
                {
                    "usrgrpid": "7",
                    "name": "Zabbix administrators",
                    "gui_access": "0",
                    "users_status": "0",
                    "debug_mode": "0",
                    "mfa_status": "0"
                }
            ],
            "medias": [
                {
                    "mediaid": "2",
                    "mediatypeid": "1",
                    "sendto": [
                        "john.doe@example.com"
                    ],
                    "active": "0",
                    "severity": "63",
                    "period": "1-7,00:00-24:00",
                    "provisioned": 0
                }
            ],
            "mediatypes": [
                {
                    "mediatypeid": "1",
                    "type": "0",
                    "name": "Email",
                    "status": "0",
                    "description": "",
                    "maxattempts": "3"
                }
            ],
            "role": {
                "roleid": "2",
                "name": "Admin role",
                "type": "2",
                "readonly": "0"
            }
        }
    ],
    "id": 1
}
```

[comment]: # ({/93e2b113-18cd65ae})

[comment]: # ({2c8d809a-d85f9654})
#### Recuperando dados do usuário

Recupere os dados de um usuário com ID "12".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "user.get",
    "params": {
        "output": ["userid", "username"],
        "selectRole": "extend",
        "userids": "12"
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
          "userid": "12",
          "username": "John",
          "role": {
              "roleid": "5",
              "name": "Operator",
              "type": "1",
              "readonly": "0"
          }
      }
  ],
  "id": 1
}
```

[comment]: # ({/2c8d809a-d85f9654})

[comment]: # ({f7109d71-8d892781})
### Veja também

-   [Mídia](/manual/api/reference/user/object#media)
-   [Tipo de mídia](/manual/api/reference/mediatype/object#media-type)
-   [Grupo de usuários](/manual/api/reference/usergroup/object#user-group)
-   [Função](/manual/api/reference/role/object#role)

[comment]: # ({/f7109d71-8d892781})

[comment]: # ({842f2a42-842f2a42})
### Fonte

CUser::get() in *ui/include/classes/api/services/CUser.php*.

[comment]: # ({/842f2a42-842f2a42})

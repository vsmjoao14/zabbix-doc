[comment]: # ({4c82c7ad-4c82c7ad})
#alerta.obter

[comment]: # ({/4c82c7ad-4c82c7ad})

[comment]: # ({3c5ac067-ed55724c})
### Descrição

`integer/array alert.get(object parameters)`

O método permite recuperar alertas de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/3c5ac067-ed55724c})

[comment]: # ({8cbdaa50-218fa8cf})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|alertids|ID/array|Retorna apenas alertas com os IDs fornecidos.|
|actionids|ID/array|Retorna apenas alertas gerados pelas ações fornecidas.|
|eventids|ID/array|Retorna apenas alertas gerados pelos eventos fornecidos.|
|groupids|ID/array|Retorna apenas alertas gerados por objetos dos grupos de host fornecidos.|
|hostids|ID/array|Retorna apenas alertas gerados por objetos dos hosts fornecidos.|
|mediatypeids|ID/array|Retorna apenas alertas de mensagem que usaram os tipos de mídia fornecidos.|
|objectids|ID/array|Retorna apenas alertas gerados pelos objetos fornecidos|
|userids|ID/array|Retorna apenas alertas de mensagem que foram enviados para os usuários fornecidos.|
|eventobject|integer|Retorna apenas alertas gerados por eventos relacionados a objetos do tipo fornecido.<br><br>Veja o evento [`object`](/manual/api/reference/event/object#event) para uma lista de tipos de objeto suportados.<br><br>Padrão: 0 - trigger.|
|eventsource|integer|Retorna apenas alertas gerados por eventos do tipo fornecido.<br><br>Veja o evento [`source`](/manual/api/reference/event/object#event) para uma lista de tipos de evento suportados.<br><br>Padrão: 0 - eventos de trigger.|
|time\_from|timestamp|Retorna apenas alertas que foram gerados após o tempo fornecido.|
|time\_till|timestamp|Retorna apenas alertas que foram gerados antes do tempo fornecido.|
|selectHosts|query|Retorna uma propriedade [`hosts`](/manual/api/reference/host/object) com dados dos hosts que acionaram a operação da ação.|
|selectMediatypes|query|Retorna uma propriedade [`mediatypes`](/manual/api/reference/mediatype/object) com um array dos tipos de mídia que foram usados para o alerta de mensagem.<br><br>Veja [`mediatype.get`](/manual/api/reference/mediatype/get) para restrições baseadas no tipo de usuário.|
|selectUsers|query|Retorna uma propriedade [`users`](/manual/api/reference/user/object) com um array dos usuários para os quais a mensagem foi endereçada.<br><br>Veja [`user.get`](/manual/api/reference/user/get) para restrições baseadas no tipo de usuário.|
|sortfield|string/array|Ordena o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `alertid`, `clock`, `eventid`, `mediatypeid`, `sendto`, `status`.|
|countOutput|boolean|Estes parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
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

::: noteclassic
No Zabbix 7.0.9, usuários do tipo *Admin* e *User* podem recuperar dados de alerta do tipo "mensagem" (0) apenas sobre seu próprio usuário.
:::

[comment]: # ({/8cbdaa50-218fa8cf})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno

`(integer/array)` Retorna:

- uma matriz de objetos;
- a contagem de objetos recuperados, se o parâmetro `countOutput` tiver
    sido usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({57a43812-8d56d57c})
#### Recuperar alertas por ID de ação

Recupere todos os alertas gerados pela ação "3".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "alert.get",
    "params": {
        "output": "extend",
        "actionids": "3"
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
            "alertid": "1",
            "actionid": "3",
            "eventid": "21243",
            "userid": "1",
            "clock": "1362128008",
            "mediatypeid": "1",
            "sendto": "support@company.com",
            "subject": "PROBLEM: Zabbix agent on Linux server is unreachable for 5 minutes: ",
            "message": "Trigger: Zabbix agent on Linux server is unreachable for 5 minutes: \nTrigger status: PROBLEM\nTrigger severity: Not classified",
            "status": "0",
            "retries": "3",
            "error": "",
            "esc_step": "1",
            "alerttype": "0",
            "p_eventid": "0",
            "acknowledgeid": "0"
        }
    ],
    "id": 1
}
```

[comment]: # ({/57a43812-8d56d57c})

[comment]: # ({c240ff85-5371aed2})
### Veja também

-   [Host](/manual/api/reference/host/object#host)
-   [Tipo de mídia](/manual/api/reference/mediatype/object#media-type)
-   [Usuário](/manual/api/reference/user/object#user)

[comment]: # ({/c240ff85-5371aed2})

[comment]: # ({14a85885-14a85885})
### Fonte

CAlert::get() em *ui/include/classes/api/services/CAlert.php*.

[comment]: # ({/14a85885-14a85885})

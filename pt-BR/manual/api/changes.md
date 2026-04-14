[comment]: # ({84ed4413-449ef1ba})
# Apêndice 2. Alterações de 6.4 para 7.0

[comment]: # ({/84ed4413-449ef1ba})

[comment]: # ({6b0a3b97-31b2151e})
## Alterações incompatíveis com versões anteriores

[comment]: # ({/6b0a3b97-31b2151e})

[comment]: # ({30fa3f1d-85956c2b})
#### alert

[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) `alert.get`: Adicionada validação estrita dos parâmetros do método.

[comment]: # ({/30fa3f1d-85956c2b})

[comment]: # ({23ed6447-efc951bf})
#### authentication

[ZBXNEXT-8880](https://support.zabbix.com/browse/ZBXNEXT-8880) As propriedades `http_auth_enabled`, `http_login_form`, `http_strip_domains`, `http_case_sensitive` estarão disponíveis apenas se `$ALLOW_HTTP_AUTH` estiver habilitado no [arquivo de configuração do frontend](/manual/installation/frontend#install) (*zabbix.conf.php*).

[comment]: # ({/23ed6447-efc951bf})

[comment]: # ({a0b829da-b364b519})
#### connector

[ZBXNEXT-8735](https://support.zabbix.com/browse/ZBXNEXT-8735) Adicionada nova propriedade `item_value_type`, que é suportada se `data_type` estiver definido como "Valores de item" (0).<br>
[ZBXNEXT-8735](https://support.zabbix.com/browse/ZBXNEXT-8735) Adicionada nova propriedade `attempt_interval`, que é suportada se `max_attempts` for maior que 1.

[comment]: # ({/a0b829da-b364b519})

[comment]: # ({cedf9b95-95751b30})
#### dashboard

[ZBXNEXT-8316](https://support.zabbix.com/browse/ZBXNEXT-8316), [ZBXNEXT-9193](https://support.zabbix.com/browse/ZBXNEXT-9193), [ZBX-24488](https://support.zabbix.com/browse/ZBX-24488), [ZBX-24490](https://support.zabbix.com/browse/ZBX-24490) Renomeado o tipo de [widget de dashboard](/manual/api/reference/dashboard/object#dashboard-widget) de `plaintext` para [`itemhistory`](/manual/api/reference/dashboard/widget_fields/item_history), substituídos os campos do widget de dashboard `itemids.0`, `style`, `show_as_html` por `columns.0.itemid`, `layout`, `columns.0.display` e adicionados novos campos de widget de dashboard.<br>
[ZBXNEXT-8496](https://support.zabbix.com/browse/ZBXNEXT-8496) Substituídos os campos do widget de dashboard `columns.0.timeshift`, `columns.0.aggregate_interval` por `columns.0.time_period._reference`, `columns.0.time_period.from`, `columns.0.time_period.from` no widget [`tophosts`](/manual/api/reference/dashboard/widget_fields/top_hosts#item-value).<br>
[ZBXNEXT-2299](https://support.zabbix.com/browse/ZBXNEXT-2299) Substituído o campo do widget de dashboard `unacknowledged` por dois novos campos `acknowledgement_status` e `acknowledged_by_me` no widget [`problems`](/manual/api/reference/dashboard/widget_fields/problems#parameters).<br>
[ZBXNEXT-8245](https://support.zabbix.com/browse/ZBXNEXT-8245) Removido o campo do widget de dashboard `adv_conf` nos widgets [`clock`](/manual/api/reference/dashboard/widget_fields/clock#parameters) e [`item`](/manual/api/reference/dashboard/widget_fields/item_value#parameters).<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Alterada a nomenclatura dos campos do widget de dashboard: campos de dados complexos renomeados de `str.str.index1.index2` para `str.index1.str.index2` (por exemplo, `thresholds.0.threshold.1`, `ds.0.hosts.1`); campos que referenciam objetos do banco de dados renomeados de `str` para `str.index1` (por exemplo, `itemid.0`, `severities.0`).<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Substituído o campo do widget de dashboard `filter_widget_reference` por `sysmapid._reference` e removido o campo `source_type` no widget [`map`](/manual/api/reference/dashboard/widget_fields/map#parameters).<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Substituído o campo do widget de dashboard `dynamic` por `override_hostid._reference` nos widgets [`gauge`](/manual/api/reference/dashboard/widget_fields/gauge#parameters), [`graph`](/manual/api/reference/dashboard/widget_fields/graph_classic#parameters), [`graphprototype`](/manual/api/reference/dashboard/widget_fields/graph_prototype#parameters), [`item`](/manual/api/reference/dashboard/widget_fields/item_value#parameters), [`plaintext`](/manual/api/reference/dashboard/widget_fields/plain_text#parameters) e [`url`](/manual/api/reference/dashboard/widget_fields/url#parameters).<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Substituídos os campos do widget de dashboard `graph_time` por `time_period._reference`, `time_from` por `time_period.from`, `time_to` por `time_period.to` no widget [`svggraph`](/manual/api/reference/dashboard/widget_fields/graph#time-period).<br>
[ZBXNEXT-9044](https://support.zabbix.com/browse/ZBXNEXT-9044) Alterado o intervalo de valores dos parâmetros do widget de dashboard `x` (de 0-23 para 0-71) e `y` (de 0-62 para 0-63), bem como `width` (de 1-24 para 1-72) e `height` (de 2-32 para 1-64).

[comment]: # ({/cedf9b95-95751b30})

[comment]: # ({c8973188-383f1201})
#### discoveryrule

[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) `discoveryrule.get`, `discoveryrule.create`, `discoveryrule.update`: As propriedades `headers` e `query_fields` mudaram de objeto indexado por nome para array de objetos com propriedades separadas `name` e `value`.

[comment]: # ({/c8973188-383f1201})

[comment]: # ({b560cf78-0474bdd2})
#### event

[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) `event.get`: Adicionada validação estrita dos parâmetros do método.

[comment]: # ({/b560cf78-0474bdd2})

[comment]: # ({235ed406-01})
#### host

[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) A propriedade `proxyid` agora é *obrigatória* se `monitored_by` estiver definido como "Proxy"; as solicitações da API usando `proxyid` agora também devem usar `monitored_by`.<br>
[ZBXNEXT-5878](https://support.zabbix.com/browse/ZBXNEXT-5878) `host.create`, `host.update`, `host.massAdd`, `host.massUpdate`, `host.massRemove`: Adicionada validação estrita dos parâmetros `groups`, `macros`, `tags`, `templates`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) `host.get`: Removido o suporte para o parâmetro `proxy_hosts`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Propriedade `proxy_hostid` renomeada para `proxyid`.

[comment]: # ({/235ed406-01})

[comment]: # ({01819fdb-dd74d60f})
#### hostgroup

[ZBXNEXT-8702](https://support.zabbix.com/browse/ZBXNEXT-8702) `hostgroup.get`: Parâmetros renomeados de `selectHostPrototype` para `selectHostPrototypes`, `selectDiscoveryRule` para `selectDiscoveryRules`, `selectGroupDiscovery` para `selectGroupDiscoveries`; agora cada parâmetro retornará um array de objetos em vez de um objeto.<br>
[ZBXNEXT-8702](https://support.zabbix.com/browse/ZBXNEXT-8702) `hostgroup.get`: Propriedades de saída renomeadas de `hostPrototype` para `hostPrototypes`, `discoveryRule` para `discoveryRules`, `groupDiscovery` para `groupDiscoveries`.<br>
[ZBXNEXT-8702](https://support.zabbix.com/browse/ZBXNEXT-8702) `hostgroup.get`: Removido o suporte para a propriedade `groupid` no parâmetro `selectGroupDiscoveries` (anteriormente - `selectGroupDiscovery`).

[comment]: # ({/01819fdb-dd74d60f})

[comment]: # ({332905dd-b81a72b6})
#### item

[ZBXNEXT-7726](https://support.zabbix.com/browse/ZBXNEXT-7726) A propriedade `params` agora é *obrigatória* para etapas de pré-processamento do tipo "Verificar valor não suportado".<br>
[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) `item.get`, `item.create`, `item.update`: As propriedades `headers` e `query_fields` mudaram de objeto indexado por nome para array de objetos com propriedades separadas `name` e `value`.

[comment]: # ({/332905dd-b81a72b6})

[comment]: # ({2f0f26db-3e9dc0a1})
#### protótipo de item

[ZBXNEXT-7726](https://support.zabbix.com/browse/ZBXNEXT-7726) A propriedade `params` agora é *obrigatória* para etapas de pré-processamento do tipo "Verificar valor não suportado".<br>
[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) `itemprototype.get`, `itemprototype.create`, `itemprototype.update`: As propriedades `headers` e `query_fields` mudaram de objeto indexado por nome para array de objetos com propriedades separadas `name` e `value`.

[comment]: # ({/2f0f26db-3e9dc0a1})

[comment]: # ({3c7e84fe-cbb5eef6})
#### problem

[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) `problem.get`: Adicionada validação estrita dos parâmetros do método.

[comment]: # ({/3c7e84fe-cbb5eef6})

[comment]: # ({a0719a9d-7962ef15})
#### proxy

[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Removidas as propriedades de objeto `interface` e `auto_compress`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Adicionadas as propriedades `address` e `port` para proxies Zabbix passivos.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Renomeadas as propriedades `host` para `name`, `status` para `operating_mode`, `proxy_address` para `allowed_addresses`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Alterados os valores da propriedade `operating_mode` (anteriormente - `status`) (0 - proxy ativo, 1 - proxy passivo).<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) `proxy.get`: Removido o suporte para o parâmetro `selectInterface`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) `proxy.create` e `proxy.update`: Removido o suporte para o parâmetro `interface`.

[comment]: # ({/a0719a9d-7962ef15})

[comment]: # ({f980d700-1f80ea40})
#### script

[ZBXNEXT-8880](https://support.zabbix.com/browse/ZBXNEXT-8880) `script.create` e `script.update`: O valor do parâmetro `execute_on` "1" (executar no Zabbix server) será suportado apenas se a execução de scripts globais estiver habilitada no Zabbix server.<br>
[ZBXNEXT-8121](https://support.zabbix.com/browse/ZBXNEXT-8121) `script.getscriptsbyhosts`: O método não aceita mais um array de IDs de host. Agora aceita um objeto com os seguintes parâmetros: `hostid`, `scriptid`, `manualinput`.<br>
[ZBXNEXT-8121](https://support.zabbix.com/browse/ZBXNEXT-8121) `script.getscriptsbyevents`: O método não aceita mais um array de IDs de evento. Agora aceita um objeto com os seguintes parâmetros: `eventid`, `scriptid`, `manualinput`.

[comment]: # ({/f980d700-1f80ea40})

[comment]: # ({cd50f03f-af018194})
#### tarefa

[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Renomeada a propriedade `proxy_hostid` para `proxyid`.

[comment]: # ({/cd50f03f-af018194})

[comment]: # ({49abb3f9-46efd016})
#### templatedashboard

[ZBXNEXT-9044](https://support.zabbix.com/browse/ZBXNEXT-9044) Alterado o intervalo de valores dos parâmetros do widget do dashboard `x` (de 0-23 para 0-71) e `y` (de 0-62 para 0-63), bem como `width` (de 1-24 para 1-72) e `height` (de 2-32 para 1-64).

[comment]: # ({/49abb3f9-46efd016})

[comment]: # ({1b49363d-b2bbabb8})
#### user

[ZBXNEXT-8760](https://support.zabbix.com/browse/ZBXNEXT-8760) `user.update`: A propriedade `userdirectoryid` para usuário foi tornada somente leitura.<br>
[ZBXNEXT-8760](https://support.zabbix.com/browse/ZBXNEXT-8760) `user.get`: Adicionada nova propriedade somente leitura `userdirectory_mediaid` para mídia criada por ação de provisionamento.

[comment]: # ({/1b49363d-b2bbabb8})

[comment]: # ({af6acbdc-6a64014a})
#### userdirectory

[ZBXNEXT-8760](https://support.zabbix.com/browse/ZBXNEXT-8760) `userdirectory.create`, `userdirectory.update`: Adicionadas novas propriedades aos mapeamentos de mídia - `active`, `severity`, `period`.

[comment]: # ({/af6acbdc-6a64014a})

[comment]: # ({cb67dfe4-0427c4b2})
#### usergroup

[ZBXNEXT-8760](https://support.zabbix.com/browse/ZBXNEXT-8760) `usergroup.update`: Adicionada restrição nas alterações de usuários do grupo para usuários provisionados.

[comment]: # ({/cb67dfe4-0427c4b2})

[comment]: # ({b1a9cda4-5b2db1cc})
## Outras alterações e correções de bugs

[comment]: # ({/b1a9cda4-5b2db1cc})

[comment]: # ({56bf642c-1bc1440c})
#### action

[ZBXNEXT-6524](https://support.zabbix.com/browse/ZBXNEXT-6524) Adicionado suporte para dois novos valores na propriedade `operationtype` (13 - Adicionar tags de host, 14 - Remover tags de host) e nova propriedade `optag` para dois tipos de ação `eventsource` (1 - Descoberta, 2 - Autoregistro) disponíveis apenas na propriedade `operations`.<br>
[ZBX-21850](https://support.zabbix.com/browse/ZBX-21850) `action.get`: As condições de filtro serão classificadas na ordem de sua colocação na fórmula.

[comment]: # ({/56bf642c-1bc1440c})

[comment]: # ({04844872-10f76184})
#### auditlog

[ZBXNEXT-8541](https://support.zabbix.com/browse/ZBXNEXT-8541) Adicionada nova ação de entrada [audit log](/manual/api/reference/auditlog/object#audit-log) (12 - Push) e tipo de recurso (53 - History).

[comment]: # ({/04844872-10f76184})

[comment]: # ({9cb43239-61ca49d7})
#### authentication

[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) Adicionadas novas propriedades `mfa_status` e `mfaid`.

[comment]: # ({/9cb43239-61ca49d7})

[comment]: # ({24c8dcf7-4e636acc})
#### mfa

[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) Adicionada nova API [MFA](/manual/api/reference/mfa) com métodos `mfa.create`, `mfa.update`, `mfa.get`, `mfa.delete`.

[comment]: # ({/24c8dcf7-4e636acc})

[comment]: # ({438e2f11-aaa80c84})
#### dashboard

[ZBXNEXT-8956](https://support.zabbix.com/browse/ZBXNEXT-8956) Adicionados novos campos de widget de dashboard `groupids._reference`, `hostids._reference`, `itemid._reference`, `graphid._reference`, `reference` em múltiplos widgets.<br>
[ZBXNEXT-9057](https://support.zabbix.com/browse/ZBXNEXT-9057) Adicionado novo campo de widget de dashboard `show_software_update_check_details` no widget [`systeminfo`](/manual/api/reference/dashboard/widget_fields/system).<br>
[ZBXNEXT-8686](https://support.zabbix.com/browse/ZBXNEXT-8686) Adicionado novo tipo de [widget de dashboard](/manual/api/reference/dashboard/object#dashboard-widget) [`itemnavigator`](/manual/api/reference/dashboard/widget_fields/item_navigator).<br>
[ZBXNEXT-8685](https://support.zabbix.com/browse/ZBXNEXT-8685) Adicionado novo tipo de [widget de dashboard](/manual/api/reference/dashboard/object#dashboard-widget) [`hostnavigator`](/manual/api/reference/dashboard/widget_fields/host_navigator).<br>
[ZBXNEXT-8683](https://support.zabbix.com/browse/ZBXNEXT-8683) Adicionado novo tipo de [widget de dashboard](/manual/api/reference/dashboard/object#dashboard-widget) [`honeycomb`](/manual/api/reference/dashboard/widget_fields/honeycomb).<br>
[ZBXNEXT-8907](https://support.zabbix.com/browse/ZBXNEXT-8907) Adicionado novo campo de widget de dashboard `legend_lines_mode` no widget [`graph`](/manual/api/reference/dashboard/widget_fields/graph#legend).<br>
[ZBXNEXT-8496](https://support.zabbix.com/browse/ZBXNEXT-8496) Adicionados novos campos de widget de dashboard `aggregate_function`, `history`, `time_period._reference`, `time_period.from`, `time_period.from` no widget [`item`](/manual/api/reference/dashboard/widget_fields/item_value#advanced-configuration).<br>
[ZBXNEXT-7736](https://support.zabbix.com/browse/ZBXNEXT-7736) Adicionado novo valor de campo de widget de dashboard `interface_type` (5 - Zabbix Agent(active checks)) no widget [`hostavail`](/manual/api/reference/dashboard/widget_fields/host_availability#parameters).<br>
[ZBXNEXT-7736](https://support.zabbix.com/browse/ZBXNEXT-7736) Adicionado novo campo de widget de dashboard `only_totals` no widget [`hostavail`](/manual/api/reference/dashboard/widget_fields/host_availability#parameters).<br>
[ZBXNEXT-7687](https://support.zabbix.com/browse/ZBXNEXT-7687) Adicionado novo campo de widget de dashboard `maintenance` no widget [`tophosts`](/manual/api/reference/dashboard/widget_fields/top_hosts#parameters).<br>
[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) Adicionado novo tipo de [widget de dashboard](/manual/api/reference/dashboard/object#dashboard-widget) [`toptriggers`](/manual/api/reference/dashboard/widget_fields/top_triggers).<br>
[ZBXNEXT-743](https://support.zabbix.com/browse/ZBXNEXT-743) Adicionado novo tipo de [widget de dashboard](/manual/api/reference/dashboard/object#dashboard-widget) [`gauge`](/manual/api/reference/dashboard/widget_fields/gauge).<br>
[ZBXNEXT-8331](https://support.zabbix.com/browse/ZBXNEXT-8331), [ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145), [ZBXNEXT-8908](https://support.zabbix.com/browse/ZBXNEXT-8908), [ZBXNEXT-8907](https://support.zabbix.com/browse/ZBXNEXT-8907) Adicionado novo tipo de [widget de dashboard](/manual/api/reference/dashboard/object#dashboard-widget) [`piechart`](/manual/api/reference/dashboard/widget_fields/pie_chart).<br>
[ZBXNEXT-8331](https://support.zabbix.com/browse/ZBXNEXT-8331) Adicionado novo campo de widget de dashboard `legend_aggregation` no widget [`graph`](/manual/api/reference/dashboard/widget_fields/graph#legend).<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Adicionado novo campo de widget de dashboard `reference` nos widgets [`svggraph`](/manual/api/reference/dashboard/widget_fields/graph#parameters), [`graph`](/manual/api/reference/dashboard/widget_fields/graph_classic#parameters) e [`graphprototype`](/manual/api/reference/dashboard/widget_fields/graph_prototype#parameters).<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Adicionados novos campos de widget de dashboard `time_period._reference`, `time_period.from`, `time_period.to` nos widgets [`actionlog`](/manual/api/reference/dashboard/widget_fields/action_log#parameters), [`graph`](/manual/api/reference/dashboard/widget_fields/graph_classic#parameters), [`graphprototype`](/manual/api/reference/dashboard/widget_fields/graph_prototype#parameters) e [`toptriggers`](/manual/api/reference/dashboard/widget_fields/top_triggers#parameters).

[comment]: # ({/438e2f11-aaa80c84})

[comment]: # ({a097d415-52e7c953})
#### dcheck

[ZBXNEXT-8079](https://support.zabbix.com/browse/ZBXNEXT-8079) Adicionada nova propriedade `allow_redirect`.

[comment]: # ({/a097d415-52e7c953})

[comment]: # ({b225b176-cc11582c})
#### discoveryrule

[ZBXNEXT-9150](https://support.zabbix.com/browse/ZBXNEXT-9150) Adicionado novo tipo de regra LLD `type` (22 - Browser).<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) Adicionado novo tipo de [pré-processamento de regra LLD](/manual/api/reference/discoveryrule/object#lld-rule-preprocessing) "SNMP get value" (30).<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) A propriedade `timeout` agora também é suportada se o `type` do item for definido como "SNMP agent" (20) e `snmp_oid` começar com "`get[`".<br>
[ZBXNEXT-1096](https://support.zabbix.com/browse/ZBXNEXT-1096) A propriedade `timeout` agora é suportada se o `type` do item for definido como "Zabbix agent" (0), "Simple check" (3) e `key_` não começar com "`vmware.`" e "`icmpping`", "Zabbix agent (active)" (7), "External check" (10), "Database monitor" (11), "SSH agent" (13), "TELNET agent" (14), "SNMP agent" (20) e `snmp_oid` começar com "`walk[`".<br>
[ZBXNEXT-7726](https://support.zabbix.com/browse/ZBXNEXT-7726) Adicionado suporte para o tipo de [pré-processamento de regra LLD](/manual/api/reference/discoveryrule/object#lld-rule-preprocessing) "Matches regular expression" (14).<br>
[ZBXNEXT-6986](https://support.zabbix.com/browse/ZBXNEXT-6986) Método `discoveryrule.copy` obsoleto.<br>
[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) Agora é possível armazenar mais dados para a propriedade `query_fields`, ter entradas repetidas de `header` e `query_fields`.<br>
[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) Adicionadas novas propriedades `lifetime_type`, `enabled_lifetime` e `enabled_lifetime_type`.<br>
[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) Valor padrão do parâmetro `lifetime` alterado de `30d` para `7d`.<br>
[ZBX-21850](https://support.zabbix.com/browse/ZBX-21850) `discoveryrule.get`: As condições de filtro serão classificadas na ordem de sua colocação na fórmula.

[comment]: # ({/b225b176-cc11582c})

[comment]: # ({c1a8b8de-ab579aa8})
#### drule

[ZBXNEXT-2732](https://support.zabbix.com/browse/ZBXNEXT-2732) Adicionada nova propriedade `concurrency_max`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Renomeado `proxy_hostid` para `proxyid`

[comment]: # ({/c1a8b8de-ab579aa8})

[comment]: # ({171c7e28-47d4e279})
#### event

[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) `event.get`: Adicionados novos parâmetros `selectAcknowledges`, `selectAlerts`, `trigger_severities` e `groupBy`.<br>
[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) `event.get`: Parâmetros obsoletos `select_acknowledges` e `select_alerts`.<br>
[ZBXNEXT-2299](https://support.zabbix.com/browse/ZBXNEXT-2299), [ZBX-23240](https://support.zabbix.com/browse/ZBX-23240) `event.get`: Adicionados novos parâmetros `action` e `action_userids`.

[comment]: # ({/171c7e28-47d4e279})

[comment]: # ({9cb4e4c6-891011})
#### gráfico

[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) `graph.get`: O método agora também oferece suporte à propriedade `status` se o parâmetro `selectGraphDiscovery` for usado.

[comment]: # ({/9cb4e4c6-891011})

[comment]: # ({26ddd08b-763abee9})
#### history

[ZBXNEXT-9193](https://support.zabbix.com/browse/ZBXNEXT-9193) `history.get`: O parâmetro `sortfield` agora suporta `ns`.<br>
[ZBXNEXT-8541](https://support.zabbix.com/browse/ZBXNEXT-8541) Adicionado novo método `history.push`.

[comment]: # ({/26ddd08b-763abee9})

[comment]: # ({0b379b2e-3b6c865e})
#### host

[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) Adicionadas novas propriedades `monitored_by` e `proxy_groupid`.<br>
[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) Adicionada nova propriedade somente leitura `assigned_proxyid`.<br>
[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) `host.get`: Adicionado novo parâmetro `proxy_groupids`.<br>
[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) `host.get`: O método agora também suporta as propriedades `status`, `ts_disable` e `disable_source` se o parâmetro `selectHostDiscovery` for usado.

[comment]: # ({/0b379b2e-3b6c865e})

[comment]: # ({68736bb7-6789})
#### hostgroup

[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) `hostgroup.get`: O método agora também oferece suporte à propriedade `status` se o parâmetro `selectGroupDiscoveries` for usado.

[comment]: # ({/68736bb7-6789})

[comment]: # ({88718f42-26be701c})
#### hostprototype

[ZBX-23284](https://support.zabbix.com/browse/ZBX-23284) `hostprototype.get`, `hostprototype.update`: retornado o suporte para a propriedade `group_prototypeid` de objetos de protótipo de grupo.

[comment]: # ({/88718f42-26be701c})

[comment]: # ({f82776a1-6d979f98})
#### item

[ZBXNEXT-9150](https://support.zabbix.com/browse/ZBXNEXT-9150) Adicionado novo `type` de item (22 - Browser).<br>
[ZBXNEXT-7460](https://support.zabbix.com/browse/ZBXNEXT-7460) Adicionada nova propriedade somente leitura `name_resolved`.<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) Adicionado novo tipo de [pré-processamento de item](/manual/api/reference/item/object#item-preprocessing) "SNMP get value" (30).<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) A propriedade `timeout` agora também é suportada se o `type` do item for definido como "SNMP agent" (20) e `snmp_oid` começar com "`get[`".<br>
[ZBXNEXT-1096](https://support.zabbix.com/browse/ZBXNEXT-1096) A propriedade `timeout` agora é suportada se o `type` do item for definido como "Zabbix agent" (0), "Simple check" (3) e `key_` não começar com "`vmware.`" e "`icmpping`", "Zabbix agent (active)" (7), "External check" (10), "Database monitor" (11), "SSH agent" (13), "TELNET agent" (14), "SNMP agent" (20) e `snmp_oid` começar com "`walk[`".<br>
[ZBXNEXT-7726](https://support.zabbix.com/browse/ZBXNEXT-7726) Adicionados os componentes *scope* e *pattern* aos parâmetros para etapas do tipo "Check for not supported value".<br>
[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) Agora é possível armazenar mais dados para a propriedade `query_fields`, ter entradas repetidas de `header` e `query_fields`.<br>
[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) `item.get`: O método agora também suporta as propriedades `status`, `ts_disable` e `disable_source` se o parâmetro `selectItemDiscovery` for usado.

[comment]: # ({/f82776a1-6d979f98})

[comment]: # ({97945dc0-fd563439})
#### protótipo de item

[ZBXNEXT-9150](https://support.zabbix.com/browse/ZBXNEXT-9150) Adicionado novo tipo de protótipo de item `type` (22 - Browser).<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) Adicionado novo tipo de [pré-processamento de protótipo de item](/manual/api/reference/itemprototype/object#item-prototype-preprocessing) "SNMP get value" (30).<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) A propriedade `timeout` agora também é suportada se o `type` do item for definido como "SNMP agent" (20) e `snmp_oid` começar com "`get[`".<br>
[ZBXNEXT-1096](https://support.zabbix.com/browse/ZBXNEXT-1096) A propriedade `timeout` agora é suportada se o `type` do item for definido como "Zabbix agent" (0), "Simple check" (3) e `key_` não começar com "`vmware.`" e "`icmpping`", "Zabbix agent (active)" (7), "External check" (10), "Database monitor" (11), "SSH agent" (13), "TELNET agent" (14), "SNMP agent" (20) e `snmp_oid` começar com "`walk[`".<br>
[ZBXNEXT-7726](https://support.zabbix.com/browse/ZBXNEXT-7726) Adicionados os componentes *scope* e *pattern* aos parâmetros para etapas do tipo "Check for not supported value".<br>
[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) Agora é possível armazenar mais dados para a propriedade `query_fields`, ter entradas repetidas de `header` e `query_fields`.

[comment]: # ({/97945dc0-fd563439})

[comment]: # ({4621c745-b6c35f85})
#### mediatype

[ZBXNEXT-4165](https://support.zabbix.com/browse/ZBXNEXT-4165) `mediatype.get`: Adicionado novo parâmetro `selectActions`.<br>
[ZBXNEXT-9138](https://support.zabbix.com/browse/ZBXNEXT-9138) `mediatype.get`, `mediatype.create`, `mediatype.update`: Adicionada nova propriedade `message_format`.<br>
[ZBXNEXT-9138](https://support.zabbix.com/browse/ZBXNEXT-9138) `mediatype.get`, `mediatype.create`, `mediatype.update`: Propriedade `content_type` obsoleta.

[comment]: # ({/4621c745-b6c35f85})

[comment]: # ({86899840-001})
#### correlation

[ZBX-21850](https://support.zabbix.com/browse/ZBX-21850) `correlation.get`: As condições de filtro serão classificadas na ordem de sua colocação na fórmula.

[comment]: # ({/86899840-001})

[comment]: # ({4580a446-18338e51})
#### problem

[ZBXNEXT-2299](https://support.zabbix.com/browse/ZBXNEXT-2299), [ZBX-23240](https://support.zabbix.com/browse/ZBX-23240) `problem.get`: Adicionados novos parâmetros `action` e `action_userids`.

[comment]: # ({/4580a446-18338e51})

[comment]: # ({2fe51a86-570a90cb})
#### proxy

[ZBXNEXT-9150](https://support.zabbix.com/browse/ZBXNEXT-9150) Adicionada nova propriedade `timeout_browser`.<br>
[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) Adicionada nova propriedade somente leitura `state`.<br>
[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) `proxy.get`: Adicionados novos parâmetros `proxy_groupids`, `selectAssignedHosts` e `selectProxyGroup`.<br>
[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) `proxy.get`: O parâmetro `selectHosts` agora suporta `count`.<br>
[ZBXNEXT-1096](https://support.zabbix.com/browse/ZBXNEXT-1096) Adicionadas novas propriedades `custom_timeouts`, `timeout_zabbix_agent`, `timeout_simple_check`, `timeout_snmp_agent`, `timeout_external_check`, `timeout_db_monitor`, `timeout_http_agent`, `timeout_ssh_agent`, `timeout_telnet_agent`, `timeout_script`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Adicionadas propriedades `address` e `port` para proxies Zabbix passivos.

[comment]: # ({/2fe51a86-570a90cb})

[comment]: # ({9fc47c1c-970ba824})
#### proxygroup

[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) Adicionada nova API [proxygroup](/manual/api/reference/proxygroup).

[comment]: # ({/9fc47c1c-970ba824})

[comment]: # ({3585dff9-c5b30209})
#### role

[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) Adicionado novo [elemento de UI](/manual/api/reference/role/object#ui-element) `administration.proxy_groups`.

[comment]: # ({/3585dff9-c5b30209})

[comment]: # ({a7912397-e550011e})
#### script

[ZBXNEXT-8121](https://support.zabbix.com/browse/ZBXNEXT-8121) Adicionadas novas propriedades `manualinput`, `manualinput_prompt`, `manualinput_validator`, `manualinput_validator_type`, `manualinput_default_value`.<br>
[ZBXNEXT-8121](https://support.zabbix.com/browse/ZBXNEXT-8121) `script.execute`: Adicionado novo parâmetro `manualinput`.

[comment]: # ({/a7912397-e550011e})

[comment]: # ({c144b3e1-3ee504f6})
#### configurações

[ZBXNEXT-9150](https://support.zabbix.com/browse/ZBXNEXT-9150) Adicionada nova propriedade `timeout_browser`.<br>
[ZBXNEXT-8837](https://support.zabbix.com/browse/ZBXNEXT-8837) Adicionada nova propriedade `auditlog_mode`.<br>
[ZBXNEXT-1096](https://support.zabbix.com/browse/ZBXNEXT-1096) Adicionadas novas propriedades `timeout_zabbix_agent`, `timeout_simple_check`, `timeout_snmp_agent`, `timeout_external_check`, `timeout_db_monitor`, `timeout_http_agent`, `timeout_ssh_agent`, `timeout_telnet_agent`, `timeout_script`.

[comment]: # ({/c144b3e1-3ee504f6})

[comment]: # ({d0b77ac7-5ef3e354})
#### templatedashboard

[ZBXNEXT-8686](https://support.zabbix.com/browse/ZBXNEXT-8686) Adicionado novo tipo de [widget de dashboard de template](/manual/api/reference/templatedashboard/object#template-dashboard-widget) `itemnavigator`.<br>
[ZBXNEXT-8685](https://support.zabbix.com/browse/ZBXNEXT-8685) Adicionado novo tipo de [widget de dashboard de template](/manual/api/reference/templatedashboard/object#template-dashboard-widget) `hostnavigator`.<br>
[ZBXNEXT-8683](https://support.zabbix.com/browse/ZBXNEXT-8683) Adicionado novo tipo de [widget de dashboard de template](/manual/api/reference/templatedashboard/object#template-dashboard-widget) `honeycomb`.<br>
[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) Adicionado novo tipo de [widget de dashboard de template](/manual/api/reference/templatedashboard/object#template-dashboard-widget) `toptriggers`.<br>
[ZBXNEXT-743](https://support.zabbix.com/browse/ZBXNEXT-743) Adicionado novo tipo de [widget de dashboard de template](/manual/api/reference/templatedashboard/object#template-dashboard-widget) `gauge`.<br>
[ZBXNEXT-8086](https://support.zabbix.com/browse/ZBXNEXT-8079) Adicionados novos tipos de [widget de dashboard de template](/manual/api/reference/templatedashboard/object#template-dashboard-widget) `actionlog`, `dataover`, `discovery`, `favgraphs`, `favmaps`, `hostavail`, `map`, `navtree`, `problemhosts`, `problems`, `problemsbysv`, `slareport`, `svggraph`, `systeminfo`, `tophosts`, `trigover`, `web`.<br>
[ZBXNEXT-8086](https://support.zabbix.com/browse/ZBXNEXT-8079) Adicionados novos tipos de [campo de widget de dashboard de template](/manual/api/reference/templatedashboard/object#template-dashboard-widget-field) (8 - Mapa, 9 - Serviço, 10 - SLA, 11 - Usuário, 12 - Ação, 13 - Tipo de mídia).<br>
[ZBXNEXT-8331](https://support.zabbix.com/browse/ZBXNEXT-8331) Adicionado novo tipo de [widget de dashboard de template](/manual/api/reference/templatedashboard/object#template-dashboard-widget) `piechart`.

[comment]: # ({/d0b77ac7-5ef3e354})

[comment]: # ({a79d3656-78910})
#### gatilho

[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) `trigger.get`: O método agora também oferece suporte às propriedades `status`, `ts_disable` e `disable_source` se o parâmetro `selectTriggerDiscovery` for usado.

[comment]: # ({/a79d3656-78910})

[comment]: # ({e39ed218-a985edf6})
#### user

[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) Adicionado novo método `user.resettotp`.<br>
[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) `user.login`: O método agora também retorna `mfaid` se o parâmetro `userData` for usado.

[comment]: # ({/e39ed218-a985edf6})

[comment]: # ({404eb29c-22f343da})
#### usergroup

[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) Adicionadas novas propriedades `mfa_status` e `mfaid`.<br>
[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) `usergroup.get`: Adicionados novos parâmetros `mfa_status` e `mfaids`.

[comment]: # ({/404eb29c-22f343da})


















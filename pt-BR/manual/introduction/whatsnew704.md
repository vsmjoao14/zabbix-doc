[comment]: # ({e9d32ece-44ed62ae})
# 9 Novidades do Zabbix 7.0.4

Veja as [alterações incompatíveis](/manual/installation/upgrade_notes_704#breaking_changes) para esta versão.

[comment]: # ({/e9d32ece-44ed62ae})

[comment]: # ({f5514ff0-372216e1})
## Requisitos

[comment]: # ({/f5514ff0-372216e1})

[comment]: # ({88f64c99-2d74ffc8})
#### libevent 2.0.10 necessário

A versão mínima necessária do libevent foi aumentada para 2.0.10.

[comment]: # ({/88f64c99-2d74ffc8})

[comment]: # ({d487e933-aa54ce08})
## Macros

[comment]: # ({/d487e933-aa54ce08})

[comment]: # ({832bc08c-c33e5cf1})
#### Funções de macro

Novas funções de macro foram adicionadas:

|Funções|Descrição|
|---|-------|
|regrepl|Substitui um caractere ou substring em um valor de macro.<br>*Nota* que esta função só é suportada com a biblioteca **libpcre2**. Se o Zabbix server/proxy foi compilado com `libpcre`, esta função retornará UNKNOWN.|
|tr|Translitera caracteres em um valor de macro.|
|btoa|Codifica o valor da macro para o formato Base64.|
|htmlencode,htmldecode|Codifica/decodifica o valor da macro para/de formato codificado em HTML.|
|urlencode,urldecode|Codifica/decodifica o valor da macro para/de formato codificado em URL.|
|uppercase,lowercase|Transforma o texto para maiúsculas ou minúsculas.|

Para mais informações, consulte [funções de macro](/manual/config/macros/macro_functions).

[comment]: # ({/832bc08c-c33e5cf1})

[comment]: # ({df7a2c84-ac17e3f3})
## Items

[comment]: # ({/df7a2c84-ac17e3f3})

[comment]: # ({0a307a7c-8454a9c0})
#### Nova tentativa para itens SNMP bulk

Uma nova tentativa foi adicionada para itens SNMP bulk para evitar falhas caso um dos pacotes seja perdido.

O timeout para itens SNMP com `get` e `walk` é definido para toda a sessão. Se o timeout for atingido, uma nova tentativa ocorrerá uma vez, o timeout será redefinido e a última solicitação será reenviada, permitindo continuar a sessão a partir da última solicitação caso um único pacote seja perdido ou chegue tarde demais.

[comment]: # ({/0a307a7c-8454a9c0})

[comment]: # ({c63837d2-8305f586})
#### Seleção de frame em items de navegador

[Items de navegador](/manual/config/items/itemtypes/browser) agora suportam um novo [método](/manual/config/items/preprocessing/javascript/browser_item_javascript_objects) browser.switchFrame() para alternar para um frame específico especificado nos parâmetros do método.

[comment]: # ({/c63837d2-8305f586})

[comment]: # ({9841f333-80030bf4})
## Cenários web

[comment]: # ({/9841f333-80030bf4})

[comment]: # ({c8369324-b770d9af})
#### Variáveis de cenário web aprimoradas

As variáveis em [cenários web](/manual/web_monitoring#configuring-a-web-scenario) foram aprimoradas com a adição de:

-   suporte a funções de macro, por exemplo, `{newVar}={{myVar}.btoa()}`
-   suporte a JSONPath, por exemplo, `{url}=jsonpath:$.host_url`
-   suporte a XML Xpath, por exemplo, `{status}=xmlxpath://host/response/status`

[comment]: # ({/c8369324-b770d9af})

[comment]: # ({58cdb1db-4f8c0270})
## Bancos de dados

[comment]: # ({/58cdb1db-4f8c0270})

[comment]: # ({aca5e72d-6f1e922b})
#### Suporte ao TimescaleDB 2.16

A [versão máxima suportada](/manual/installation/requirements#third-party-external-surrounding-software) para o TimescaleDB agora é 2.16.X.

[comment]: # ({/aca5e72d-6f1e922b})

[comment]: # ({a340e7eb-268f52f1})
#### Suporte ao MariaDB 11.5

A [versão suportada](/manual/installation/requirements#third-party-external-surrounding-software) máxima para o MariaDB agora é 11.5.X.

[comment]: # ({/a340e7eb-268f52f1})

[comment]: # ({33f7c3df-e15d930e})
## Notificações

[comment]: # ({/33f7c3df-e15d930e})

[comment]: # ({85070b2e-21abfe37})
#### Integrações de webhook

Uma nova integração está disponível que permite integrar o Zabbix com o [recurso de fluxo de trabalho do MS Teams](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/msteams-workflow?at=refs%2Fheads%2Frelease%2F7.0) usando o tipo de mídia [webhook](/manual/config/notifications/media/webhook) do Zabbix.

[comment]: # ({/85070b2e-21abfe37})

[comment]: # ({c5aa0846-2041d39f})
## Templates

[comment]: # ({/c5aa0846-2041d39f})

[comment]: # ({bce9b158-96a1b0a4})
Para novos templates e alterações em templates existentes, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.4).

[comment]: # ({/bce9b158-96a1b0a4})

[comment]: # ({dcd54eb1-1cb54cb4})
## Frontend

[comment]: # ({/dcd54eb1-1cb54cb4})

[comment]: # ({bac44f84-b6536953})
#### Tecla TAB em scripts

Pressionar a tecla TAB no editor modal de JavaScript agora insere um caractere de tabulação (equivalente a 4 espaços) em vez de mover o foco para outro elemento.
Isso se aplica ao parâmetro *Script* em [itens Browser](/manual/config/items/itemtypes/browser#configuration), [itens Script](/manual/config/items/itemtypes/script#configuration),
[Webhooks](/manual/config/notifications/media/webhook#configuration) e à etapa de pré-processamento [JavaScript](/manual/config/items/preprocessing#javascript).

[comment]: # ({/bac44f84-b6536953})

[comment]: # ({221961de-bdc1ac5d})
#### Acesso rápido à configuração de host ou template

Nas subseções *Coleta de dados > Hosts* e *Coleta de dados > Templates* (como [*Itens*](/manual/web_interface/frontend_sections/data_collection/hosts/items) ou [*Regras de descoberta*](/manual/web_interface/frontend_sections/data_collection/hosts/discovery)), agora você pode clicar no nome do host ou template para abrir seu formulário de configuração.

Além disso, o [menu de item](/manual/web_interface/menu/item_menu) agora inclui a opção *Host* ou *Template*, permitindo que você acesse e configure rapidamente o host ou template ao qual o item pertence.

[comment]: # ({/221961de-bdc1ac5d})

[comment]: # ({4ecf9ff9-c416a08d})
#### Filtrar o log de auditoria por IP

A opção IP foi adicionada ao filtro do [log de auditoria](/manual/web_interface/frontend_sections/reports/audit_log). Agora você pode filtrar o log de auditoria pelo IP de onde a atividade foi iniciada.

Além disso, os IPs na lista agora são clicáveis. Clicar no hiperlink filtrará os registros pelo respectivo IP.

[comment]: # ({/4ecf9ff9-c416a08d})

[comment]: # ({b5c9c77f-12bbc3b5})
#### Ações numeradas onde o tipo de mídia/script é usado

As ações onde um tipo de mídia/script é usado agora são precedidas por um número indicando o total de tais ações. Veja [Tipos de mídia](/manual/web_interface/frontend_sections/alerts/mediatypes)/[Scripts](/manual/web_interface/frontend_sections/alerts/scripts).

[comment]: # ({/b5c9c77f-12bbc3b5})

[comment]: # ({8b2c5820-7372c960})
## Criptografia

[comment]: # ({/8b2c5820-7372c960})

[comment]: # ({108ca778-03b0681b})
#### Opções de cifra TLS no Zabbix agent 2

Opções de cifra TLS foram adicionadas à configuração do [Zabbix agent 2](/manual/appendix/config/zabbix_agent2) e do [agent 2 para Windows](/manual/appendix/config/zabbix_agent2_win).

|Opção|Zabbix agent 2|Agent 2 para Windows|
|----|---|---|
|TLSCipherCert|sim|-|
|TLSCipherCert13|sim|sim|
|TLSCipherPSK|sim|-|
|TLSCipherPSK13|sim|sim|
|TLSCipherAll|sim|-|
|TLSCipherAll13|sim|sim|

[comment]: # ({/108ca778-03b0681b})

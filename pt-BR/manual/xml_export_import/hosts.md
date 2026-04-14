[comment]: # ({8b893994-ae6d2ebd})
# 4 Hosts

[comment]: # ({/8b893994-ae6d2ebd})

[comment]: # ({45b081d7-907c3faa})
#### Visão geral

Hosts são [exportados](/manual/xml_export_import) com muitos objetos relacionados e relações de objetos.

A exportação de host contém:

-   [Grupos de hosts](/manual/xml_export_import/hostgroups) vinculados
-   Dados do host
-   Vinculação de template
-   Vinculação de grupo de host
-   Interfaces do host
-   Itens vinculados diretamente
-   Triggers vinculados diretamente
-   Regras de descoberta vinculadas diretamente com todos os protótipos
-   Cenários web vinculados diretamente
-   Macros do host
-   Dados de inventário do host
-   Mapas de valores
-   [Gráficos](/manual/xml_export_import/hosts#host-graphs) vinculados

[comment]: # ({/45b081d7-907c3faa})

[comment]: # ({ec949d61-55d6da26})
#### Exportando

Para exportar hosts, faça o seguinte:

1. Vá para *Coleta de dados* → *Hosts*.
2. Marque as caixas de seleção dos hosts a serem exportados.
3. Clique em *Exportar* abaixo da lista.

![](../../../assets/en/manual/xml_export_import/export_hosts.png)

Dependendo do formato selecionado, os hosts são exportados para um arquivo local com um nome padrão:

-   `zabbix_export_hosts.yaml` - na exportação YAML (opção padrão para exportação);
-   `zabbix_export_hosts.xml` - na exportação XML;
-   `zabbix_export_hosts.json` - na exportação JSON.

[comment]: # ({/ec949d61-55d6da26})

[comment]: # ({d8090da8-158cdcbf})
#### Importando

Para importar hosts, faça o seguinte:

1. Vá para *Coleta de dados* → *Hosts*.
2. Clique em *Importar* no canto superior direito.
3. Selecione o arquivo de importação.
4. Clique em *Importar* no canto inferior direito do formulário de configuração.

![](../../../assets/en/manual/xml_export_import/import_hosts.png){width="600"}

Se você marcar a caixa de seleção *Opções avançadas*, uma lista detalhada de todos os elementos importáveis será exibida - marque ou desmarque cada regra de importação conforme necessário.

Se você clicar na caixa de seleção na linha *Todos*, todos os elementos abaixo dela serão marcados/desmarcados.

Regras de importação:

|Regra|Descrição|
|----|-----------|
|*Atualizar existentes*|Os elementos existentes serão atualizados usando os dados do arquivo de importação. Caso contrário, eles não serão atualizados.|
|*Criar novos*|Novos elementos serão criados usando os dados do arquivo de importação. Caso contrário, eles não serão criados.|
|*Excluir ausentes*|Os elementos existentes que não estiverem presentes no arquivo de importação serão removidos. Caso contrário, eles não serão removidos.<br>Se *Excluir ausentes* estiver marcado para *Vinculação de template*, a vinculação de template atual que não estiver presente no arquivo de importação será desvinculada. Entidades (items, triggers, gráficos, etc.) herdadas dos templates desvinculados não serão removidas (a menos que a opção *Excluir ausentes* também seja selecionada para cada entidade).|

Uma mensagem de sucesso ou falha da importação será exibida no frontend.

[comment]: # ({/d8090da8-158cdcbf})

[comment]: # ({25e93578-93059e09})
#### Formato de exportação

Formato de exportação em YAML:

```yaml
zabbix_export:
  version: '7.0'
  host_groups:
    - uuid: f2481361f99448eea617b7b1d4765566
      name: 'Discovered hosts'
    - uuid: 6f6799aa69e844b4b3918f779f2abf08
      name: 'Zabbix servers'
  hosts:
    - host: 'Zabbix server 1'
      name: 'Main Zabbix server'
      monitored_by: 'SERVER'
      templates:
        - name: 'Linux by Zabbix agent'
        - name: 'Zabbix server health'
      groups:
        - name: 'Discovered hosts'
        - name: 'Zabbix servers'
      interfaces:
        - ip: 192.168.1.1
          interface_ref: if1
      items:
        - name: 'Zabbix trap'
          type: TRAP
          key: trap
          delay: '0'
          history: 1w
          preprocessing:
            - type: MULTIPLIER
              parameters:
                - '8'
          tags:
            - tag: component
              value: 'raw'
          triggers:
            - expression: 'last(/Zabbix server 1/trap)=0'
              name: 'Last value is zero'
              priority: WARNING
              tags:
                - tag: scope
                  value: 'availability'
      tags:
        - tag: service
          value: zabbix-server
      macros:
        - macro: '{$HOST.MACRO}'
          value: '123'
        - macro: '{$PASSWORD1}'
          type: SECRET_TEXT
      inventory:
        type: 'Zabbix server'
        name: yyyyyy-HP-Pro-3010-Small-Form-Factor-PC
        os: 'Linux yyyyyy-HP-Pro-3010-Small-Form-Factor-PC 4.4.0-165-generic #193-Ubuntu SMP Tue Sep 17 17:42:52 UTC 2019 x86_64'
      inventory_mode: AUTOMATIC
  graphs:
    - name: 'CPU utilization server'
      show_work_period: 'NO'
      show_triggers: 'NO'
      graph_items:
        - drawtype: FILLED_REGION
          color: FF5555
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,steal]'
        - sortorder: '1'
          drawtype: FILLED_REGION
          color: 55FF55
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,softirq]'
        - sortorder: '2'
          drawtype: FILLED_REGION
          color: '009999'
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,interrupt]'
        - sortorder: '3'
          drawtype: FILLED_REGION
          color: '990099'
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,nice]'
        - sortorder: '4'
          drawtype: FILLED_REGION
          color: '999900'
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,iowait]'
        - sortorder: '5'
          drawtype: FILLED_REGION
          color: '990000'
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,system]'
        - sortorder: '6'
          drawtype: FILLED_REGION
          color: '000099'
          calc_fnc: MIN
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,user]'
        - sortorder: '7'
          drawtype: FILLED_REGION
          color: '009900'
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,idle]'

```

[comment]: # ({/25e93578-93059e09})

[comment]: # ({647dd50a-2c61d3f8})
## Elementos exportados

Os elementos exportados são explicados nas tabelas abaixo.

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|version|<|string|(obrigatório) Versão do Zabbix.|
|host_groups|<| |(obrigatório) Elemento raiz para grupos de hosts.|
|<|uuid|string|(obrigatório) Identificador único para este grupo de hosts.|
|^|name|string|(obrigatório) Nome do grupo de hosts.|
|hosts|<| |Elemento raiz para [hosts](#hosts).|

[comment]: # ({/647dd50a-2c61d3f8})

[comment]: # ({0908afaa-eedfe2b9})
### Hosts

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|host|<|string|(obrigatório) Nome exclusivo do host.|
|name|<|string|Nome visível do host.|
|description|<|text|Descrição do host.|
|monitored_by|<|string|O host é monitorado por: SERVER, PROXY ou PROXY_GROUP.|
|proxy|<| |Elemento raiz para proxy.|
| |name|string|(obrigatório) Nome do proxy (se houver) que monitora o host.|
|proxy_group|<| |Elemento raiz para grupo de proxy.|
| |name|string|(obrigatório) Nome do grupo de proxy (se houver) que é usado para monitorar o host.|
|status|<|string|Status do host.<br>Valores possíveis:^[1](#footnotes)^ ENABLED (0, padrão), DISABLED (1).|
|ipmi\_authtype|<|string|Tipo de autenticação da sessão IPMI.<br>Valores possíveis:^[1](#footnotes)^ DEFAULT (-1, padrão), NONE (0), MD2 (1), MD5 (2), STRAIGHT (4), OEM (5), RMCP\_PLUS (6).|
|ipmi\_privilege|<|string|Nível de privilégio da sessão IPMI.<br>Valores possíveis:^[1](#footnotes)^ CALLBACK (1), USER (2, padrão), OPERATOR (3), ADMIN (4), OEM (5).|
|ipmi\_username|<|string|Nome de usuário para verificações IPMI.|
|ipmi\_password|<|string|Senha para verificações IPMI.|
|templates|<| |Elemento raiz para templates vinculados.|
| |name|string|(obrigatório) Nome do template.|
|groups|<| |Elemento raiz para grupos de host aos quais o host pertence.|
| |name|string|(obrigatório) Nome do grupo de host.|
|interfaces|<| |Elemento raiz para [interfaces de host](#host-interfaces).|
|items|<| |Elemento raiz para [itens do host](#host-items).|
|discovery_rules|<| |Elemento raiz para [regras de descoberta de baixo nível do host](#host-low-level-discovery-rules).|
|http_tests|<| |Elemento raiz para [cenários web do host](#host-web-scenarios).|
|tags|<| |Elemento raiz para tags do host.|
|<|tag|string|(obrigatório) Nome da tag.|
|^|value|string|Valor da tag.|
|macros|<| |Elemento raiz para macros do host.|
|<|macro|string|(obrigatório) Nome da macro de usuário.|
|^|type|string|Tipo de macro de usuário.<br>Valores possíveis:^[1](#footnotes)^ TEXT (0, padrão), SECRET\_TEXT (1), VAULT (2).|
|^|value|string|Valor da macro de usuário.|
|^|description|string|Descrição da macro de usuário.|
|inventory|<| |Elemento raiz para inventário do host.|
| |<inventory\_property>|string|Propriedade de inventário. Todas as propriedades têm seu respectivo elemento (`type`, `name`, `os`, etc.; por exemplo, consulte [Formato de exportação](#export-format)).|
|inventory\_mode|<|string|Modo de inventário.<br>Valores possíveis:^[1](#footnotes)^ DISABLED (-1), MANUAL (0, padrão), AUTOMATIC (1).|
|valuemaps|<| |Elemento raiz para [mapas de valor do host](#host-value-maps).|

::: noteclassic
Veja também: [Objeto host](/manual/api/reference/host/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/0908afaa-eedfe2b9})

[comment]: # ({5f212fe4-c8da7bba})
#### Interfaces de host

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|default|<|string|Se esta é a interface principal do host. Observe que só pode haver uma interface principal de um tipo em um host.<br>Valores possíveis:^[1](#footnotes)^ NÃO (0), SIM (1, padrão).|
|type|<|string|Tipo de interface.<br>Valores possíveis:^[1](#footnotes)^ ZABBIX (1, padrão), SNMP (2), IPMI (3), JMX (4).|
|useip|<|string|Se deve usar o IP como interface para conectar ao host (caso contrário, o DNS será usado).<br>Valores possíveis:^[1](#footnotes)^ NÃO (0), SIM (1, padrão).|
|ip|<|string|(obrigatório para conexões IP) Endereço IP (IPv4 ou IPv6).|
|dns|<|string|(obrigatório para conexões DNS) Nome DNS.|
|port|<|string|Número da porta.|
|details|<| |Elemento raiz para detalhes da interface.|
|<|version|string|Usar esta versão SNMP.<br>Valores possíveis:^[1](#footnotes)^ SNMPV1 (1), SNMP\_V2C (2, padrão), SNMP\_V3 (3).|
|^|community|string|(obrigatório para itens SNMPv1 e SNMPv2) Comunidade SNMP.|
|^|max_repetitions|string|Valor máximo de repetição para solicitações nativas SNMP bulk (GetBulkRequest-PDUs).<br>Suportado para itens SNMPv2 e SNMPv3 (`discovery[]` e `walk[]`).<br>Padrão: 10.|
|^|contextname|string|Nome do contexto SNMPv3.<br>Suportado para itens SNMPv3.|
|^|securityname|string|Nome de segurança SNMPv3.<br>Suportado para itens SNMPv3.|
|^|securitylevel|string|Nível de segurança SNMPv3.<br>Suportado para itens SNMPv3.<br>Valores possíveis:^[1](#footnotes)^ NOAUTHNOPRIV (0, padrão), AUTHNOPRIV (1), AUTHPRIV (2).|
|^|authprotocol|string|Protocolo de autenticação SNMPv3.<br>Suportado para itens SNMPv3.<br>Valores possíveis:^[1](#footnotes)^ MD5 (0, padrão), SHA1 (1), SHA224 (2), SHA256 (3), SHA384 (4), SHA512 (5).|
|^|authpassphrase|string|Senha de autenticação SNMPv3.<br>Suportado para itens SNMPv3.|
|^|privprotocol|string|Protocolo de privacidade SNMPv3.<br>Suportado para itens SNMPv3.<br>Valores possíveis:^[1](#footnotes)^ DES (0, padrão), AES128 (1), AES192 (2), AES256 (3), AES192C (4), AES256C (5).|
|^|privpassphrase|string|Senha de privacidade SNMPv3.<br>Suportado para itens SNMPv3.|
|^|bulk|string|Usar solicitações bulk para SNMP.<br>Valores possíveis:^[1](#footnotes)^ NÃO (0), SIM (1, padrão).|
|interface\_ref|<|string|Nome de referência da interface a ser usado nos items (formato: `if<N>`).|

::: noteclassic
Veja também: [Objeto de interface de host](/manual/api/reference/hostinterface/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/5f212fe4-c8da7bba})

[comment]: # ({11a71dce-8a2e4e2f})
#### Itens do host

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|name|<|string|(obrigatório) Nome do item.|
|type|<|string|Tipo do item.<br>Valores possíveis:^[1](#footnotes)^ ZABBIX\_PASSIVE (0, padrão), TRAP (2), SIMPLE (3), INTERNAL (5), ZABBIX\_ACTIVE (7), EXTERNAL (10), ODBC (11), IPMI (12), SSH (13), TELNET (14), CALCULATED (15), JMX (16), SNMP\_TRAP (17), DEPENDENT (18), HTTP\_AGENT (19), SNMP\_AGENT (20), ITEM\_TYPE\_SCRIPT (21), ITEM\_TYPE\_BROWSER (22).|
|snmp\_oid|<|string|(obrigatório para itens SNMP\_AGENT) ID do objeto SNMP.|
|key|<|string|(obrigatório) Chave do item.|
|delay|<|string|Intervalo de atualização do item.<br>Padrão: 1m. O valor será sempre 0 para itens TRAP.|
|history|<|string|Período de tempo (usando [sufixo de tempo](/manual/appendix/suffixes#time-suffixes), [macro de usuário](/manual/config/macros/user_macros) ou [macro LLD](/manual/config/macros/lld_macros)) de quanto tempo os dados do histórico devem ser armazenados.<br>Padrão: 31d.|
|trends|<|string|Período de tempo (usando [sufixo de tempo](/manual/appendix/suffixes#time-suffixes), [macro de usuário](/manual/config/macros/user_macros) ou [macro LLD](/manual/config/macros/lld_macros)) de quanto tempo os dados de tendências devem ser armazenados.<br>Padrão: 365d.|
|status|<|string|Status do item.<br>Valores possíveis:^[1](#footnotes)^ ENABLED (0, padrão), DISABLED (1).|
|value\_type|<|string|Tipo de valor recebido.<br>Valores possíveis:^[1](#footnotes)^ FLOAT (0), CHAR (1), LOG (2), UNSIGNED (3, padrão), TEXT (4), BINARY (5).|
|allowed\_hosts|<|string|Lista de endereços IP separados por vírgula dos hosts permitidos a enviar dados para o item.<br>Suportado para itens TRAP e HTTP\_AGENT.|
|units|<|string|Unidades do valor recebido (bps, B, etc.).|
|params|<|text|Parâmetros adicionais dependendo do tipo do item (script executado para itens SSH e TELNET; consulta SQL para itens ODBC; fórmula para itens CALCULATED; script para itens ITEM\_TYPE\_SCRIPT e ITEM\_TYPE\_BROWSER).|
|ipmi\_sensor|<|string|Sensor IPMI.<br>Suportado para itens IPMI.|
|authtype|<|string|Tipo de autenticação.<br>Suportado para itens SSH e HTTP\_AGENT.<br>Valores possíveis para itens SSH:^[1](#footnotes)^ PASSWORD (0, padrão), PUBLIC\_KEY (1).<br>Valores possíveis para itens HTTP\_AGENT:^[1](#footnotes)^ NONE (0, padrão), BASIC (1), NTLM (2), Kerberos (3), ou Digest (4).|
|username|<|string|(obrigatório para itens SSH e TELNET) Nome de usuário para autenticação.<br>Suportado para itens SIMPLE, ODBC, JMX e HTTP\_AGENT.<br>Quando usado para itens JMX, `password` (veja abaixo) também deve ser especificado ou ambos os elementos devem ser deixados em branco.|
|password|<|string|(obrigatório para itens SSH e TELNET) Senha para autenticação.<br>Suportado para itens SIMPLE, ODBC, JMX e HTTP\_AGENT.<br>Quando usado para itens JMX, `username` (veja acima) também deve ser especificado ou ambos os elementos devem ser deixados em branco.|
|publickey|<|string|(obrigatório para itens SSH) Nome do arquivo da chave pública.|
|privatekey|<|string|(obrigatório para itens SSH) Nome do arquivo da chave privada.|
|description|<|text|Descrição do item.|
|inventory\_link|<|string|Campo de inventário do host que é preenchido pelo item.<br>Valores possíveis:^[1](#footnotes)^ NONE (0), ALIAS (4), etc. (veja [Inventário do host](/manual/api/reference/host/object#host-inventory) para campos suportados).|
|valuemap|<| |Elemento raiz para mapas de valor do item.|
| |name|string|(obrigatório) Nome do mapa de valor a ser usado para o item.|
|logtimefmt|<|string|Formato da hora nas entradas de log.<br>Suportado para itens do tipo de valor LOG.|
|preprocessing|<| |Elemento raiz para pré-processamento de valor do item.|
| |step| |Elemento raiz para [etapas de pré-processamento de valor do item do host](#host-item-value-preprocessing-steps).|
|interface\_ref|<|string|Referência à interface do host (formato: `if<N>`).|
|jmx\_endpoint|<|string|Endpoint JMX.<br>Suportado para itens JMX.|
|master_item|<| |(obrigatório para itens DEPENDENT) Elemento raiz para o item mestre do item dependente.|
| |key|string|(obrigatório) Chave do item mestre do item dependente.|
|timeout|<|string|Timeout da solicitação de polling dos dados do item.<br>Suportado para a lista de tipos de item em [Timeouts](/manual/web_interface/frontend_sections/administration/general#timeouts).|
|url|<|string|(obrigatório para itens HTTP\_AGENT) String de URL.|
|query_fields|<| |Elemento raiz para parâmetros de consulta.<br>Suportado para itens HTTP\_AGENT.|
|<|name|string|(obrigatório para itens HTTP\_AGENT) Nome do parâmetro de consulta.|
|^|value|string|Valor do parâmetro de consulta.<br>Suportado para itens HTTP\_AGENT.|
|parameters|<| |Elemento raiz para parâmetros definidos pelo usuário.<br>Suportado para itens ITEM\_TYPE\_SCRIPT e ITEM\_TYPE\_BROWSER.|
|<|name|string|(obrigatório para itens ITEM\_TYPE\_SCRIPT e ITEM\_TYPE\_BROWSER) Nome do parâmetro definido pelo usuário.|
|^|value|string|Valor do parâmetro definido pelo usuário.<br>Suportado para itens ITEM\_TYPE\_SCRIPT e ITEM\_TYPE\_BROWSER.|
|posts|<|string|Dados do corpo da requisição HTTP(S).<br>Suportado para itens HTTP\_AGENT.|
|status\_codes|<|string|Intervalos de códigos de status HTTP necessários, separados por vírgulas.<br>Suportado para itens HTTP\_AGENT.|
|follow\_redirects|<|string|Seguir redirecionamentos de resposta ao coletar dados.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ NO (0), YES (1, padrão).|
|post\_type|<|string|Tipo de corpo de dados postados.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ RAW (0, padrão), JSON (2), XML (3).|
|http\_proxy|<|string|String de conexão do proxy HTTP(S).<br>Suportado para itens HTTP\_AGENT.|
|headers|<| |Elemento raiz para cabeçalhos de requisição HTTP(S).<br>Suportado para itens HTTP\_AGENT.|
|<|name|string|(obrigatório para itens HTTP\_AGENT) Nome do cabeçalho.|
|^|value|string|(obrigatório para itens HTTP\_AGENT) Valor do cabeçalho.|
|retrieve\_mode|<|string|Qual parte da resposta deve ser armazenada.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ BODY (0, padrão), HEADERS (1), BOTH (2).|
|request\_method|<|string|Tipo de método de requisição.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ GET (0, padrão), POST (1), PUT (2), HEAD (3).|
|output\_format|<|string|Como processar a resposta.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ RAW (0, padrão), JSON (1).|
|allow\_traps|<|string|Permitir popular o valor de forma semelhante ao item trapper.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|ssl\_cert\_file|<|string|Caminho do arquivo da chave pública SSL.<br>Suportado para itens HTTP\_AGENT.|
|ssl\_key\_file|<|string|Caminho do arquivo da chave privada SSL.<br>Suportado para itens HTTP\_AGENT.|
|ssl\_key\_password|<|string|Senha para o arquivo da chave SSL.<br>Suportado para itens HTTP\_AGENT.|
|verify\_peer|<|string|Se deve validar que o certificado do host é autêntico.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|verify\_host|<|string|Se deve validar que o nome do host para a conexão corresponde ao do certificado do host.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|tags|<| |Elemento raiz para tags do item.|
|<|tag|string|(obrigatório) Nome da tag.|
|^|value|string|Valor da tag.|
|triggers|<| |Elemento raiz para [triggers de itens do host](#host-item-triggers).|

::: noteclassic
Veja também: [Objeto item](/manual/api/reference/item/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/11a71dce-8a2e4e2f})

[comment]: # ({4928b4c6-f0f3fd08})
##### Etapas de pré-processamento do valor do item do host

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|type|<|string|(obrigatório) O tipo de etapa de pré-processamento do valor do item.<br>Valores possíveis:^[1](#footnotes)^ MULTIPLIER (1), RTRIM (2), LTRIM (3), TRIM (4), REGEX (5), BOOL\_TO\_DECIMAL (6), OCTAL\_TO\_DECIMAL (7), HEX\_TO\_DECIMAL (8), SIMPLE\_CHANGE (9, calculado: valor recebido - valor anterior), CHANGE\_PER\_SECOND (10, calculado: (valor recebido - valor anterior)/(hora atual - hora da última verificação)), XMLPATH (11), JSONPATH (12), IN\_RANGE (13), MATCHES\_REGEX (14), NOT\_MATCHES\_REGEX (15), CHECK\_JSON\_ERROR (16), CHECK\_XML\_ERROR (17), CHECK\_REGEX\_ERROR (18), DISCARD\_UNCHANGED (19), DISCARD\_UNCHANGED\_HEARTBEAT (20), JAVASCRIPT (21), PROMETHEUS\_PATTERN (22), PROMETHEUS\_TO\_JSON (23), CSV\_TO\_JSON (24), STR\_REPLACE (25), CHECK\_NOT\_SUPPORTED (26), XML\_TO\_JSON (27), SNMP\_WALK\_VALUE (28), SNMP\_WALK\_TO\_JSON (29), SNMP\_GET\_VALUE (30).|
|parameters|<| |(obrigatório) Elemento raiz para os parâmetros da etapa de pré-processamento do valor do item.|
| |parameter|string|Parâmetro individual da etapa de pré-processamento do valor do item.|
|error\_handler|<|string|Tipo de ação usada em caso de falha na etapa de pré-processamento.<br>Valores possíveis:^[1](#footnotes)^ ORIGINAL\_ERROR (0, padrão), DISCARD\_VALUE (1), CUSTOM\_VALUE (2), CUSTOM\_ERROR (3).|
|error\_handler\_params|<|string|Parâmetros do manipulador de erros.|

::: noteclassic
Veja também: [Objeto de pré-processamento do item](/manual/api/reference/item/object#item-preprocessing) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/4928b4c6-f0f3fd08})

[comment]: # ({6fddf74c-5ff5f79a})
##### Triggers de item de host

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|uuid|<|string|(obrigatório) Identificador exclusivo para este trigger.|
|expression|<|string|(obrigatório) Expressão do trigger.|
|recovery\_mode|<|string|Base para geração de eventos OK.<br>Valores possíveis:^[1](#footnotes)^ EXPRESSION (0, padrão), RECOVERY\_EXPRESSION (1), NONE (2).|
|recovery\_expression|<|string|Expressão de recuperação do trigger.|
|correlation\_mode|<|string|Modo de correlação (sem correlação de eventos ou correlação de eventos por tag).<br>Valores possíveis:^[1](#footnotes)^ DISABLED (0, padrão), TAG\_VALUE (1).|
|correlation\_tag|<|string|O nome da tag a ser usada para correlação de eventos.|
|name|<|string|(obrigatório) Nome do trigger.|
|event\_name|<|string|Nome do evento.|
|opdata|<|string|Dados operacionais.|
|url\_name|<|string|Rótulo para a URL associada ao trigger.|
|url|<|string|URL associada ao trigger.|
|status|<|string|Status do trigger.<br>Valores possíveis:^[1](#footnotes)^ ENABLED (0, padrão), DISABLED (1).|
|priority|<|string|Severidade do trigger.<br>Valores possíveis:^[1](#footnotes)^ NOT\_CLASSIFIED (0, padrão), INFO (1), WARNING (2), AVERAGE (3), HIGH (4), DISASTER (5).|
|description|<|text|Descrição do trigger.|
|type|<|string|Tipo de geração de evento (evento de problema único ou múltiplos eventos de problema).<br>Valores possíveis:^[1](#footnotes)^ SINGLE (0, padrão), MULTIPLE (1).|
|manual\_close|<|string|Fechamento manual de eventos de problema.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|dependencies|<| |Elemento raiz para dependências.|
|<|name|string|(obrigatório) Nome do trigger de dependência.|
|^|expression|string|(obrigatório) Expressão do trigger de dependência.|
|^|recovery\_expression|string|Expressão de recuperação do trigger de dependência.|
|tags|<| |Elemento raiz para tags do trigger.|
|<|tag|string|(obrigatório) Nome da tag.|
|^|value|string|Valor da tag.|

::: noteclassic
Veja também: [Objeto trigger](/manual/api/reference/trigger/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/6fddf74c-5ff5f79a})

[comment]: # ({df622d27-19e8eae6})
#### Regras de descoberta de baixo nível de host

::: noteimportant
A maioria dos elementos das regras de descoberta de baixo nível de host são os mesmos que para [itens de host](#host-items).
A tabela abaixo descreve os elementos que diferem dos itens de host.
:::

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|type|<|string|Tipo de item.<br>Valores possíveis:^[1](#footnotes)^ ZABBIX\_PASSIVE (0, padrão), TRAP (2), SIMPLE (3), INTERNAL (5), ZABBIX\_ACTIVE (7), EXTERNAL (10), ODBC (11), IPMI (12), SSH (13), TELNET (14), JMX (16), DEPENDENT (18), HTTP\_AGENT (19), SNMP\_AGENT (20), ITEM\_TYPE\_SCRIPT (21), ITEM\_TYPE\_BROWSER (22).|
|key|<|string|(obrigatório) A chave da regra de descoberta de baixo nível.|
|filter|<| |Elemento raiz para [filtros de regras de descoberta de baixo nível de host](#host-low-level-discovery-rule-filters).|
|lifetime|<|string|Período de tempo (usando segundos, [sufixo de tempo](/manual/appendix/suffixes#time-suffixes) ou [macro de usuário](/manual/config/macros/user_macros)), após o qual os recursos não descobertos serão excluídos.<br>Padrão: 7d.|
|lifetime_type|<|string|Cenário para excluir recursos LLD perdidos.<br>Valores possíveis: DELETE\_NEVER, DELETE\_IMMEDIATELY, DELETE\_AFTER.|
|enabled_lifetime|<|string|Período de tempo (usando segundos, [sufixo de tempo](/manual/appendix/suffixes#time-suffixes) ou [macro de usuário](/manual/config/macros/user_macros)), após o qual os recursos não descobertos serão desabilitados.|
|enabled_lifetime_type|<|string|Cenário para desabilitar recursos LLD perdidos.<br>Valores possíveis: DISABLE\_NEVER, DISABLE\_IMMEDIATELY, DISABLE\_AFTER.|
|item\_prototypes|<| |Elemento raiz para elementos de protótipo de item de host, que são os mesmos que para [itens de host](#host-items).|
|trigger\_prototypes|<| |Elemento raiz para elementos de protótipo de trigger de host, que são os mesmos que para [triggers de item de host](#host-item-triggers).|
|graph\_prototypes|<| |Elemento raiz para protótipos de gráficos de host, que são os mesmos que para [gráficos de host](#host-graphs).|
|host\_prototypes|<| |Elemento raiz para protótipos de host, que são os mesmos que para [hosts](#hosts).|
|master_item|<|string|(obrigatório para regras DEPENDENT) Elemento raiz para o item mestre da regra dependente.|
|lld\_macro\_paths|<| |Elemento raiz para caminhos de macro de regra de descoberta de baixo nível.|
|<|lld\_macro|string|(obrigatório) Nome da macro da regra de descoberta de baixo nível.|
|^|path|string|(obrigatório) Seletor para o valor, que será atribuído à macro correspondente.|
|preprocessing|<| |Elemento raiz para pré-processamento de valor de regra de descoberta de baixo nível.|
| |step| |Elemento raiz para elementos de etapa de pré-processamento de valor de regra de descoberta de baixo nível, que são os mesmos que para [etapas de pré-processamento de valor de item de host](#host-item-preprocessing-steps), exceto com menos valores possíveis. Veja também: [Objeto de pré-processamento de regra LLD](/manual/api/reference/discoveryrule/object#lld-rule-preprocessing).|
|overrides|<| |Elemento raiz para regras de sobrescrita de regra de descoberta de baixo nível.|
|<|name|string|(obrigatório) Nome único da sobrescrita.|
|^|step|string|(obrigatório) Número de ordem único da sobrescrita.|
|^|stop|string|Parar o processamento das próximas sobrescritas se corresponder.|
|^|filter| |Elemento raiz para elementos de filtro de regra de sobrescrita de regra de descoberta de baixo nível, que são os mesmos que para [filtros de regras de descoberta de baixo nível de host](#host-low-level-discovery-rule-filters).|
|^|operations| |Elemento raiz para [operações de sobrescrita de regra de descoberta de baixo nível de host](#host-low-level-discovery-rule-override-operations).|

::: noteclassic
Veja também: [Objeto de regra LLD](/manual/api/reference/discoveryrule/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/df622d27-19e8eae6})

[comment]: # ({0d030aaa-a75b2d66})
##### Filtros de regras de descoberta de baixo nível de host

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|evaltype|<|string|Substitui o método de avaliação da condição do filtro.<br>Valores possíveis:^[1](#footnotes)^ AND\_OR (0, padrão), AND (1), OR (2), FORMULA (3).|
|formula|<|string|Fórmula de cálculo personalizada para as condições do filtro.|
|conditions|<| |Elemento raiz para as condições do filtro.|
|<|macro|string|(obrigatório) O nome da macro de descoberta de baixo nível para realizar a verificação.|
|^|value|string|Valor para comparar.|
|^|operator|string|Operador de condição.<br>Valores possíveis:^[1](#footnotes)^ MATCHES\_REGEX (8, padrão), NOT\_MATCHES\_REGEX (9).|
|^|formulaid|string|(obrigatório) ID exclusivo arbitrário que é usado para referenciar uma condição da expressão personalizada. Só pode conter letras maiúsculas. O ID deve ser definido pelo usuário ao modificar as condições do filtro, mas será gerado novamente ao solicitá-las posteriormente.|

::: noteclassic
Veja também: [Objeto de filtro de regra de LLD](/manual/api/reference/discoveryrule/object#lld-rule-filter) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/0d030aaa-a75b2d66})

[comment]: # ({f62c5cea-77148deb})
##### Operações de substituição de regras de descoberta de baixo nível de host

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|operationobject|<|string|Objeto ao qual a operação é aplicada.<br>Valores possíveis:^[1](#footnotes)^ ITEM_PROTOTYPE (0), TRIGGER_PROTOTYPE (1), GRAPH_PROTOTYPE (2), HOST_PROTOTYPE (3).|
|operator|<|string|Operador da condição de substituição.<br>Valores possíveis:^[1](#footnotes)^ EQUAL (1), NOT_EQUAL (2), LIKE (3), NOT_LIKE (4), REGEXP (5), NOT_REGEXP (6).|
|value|<|string|Uma expressão regular ou uma string para o operador de condição de substituição.|
|status|<|string|Status do objeto após a operação de substituição.|
|discover|<|string|Se o objeto é adicionado como resultado da descoberta.|
|delay|<|string|Intervalo de atualização definido para o protótipo de item após a operação de substituição.|
|history|<|string|Período de armazenamento do histórico definido para o protótipo de item após a operação de substituição.|
|trends|<|string|Período de armazenamento de tendências definido para o protótipo de item após a operação de substituição.|
|severity|<|string|Gravidade do protótipo de trigger definida após a operação de substituição.|
|tags|<| |Elemento raiz para as tags definidas para o objeto após a operação de substituição.|
|<|tag|string|(obrigatório) Nome da tag.|
|^|value|string|Valor da tag.|
|templates|<| |Elemento raiz para os templates vinculados ao protótipo de host após a operação de substituição.|
| |name|string|(obrigatório) Nome do template.|
|inventory_mode|<|string|Modo de inventário do protótipo de host definido após a operação de substituição.|

::: noteclassic
Veja também: [Objeto de operação de substituição de regra LLD](/manual/api/reference/discoveryrule/object#lld-rule-override-operation) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/f62c5cea-77148deb})

[comment]: # ({776aa762-cae5eb15})
#### Cenários web do host

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|uuid|<|string|(obrigatório) Identificador exclusivo para este cenário web.|
|name|<|string|(obrigatório) Nome do cenário web.|
|delay|<|string|Frequência (usando segundos, [sufixo de tempo](/manual/appendix/suffixes#time-suffixes) ou [macro de usuário](/manual/config/macros/user_macros)) de execução do cenário web.<br>Padrão: 1m.|
|attempts|<|integer|O número de tentativas para executar as etapas do cenário web.<br>Valores possíveis: 1-10 (padrão: 1).|
|agent|<|string|Agent do cliente. O Zabbix irá simular ser o navegador selecionado.<br>Isso é útil quando um site retorna conteúdo diferente para navegadores diferentes.<br>Padrão: Zabbix.|
|http\_proxy|<|string|Proxy que será usado pelo cenário web fornecido como: `http://[username[:password]@]proxy.example.com[:port]`|
|variables|<| |Elemento raiz para variáveis de cenário web que podem ser usadas nas etapas do cenário.|
|<|name|string|(obrigatório) Nome da variável.|
|^|value|text|(obrigatório) Valor da variável.|
|headers|<| |Elemento raiz para cabeçalhos HTTP a serem enviados ao realizar uma requisição.<br>Os cabeçalhos devem ser listados usando a mesma sintaxe que apareceriam no protocolo HTTP.|
|<|name|string|(obrigatório) Nome do cabeçalho.|
|^|value|text|(obrigatório) Valor do cabeçalho.|
|status|<|string|Status do cenário web.<br>Valores possíveis:^[1](#footnotes)^ ENABLED (0, padrão), DISABLED (1).|
|authentication|<|string|Método de autenticação.<br>Valores possíveis:^[1](#footnotes)^ NONE (0, padrão), BASIC (1), NTLM (2), Kerberos (3) ou Digest (4).|
|http\_user|<|string|Nome de usuário usado para autenticação BASIC (HTTP), NTLM, Kerberos ou Digest.|
|http\_password|<|string|Senha usada para autenticação BASIC (HTTP), NTLM, Kerberos ou Digest.|
|verify\_peer|<|string|Verifica o certificado SSL do servidor web.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|verify\_host|<|string|Verifica se o campo *Common Name* ou o campo *Subject Alternate Name* do certificado do servidor web corresponde.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|ssl\_cert\_file|<|string|Nome do arquivo de certificado SSL usado para autenticação do cliente (deve estar no formato PEM).|
|ssl\_key\_file|<|string|Nome do arquivo de chave privada SSL usado para autenticação do cliente (deve estar no formato PEM).|
|ssl\_key\_password|<|string|Senha do arquivo de chave privada SSL.|
|steps|<| |(obrigatório) Elemento raiz para [etapas do cenário web do host](#host-web-scenario-steps).|
|tags|<| |Elemento raiz para tags do cenário web.|
|<|tag|string|(obrigatório) Nome da tag.|
|^|value|string|Valor da tag.|

::: noteclassic
Veja também: [Objeto de cenário web](/manual/api/reference/httptest/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/776aa762-cae5eb15})

[comment]: # ({2818e5c8-3645afb3})
##### Etapas do cenário web do host

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|name|<|string|(obrigatório) Nome da etapa do cenário web.|
|url|<|string|(obrigatório) URL para monitoramento.|
|query\_fields|<| |Elemento raiz para parâmetros de consulta (um array de campos HTTP a serem adicionados à URL ao executar uma solicitação).|
|<|name|string|(obrigatório) Nome do parâmetro de consulta.|
|^|value|string|Valor do parâmetro de consulta.|
|posts|<| |Elemento raiz para variáveis HTTP POST (uma string (dados brutos de post) ou um array de campos HTTP (dados de campo de formulário)).|
|<|name|string|(obrigatório) Nome do campo de post.|
|^|value|string|(obrigatório) Valor do campo de post.|
|variables|<| |Elemento raiz das variáveis de nível de etapa (macros) que devem ser aplicadas após esta etapa.<br>Se o valor da variável tiver o prefixo 'regex:', então seu valor será extraído dos dados retornados por esta etapa de acordo com o padrão de expressão regular após o prefixo 'regex:'|
|<|name|string|(obrigatório) Nome da variável.|
|^|value|text|(obrigatório) Valor da variável.|
|headers|<| |Elemento raiz para cabeçalhos HTTP a serem enviados ao executar uma solicitação.|
|<|name|string|(obrigatório) Nome do cabeçalho.|
|^|value|text|(obrigatório) Valor do cabeçalho.|
|follow\_redirects|<|string|Seguir redirecionamentos HTTP.<br>Valores possíveis:^[1](#footnotes)^ NÃO (0), SIM (1, padrão).|
|retrieve\_mode|<|string|Modo de obtenção da resposta HTTP.<br>Valores possíveis:^[1](#footnotes)^ BODY (0, padrão), HEADERS (1), BOTH (2).|
|timeout|<|string|Timeout (usando segundos, [sufixo de tempo](/manual/appendix/suffixes#time-suffixes) ou [macro de usuário](/manual/config/macros/user_macros)) da execução da etapa.<br>Padrão: 15s.|
|required|<|string|Texto que deve estar presente na resposta (ignorado se vazio).|
|status\_codes|<|string|Uma lista separada por vírgulas de códigos de status HTTP aceitos (por exemplo, `200-201,210-299`; ignorado se vazio).|

::: noteclassic
Veja também: [Objeto de etapa de cenário web](/manual/api/reference/httptest/object#scenario-step) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/2818e5c8-3645afb3})

[comment]: # ({eefa7133-0a8a430a})
#### Gráficos de host

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|uuid|<|string|Identificador exclusivo do gráfico.|
|name|<|string|(obrigatório) Nome do gráfico.|
|width|<|integer|Largura do gráfico, em pixels.<br>Usado para visualização e para gráficos de pizza/explodidos.<br>Valores possíveis:^[1](#footnotes)^ 20-65535 (padrão: 900).|
|height|<|integer|Altura do gráfico, em pixels.<br>Usado para visualização e para gráficos de pizza/explodidos.<br>Valores possíveis:^[1](#footnotes)^ 20-65535 (padrão: 900).|
|yaxismin|<|double|Valor mínimo do eixo Y.<br>Suportado para valor mínimo FIXO do eixo Y.<br>Padrão: 0.|
|yaxismax|<|double|Valor máximo do eixo Y.<br>Suportado para valor máximo FIXO do eixo X.<br>Padrão: 0.|
|show\_work\_period|<|string|Destacar horas não úteis.<br>Suportado para gráficos NORMAL e EMPILHADO.<br>Valores possíveis:^[1](#footnotes)^ NÃO (0), SIM (1, padrão).|
|show\_triggers|<|string|Exibir valores simples de trigger como uma linha.<br>Suportado para gráficos NORMAL e EMPILHADO.<br>Valores possíveis:^[1](#footnotes)^ NÃO (0), SIM (1, padrão).|
|type|<|string|Tipo de gráfico.<br>Valores possíveis:^[1](#footnotes)^ NORMAL (0, padrão), EMPILHADO (1), PIZZA (2), EXPLODIDO (3).|
|show\_legend|<|string|Exibir legenda do gráfico.<br>Valores possíveis:^[1](#footnotes)^ NÃO (0), SIM (1, padrão).|
|show\_3d|<|string|Habilitar estilo 3D.<br>Suportado para gráficos NORMAL e EMPILHADO.<br>Valores possíveis:^[1](#footnotes)^ NÃO (0, padrão), SIM (1).|
|percent\_left|<|double|Exibir a linha de percentil para o eixo esquerdo.<br>Suportado para gráficos NORMAL.<br>Padrão: 0.|
|percent\_right|<|double|Exibir a linha de percentil para o eixo direito.<br>Suportado para gráficos NORMAL.<br>Padrão: 0.|
|ymin\_type\_1|<|string|Valor mínimo do eixo Y.<br>Suportado para gráficos NORMAL e EMPILHADO.<br>Valores possíveis:^[1](#footnotes)^ CALCULADO (0, padrão), FIXO (1), ITEM (2).|
|ymin\_item\_1|<| |(obrigatório se `ymin_type_1` for definido como `ITEM`) Elemento raiz para detalhes individuais do item.|
|<|host|string|(obrigatório) Host do item.|
|^|key|string|(obrigatório) Chave do item.|
|ymax\_type\_1|<|string|Valor máximo do eixo Y.<br>Suportado para gráficos NORMAL e EMPILHADO.<br>Valores possíveis:^[1](#footnotes)^ CALCULADO (0, padrão), FIXO (1), ITEM (2).|
|ymax\_item\_1|<| |(obrigatório se `ymax_type_1` for definido como `ITEM`) Elemento raiz para detalhes individuais do item.|
|<|host|string|(obrigatório) Host do item.|
|^|key|string|(obrigatório) Chave do item.|
|graph\_items|<| |(obrigatório) Elemento raiz para [itens de gráfico de host](#host-graph-items).|

::: noteclassic
Veja também: [Objeto gráfico](/manual/api/reference/graph/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/eefa7133-0a8a430a})

[comment]: # ({7b0dd7dd-21ce205d})
##### Itens do gráfico do host

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|sortorder|<|integer|Ordem de desenho. O menor valor é desenhado primeiro. Pode ser usado para desenhar linhas ou regiões atrás (ou na frente) de outra.|
|drawtype|<|string|Estilo de desenho do item do gráfico.<br>Suportado para gráficos NORMAIS.<br>Valores possíveis:^[1](#footnotes)^ SINGLE\_LINE (0, padrão), FILLED\_REGION (1), BOLD\_LINE (2), DOTTED\_LINE (3), DASHED\_LINE (4), GRADIENT\_LINE (5).|
|color|<|string|Cor do elemento (6 símbolos, hex).|
|yaxisside|<|string|Lado do gráfico onde a escala Y do item do gráfico será desenhada.<br>Suportado para gráficos NORMAIS e EMPILHADOS.|<br>Valores possíveis:^[1](#footnotes)^ LEFT (0, padrão), RIGHT (1).|
|calc\_fnc|<|string|Dados a serem desenhados se mais de um valor existir para um item.<br>Valores possíveis:^[1](#footnotes)^ MIN (1), AVG (2, padrão), MAX (4), ALL (7; mínimo, média e máximo; suportado para gráficos simples), LAST (9, suportado para gráficos de pizza/explodidos).|
|type|<|string|Tipo de item do gráfico.<br>Valores possíveis:^[1](#footnotes)^ SIMPLE (0, padrão), GRAPH\_SUM (2; o valor do item representa toda a pizza; suportado para gráficos de pizza/explodidos).|
|item|<| |(obrigatório) Item individual.|
|<|host|string|(obrigatório) Host do item.|
|^|key|string|(obrigatório) Chave do item.|

::: noteclassic
Veja também: [Objeto de item de gráfico](/manual/api/reference/graphitem/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/7b0dd7dd-21ce205d})

[comment]: # ({33208c4a-216805df})
#### Mapas de valores do host

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|uuid|<|string|(obrigatório) Identificador exclusivo para este mapa de valores.|
|name|<|string|(obrigatório) Nome do mapa de valores.|
|mapping|<| |Elemento raiz para mapeamentos.|
|<|type|string|Tipo de correspondência de mapeamento.<br>Valores possíveis:^[1](#footnotes)^ EQUAL (0, padrão), GREATER_OR_EQUAL (2), LESS_OR_EQUAL (3), IN_RANGE (4), REGEXP (5), DEFAULT (6).|
|^|value|string|Valor original.|
|^|newvalue|string|(obrigatório) Valor para o qual o valor original é mapeado.|

::: noteclassic
Veja também: [Objeto de mapa de valores](/manual/api/reference/valuemap/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/33208c4a-216805df})

[comment]: # ({8a9ebde1-869bd76e})
## Notas de rodapé

^1^ Os valores inteiros da API entre colchetes, por exemplo, ENABLED (0), são mencionados apenas para referência.
Para obter mais informações, consulte a página do objeto da API vinculada na entrada da tabela ou no final de cada seção.

[comment]: # ({/8a9ebde1-869bd76e})

[comment]: # ({adaceae4-e8fbaf7c})
# 3 Templates

[comment]: # ({/adaceae4-e8fbaf7c})

[comment]: # ({8456e9da-02fec82c})
#### Visão geral

Os templates são [exportados](/manual/xml_export_import) com muitos objetos relacionados e relações de objetos.

A exportação de template contém:

-   Grupos de templates vinculados
-   Grupos de hosts vinculados (se usados na configuração de [prototipagem de host](/manual/discovery/low_level_discovery/host_prototypes))
-   Dados do template
-   Vinculação a outros templates
-   Vinculação a grupos de templates
-   Items vinculados diretamente
-   Triggers vinculados diretamente
-   Gráficos vinculados diretamente
-   Dashboards vinculados diretamente
-   Regras de descoberta vinculadas diretamente com todos os protótipos
-   Cenários web vinculados diretamente
-   Mapas de valores

[comment]: # ({/8456e9da-02fec82c})

[comment]: # ({9a909adc-ca3e35f8})
#### Exportando

Para exportar templates, faça o seguinte:

1. Vá para *Coleta de dados* → *Templates*.
2. Marque as caixas de seleção dos templates a serem exportados.
3. Clique em *Exportar* abaixo da lista.

![](../../../assets/en/manual/xml_export_import/export_templates.png)

Dependendo do formato selecionado, os templates são exportados para um arquivo local com um nome padrão:

-   `zabbix_export_templates.yaml` - na exportação YAML (opção padrão para exportação);
-   `zabbix_export_templates.xml` - na exportação XML;
-   `zabbix_export_templates.json` - na exportação JSON.

[comment]: # ({/9a909adc-ca3e35f8})

[comment]: # ({4c282ebe-78f6f939})
#### Importando

Para importar templates, faça o seguinte:

1. Vá para *Coleta de dados* → *Templates*.
2. Clique em *Importar* no canto superior direito.
3. Selecione o arquivo de importação.
4. Clique em *Importar* no canto inferior direito do formulário de configuração.

![](../../../assets/en/manual/xml_export_import/import_templates.png){width="600"}

Se você marcar a caixa de seleção *Opções avançadas*, uma lista detalhada de todos os elementos importáveis será exibida - marque ou desmarque cada regra de importação conforme necessário.

Se você clicar na caixa de seleção na linha *Todos*, todos os elementos abaixo dela serão marcados/desmarcados.

Regras de importação:

|Regra|Descrição|
|----|-----------|
|*Atualizar existentes*|Os elementos existentes serão atualizados usando os dados do arquivo de importação. Caso contrário, eles não serão atualizados.|
|*Criar novos*|Novos elementos serão criados usando os dados do arquivo de importação. Caso contrário, eles não serão criados.|
|*Excluir ausentes*|Os elementos existentes que não estiverem presentes no arquivo de importação serão removidos. Caso contrário, eles não serão removidos.<br>Se *Excluir ausentes* estiver marcado para *Vinculação de template*, a vinculação de template atual que não estiver presente no arquivo de importação será desvinculada. As entidades (items, triggers, gráficos, etc.) herdadas dos templates desvinculados não serão removidas (a menos que a opção *Excluir ausentes* também seja selecionada para cada entidade).|

Na próxima tela, você poderá visualizar o conteúdo de um template sendo importado.
Se este for um novo template, todos os elementos serão listados em verde.
Se estiver atualizando um template existente, os novos elementos do template serão destacados em verde; os elementos removidos do template serão destacados em vermelho; os elementos que não foram alterados serão listados em um fundo cinza.

![](../../../assets/en/manual/xml_export_import/import_templates_details.png){width="600"}

O menu à esquerda pode ser usado para navegar pela lista de alterações.
A seção *Atualizado* destaca todas as alterações feitas nos elementos existentes do template.
A seção *Adicionado* lista os novos elementos do template.
Os elementos em cada seção são agrupados por tipo de elemento; clique na seta cinza para expandir ou recolher o grupo de elementos.

![](../../../assets/en/manual/xml_export_import/import_templates_menu.png)

Revise as alterações do template e clique em *Importar* para realizar a importação do template.
Uma mensagem de sucesso ou falha da importação será exibida no frontend.

[comment]: # ({/4c282ebe-78f6f939})

[comment]: # ({a7446e09-c04b1514})
#### Formato de exportação

Formato de exportação em YAML:

```yaml
zabbix_export:
  version: '7.0'
  template_groups:
    - uuid: a571c0d144b14fd4a87a9d9b2aa9fcd6
      name: Templates/Applications
  host_groups:
    - uuid: a571c0d144b14fd4a87a9d9b2aa9fcd6
      name: Applications
  templates:
    - uuid: 56079badd056419383cc26e6a4fcc7e0
      template: VMware
      name: VMware
      description: |
        Você pode discutir este template ou deixar seu feedback em nosso fórum https://www.zabbix.com/forum/zabbix-suggestions-and-feedback/

        Versão da ferramenta de template utilizada: 0.41
      groups:
        - name: Templates/Applications
      items:
        - uuid: 5ce209f4d94f460488a74a92a52d92b1
          name: 'VMware: Event log'
          type: SIMPLE
          key: 'vmware.eventlog[{$VMWARE.URL},skip]'
          history: 7d
          trends: '0'
          value_type: LOG
          username: '{$VMWARE.USERNAME}'
          password: '{$VMWARE.PASSWORD}'
          description: 'Coleta do log de eventos do VMware.'
          tags:
            - tag: component
              value: log
        - uuid: ee2edadb8ce943ef81d25dbbba8667a4
          name: 'VMware: Full name'
          type: SIMPLE
          key: 'vmware.fullname[{$VMWARE.URL}]'
          delay: 1h
          history: 7d
          trends: '0'
          value_type: CHAR
          username: '{$VMWARE.USERNAME}'
          password: '{$VMWARE.PASSWORD}'
          description: 'Nome completo do serviço VMware.'
          preprocessing:
            - type: DISCARD_UNCHANGED_HEARTBEAT
              parameters:
                - 1d
          tags:
            - tag: component
              value: system
        - uuid: a0ec9145f2234fbea79a28c57ebdb44d
          name: 'VMware: Version'
          type: SIMPLE
          key: 'vmware.version[{$VMWARE.URL}]'
          delay: 1h
          history: 7d
          trends: '0'
          value_type: CHAR
          username: '{$VMWARE.USERNAME}'
          password: '{$VMWARE.PASSWORD}'
          description: 'Versão do serviço VMware.'
          preprocessing:
            - type: DISCARD_UNCHANGED_HEARTBEAT
              parameters:
                - 1d
          tags:
            - tag: component
              value: system
      discovery_rules:
        - uuid: 16ffc933cce74cf28a6edf306aa99782
          name: 'Discover VMware clusters'
          type: SIMPLE
          key: 'vmware.cluster.discovery[{$VMWARE.URL}]'
          delay: 1h
          username: '{$VMWARE.USERNAME}'
          password: '{$VMWARE.PASSWORD}'
          description: 'Descoberta de clusters'
          item_prototypes:
            - uuid: 46111f91dd564a459dbc1d396e2e6c76
              name: 'VMware: Status of "{#CLUSTER.NAME}" cluster'
              type: SIMPLE
              key: 'vmware.cluster.status[{$VMWARE.URL},{#CLUSTER.NAME}]'
              history: 7d
              username: '{$VMWARE.USERNAME}'
              password: '{$VMWARE.PASSWORD}'
              description: 'Status do cluster VMware.'
              valuemap:
                name: 'VMware status'
              tags:
                - tag: cluster
                  value: '{#CLUSTER.NAME}'
                - tag: component
                  value: cluster
        - uuid: 8fb6a45cbe074b0cb6df53758e2c6623
          name: 'Discover VMware datastores'
          type: SIMPLE
          key: 'vmware.datastore.discovery[{$VMWARE.URL}]'
          delay: 1h
          username: '{$VMWARE.USERNAME}'
          password: '{$VMWARE.PASSWORD}'
          item_prototypes:
            - uuid: 4b61838ba4c34e709b25081ae5b059b5
              name: 'VMware: Average read latency of the datastore {#DATASTORE}'
              type: SIMPLE
              key: 'vmware.datastore.read[{$VMWARE.URL},{#DATASTORE},latency]'
              history: 7d
              username: '{$VMWARE.USERNAME}'
              password: '{$VMWARE.PASSWORD}'
              description: 'Tempo de leitura de uma operação no datastore (milissegundos).'
              tags:
                - tag: component
                  value: datastore
                - tag: datastore
                  value: '{#DATASTORE}'
            - uuid: 5355c401dc244bc588ccd18767577c93
              name: 'VMware: Free space on datastore {#DATASTORE} (percentage)'
              type: SIMPLE
              key: 'vmware.datastore.size[{$VMWARE.URL},{#DATASTORE},pfree]'
              delay: 5m
              history: 7d
              value_type: FLOAT
              units: '%'
              username: '{$VMWARE.USERNAME}'
              password: '{$VMWARE.PASSWORD}'
              description: 'Espaço do datastore VMware em porcentagem do total.'
              tags:
                - tag: component
                  value: datastore
                - tag: datastore
                  value: '{#DATASTORE}'
            - uuid: 84f13c4fde2d4a17baaf0c8c1eb4f2c0
              name: 'VMware: Total size of datastore {#DATASTORE}'
              type: SIMPLE
              key: 'vmware.datastore.size[{$VMWARE.URL},{#DATASTORE}]'
              delay: 5m
              history: 7d
              units: B
              username: '{$VMWARE.USERNAME}'
              password: '{$VMWARE.PASSWORD}'
              description: 'Espaço do datastore VMware em bytes.'
              tags:
                - tag: component
                  value: datastore
                - tag: datastore
                  value: '{#DATASTORE}'
            - uuid: 540cd0fbc56c4b8ea19f2ff5839ce00d
              name: 'VMware: Average write latency of the datastore {#DATASTORE}'
              type: SIMPLE
              key: 'vmware.datastore.write[{$VMWARE.URL},{#DATASTORE},latency]'
              history: 7d
              username: '{$VMWARE.USERNAME}'
              password: '{$VMWARE.PASSWORD}'
              description: 'Tempo de escrita de uma operação no datastore (milissegundos).'
              tags:
                - tag: component
                  value: datastore
                - tag: datastore
                  value: '{#DATASTORE}'
        - uuid: a5bc075e89f248e7b411d8f960897a08
          name: 'Discover VMware hypervisors'
          type: SIMPLE
          key: 'vmware.hv.discovery[{$VMWARE.URL}]'
          delay: 1h
          username: '{$VMWARE.USERNAME}'
          password: '{$VMWARE.PASSWORD}'
          description: 'Descoberta de hipervisores.'
          host_prototypes:
            - uuid: 051a1469d4d045cbbf818fcc843a352e
              host: '{#HV.UUID}'
              name: '{#HV.NAME}'
              group_links:
                - group:
                    name: Applications
              group_prototypes:
                - name: '{#CLUSTER.NAME}'
                - name: '{#DATACENTER.NAME}'
              templates:
                - name: 'VMware Hypervisor'
              macros:
                - macro: '{$VMWARE.HV.UUID}'
                  value: '{#HV.UUID}'
                  description: 'UUID do hipervisor.'
              custom_interfaces: 'YES'
              interfaces:
                - ip: '{#HV.IP}'
        - uuid: 9fd559f4e88c4677a1b874634dd686f5
          name: 'Discover VMware VMs'
          type: SIMPLE
          key: 'vmware.vm.discovery[{$VMWARE.URL}]'
          delay: 1h
          username: '{$VMWARE.USERNAME}'
          password: '{$VMWARE.PASSWORD}'
          description: 'Descoberta de máquinas virtuais convidadas.'
          host_prototypes:
            - uuid: 23b9ae9d6f33414880db1cb107115810
              host: '{#VM.UUID}'
              name: '{#VM.NAME}'
              group_links:
                - group:
                    name: Applications
              group_prototypes:
                - name: '{#CLUSTER.NAME} (vm)'
                - name: '{#DATACENTER.NAME}/{#VM.FOLDER} (vm)'
                - name: '{#HV.NAME}'
              templates:
                - name: 'VMware Guest'
              macros:
                - macro: '{$VMWARE.VM.UUID}'
                  value: '{#VM.UUID}'
                  description: 'UUID da máquina virtual convidada.'
              custom_interfaces: 'YES'
              interfaces:
                - ip: '{#VM.IP}'
      tags:
        - tag: class
          value: software
        - tag: target
          value: vmware
      macros:
        - macro: '{$VMWARE.PASSWORD}'
          description: 'Senha do usuário {$USERNAME} do serviço VMware'
        - macro: '{$VMWARE.URL}'
          description: 'URL do SDK do serviço VMware (vCenter ou hipervisor ESX) (https://servername/sdk)'
        - macro: '{$VMWARE.USERNAME}'
          description: 'Nome do usuário do serviço VMware'
      valuemaps:
        - uuid: 3c59c22905054d42ac4ee8b72fe5f270
          name: 'VMware status'
          mappings:
            - value: '0'
              newvalue: gray
            - value: '1'
              newvalue: green
            - value: '2'
              newvalue: yellow
            - value: '3'
              newvalue: red
```

[comment]: # ({/a7446e09-c04b1514})

[comment]: # ({d8918da6-2c61d3f8})
## Elementos exportados

Os elementos exportados são explicados nas tabelas abaixo.

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|template_groups|<| |(obrigatório) Elemento raiz para grupos de templates.|
|<|uuid|string|(obrigatório) Identificador exclusivo para este grupo de templates.|
|^|name|string|(obrigatório) Nome do grupo de templates.|
|host_groups|<| |(obrigatório) Elemento raiz para grupos de hosts que são usados por protótipos de host.|
|<|uuid|string|(obrigatório) Identificador exclusivo para este grupo de hosts.|
|^|name|string|(obrigatório) Nome do grupo de hosts.|
|templates|<| |Elemento raiz para [templates](#templates).|

[comment]: # ({/d8918da6-2c61d3f8})

[comment]: # ({a1a1d52a-bdfd38fc})
### Templates

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|uuid|<|string|(obrigatório) Identificador exclusivo para este template.|
|template|<|string|(obrigatório) Nome exclusivo do template.|
|name|<|string|Nome visível do template.|
|description|<|text|Descrição do template.|
|vendor|<| |Elemento raiz para o fornecedor do template (presente se o template exportado contiver dados do fornecedor).|
|<|name|string|(obrigatório) Nome do fornecedor do template.|
|^|version|string|(obrigatório) Versão do template.<br>Para [templates prontos para uso](/manual/config/templates_out_of_the_box), a versão é exibida da seguinte forma: versão principal do Zabbix, delimitador ("-"), número de revisão (aumentado a cada nova versão do template e redefinido a cada versão principal do Zabbix). Por exemplo, 6.4-0, 6.4-3, 7.0-0, 7.0-3.|
|templates|<| |Elemento raiz para templates vinculados.|
| |name|string|(obrigatório) Nome do template.|
|groups|<| |Elemento raiz para grupos de templates.|
| |name|string|(obrigatório) Nome do grupo de templates.|
|items|<| |Elemento raiz para [itens do template](#template-items).|
|discovery_rules|<| |Elemento raiz para [regras de descoberta de baixo nível do template](#template-low-level-discovery-rules).|
|httptests|<| |Elemento raiz para [cenários web do template](#template-web-scenarios).|
|tags|<| |Elemento raiz para tags do template.|
|<|tag|string|(obrigatório) Nome da tag.|
|^|value|string|Valor da tag.|
|macros|<| |Elemento raiz para macros de usuário do template.|
|<|macro|string|(obrigatório) Nome da macro de usuário.|
|^|type|string|Tipo de macro de usuário.<br>Valores possíveis:^[1](#footnotes)^ TEXT (0, padrão), SECRET\_TEXT (1), VAULT (2).<br>Veja também: [Objeto macro de usuário](/manual/api/reference/usermacro/object) (`type`).|
|^|value|string|Valor da macro de usuário.|
|^|description|string|Descrição da macro de usuário.|
|dashboards|<| |Elemento raiz para [dashboards do template](#template-dashboards).|
|valuemaps|<| |Elemento raiz para [mapas de valor do template](#template-value-maps).|

[comment]: # ({/a1a1d52a-bdfd38fc})

[comment]: # ({8700d81a-18631c1b})
#### Itens do template

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|uuid|<|string|(obrigatório) Identificador único para este item.|
|name|<|string|(obrigatório) Nome do item.|
|type|<|string|Tipo do item.<br>Valores possíveis:^[1](#footnotes)^ ZABBIX\_PASSIVE (0, padrão), TRAP (2), SIMPLE (3), INTERNAL (5), ZABBIX\_ACTIVE (7), EXTERNAL (10), ODBC (11), IPMI (12), SSH (13), TELNET (14), CALCULATED (15), JMX (16), SNMP\_TRAP (17), DEPENDENT (18), HTTP\_AGENT (19), SNMP\_AGENT (20), ITEM\_TYPE\_SCRIPT (21), ITEM\_TYPE\_BROWSER (22).|
|snmp\_oid|<|string|(obrigatório para itens SNMP\_AGENT) SNMP object ID.|
|key|<|string|(obrigatório) Chave do item.|
|delay|<|string|Intervalo de atualização do item.<br>Padrão: 1m. O valor será sempre 0 para itens TRAP.|
|history|<|string|Período de tempo (usando [sufixo de tempo](/manual/appendix/suffixes#time-suffixes), [macro de usuário](/manual/config/macros/user_macros) ou [macro LLD](/manual/config/macros/lld_macros)) de quanto tempo os dados de histórico devem ser armazenados.<br>Padrão: 31d.|
|trends|<|string|Período de tempo (usando [sufixo de tempo](/manual/appendix/suffixes#time-suffixes), [macro de usuário](/manual/config/macros/user_macros) ou [macro LLD](/manual/config/macros/lld_macros)) de quanto tempo os dados de tendências devem ser armazenados.<br>Padrão: 365d.|
|status|<|string|Status do item.<br>Valores possíveis:^[1](#footnotes)^ ENABLED (0, padrão), DISABLED (1).|
|value\_type|<|string|Tipo de valor recebido.<br>Valores possíveis:^[1](#footnotes)^ FLOAT (0), CHAR (1), LOG (2), UNSIGNED (3, padrão), TEXT (4), BINARY (5).|
|allowed\_hosts|<|string|Lista de endereços IP separados por vírgula dos hosts permitidos a enviar dados para o item.<br>Suportado para itens TRAP e HTTP\_AGENT.|
|units|<|string|Unidades do valor recebido (bps, B, etc.).|
|params|<|text|Parâmetros adicionais dependendo do tipo do item (script executado para itens SSH e TELNET; consulta SQL para itens ODBC; fórmula para itens CALCULATED; script para itens ITEM\_TYPE\_SCRIPT e ITEM\_TYPE\_BROWSER).|
|ipmi\_sensor|<|string|Sensor IPMI.<br>Suportado para itens IPMI.|
|authtype|<|string|Tipo de autenticação.<br>Suportado para itens SSH e HTTP\_AGENT.<br>Valores possíveis para itens SSH:^[1](#footnotes)^ PASSWORD (0, padrão), PUBLIC\_KEY (1).<br>Valores possíveis para itens HTTP\_AGENT:^[1](#footnotes)^ NONE (0, padrão), BASIC (1), NTLM (2), Kerberos (3) ou Digest (4).|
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
| |step| |Elemento raiz para [etapas de pré-processamento de valor do item do template](#template-item-value-preprocessing-steps).|
|jmx\_endpoint|<|string|Endpoint JMX.<br>Suportado para itens JMX.|
|master_item|<| |(obrigatório para itens DEPENDENT) Elemento raiz para o item mestre do item dependente.|
| |key|string|(obrigatório) Chave do item mestre do item dependente.|
|timeout|<|string|Timeout da requisição de coleta de dados do item.<br>Suportado para a [lista de tipos de item](/manual/web_interface/frontend_sections/administration/general#timeouts) com suporte a timeout.|
|url|<|string|(obrigatório para itens HTTP\_AGENT) String da URL.|
|query_fields|<| |Elemento raiz para parâmetros de consulta.<br>Suportado para itens HTTP\_AGENT.|
|<|name|string|(obrigatório para itens HTTP\_AGENT) Nome do parâmetro de consulta.|
|^|value|string|Valor do parâmetro de consulta.<br>Suportado para itens HTTP\_AGENT.|
|parameters|<| |Elemento raiz para parâmetros definidos pelo usuário.<br>Suportado para itens ITEM\_TYPE\_SCRIPT e ITEM\_TYPE\_BROWSER.|
|<|name|string|(obrigatório para itens ITEM\_TYPE\_SCRIPT e ITEM\_TYPE\_BROWSER) Nome do parâmetro definido pelo usuário.|
|^|value|string|Valor do parâmetro definido pelo usuário.<br>Suportado para itens ITEM\_TYPE\_SCRIPT e ITEM\_TYPE\_BROWSER.|
|posts|<|string|Dados do corpo da requisição HTTP(S).<br>Suportado para itens HTTP\_AGENT.|
|status\_codes|<|string|Intervalos de códigos de status HTTP requeridos, separados por vírgula.<br>Suportado para itens HTTP\_AGENT.|
|follow\_redirects|<|string|Seguir redirecionamentos de resposta ao coletar dados.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ NO (0), YES (1, padrão).|
|post\_type|<|string|Tipo do corpo de dados postados.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ RAW (0, padrão), JSON (2), XML (3).|
|http\_proxy|<|string|String de conexão do proxy HTTP(S).<br>Suportado para itens HTTP\_AGENT.|
|headers|<| |Elemento raiz para cabeçalhos de requisição HTTP(S).<br>Suportado para itens HTTP\_AGENT.|
|<|name|string|(obrigatório para itens HTTP\_AGENT) Nome do cabeçalho.|
|^|value|string|(obrigatório para itens HTTP\_AGENT) Valor do cabeçalho.|
|retrieve\_mode|<|string|Qual parte da resposta deve ser armazenada.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ BODY (0, padrão), HEADERS (1), BOTH (2).|
|request\_method|<|string|Tipo do método de requisição.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ GET (0, padrão), POST (1), PUT (2), HEAD (3).|
|output\_format|<|string|Como processar a resposta.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ RAW (0, padrão), JSON (1).|
|allow\_traps|<|string|Permitir popular valor similar ao item trapper.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|ssl\_cert\_file|<|string|Caminho do arquivo da chave pública SSL.<br>Suportado para itens HTTP\_AGENT.|
|ssl\_key\_file|<|string|Caminho do arquivo da chave privada SSL.<br>Suportado para itens HTTP\_AGENT.|
|ssl\_key\_password|<|string|Senha para o arquivo da chave SSL.<br>Suportado para itens HTTP\_AGENT.|
|verify\_peer|<|string|Se deve validar que o certificado do host é autêntico.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|verify\_host|<|string|Se deve validar que o nome do host para a conexão corresponde ao do certificado do host.<br>Suportado para itens HTTP\_AGENT.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|tags|<| |Elemento raiz para tags do item.|
|<|tag|string|(obrigatório) Nome da tag.|
|^|value|string|Valor da tag.|
|triggers|<|<|Elemento raiz para [triggers de itens do template](#template-item-triggers).|

::: noteclassic
Veja também: [Objeto item](/manual/api/reference/item/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/8700d81a-18631c1b})

[comment]: # ({b0814e0a-497cb193})
##### Etapas de pré-processamento do valor do item do template

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|type|<|string|(obrigatório) O tipo da etapa de pré-processamento do valor do item.<br>Valores possíveis:^[1](#footnotes)^ MULTIPLIER (1), RTRIM (2), LTRIM (3), TRIM (4), REGEX (5), BOOL\_TO\_DECIMAL (6), OCTAL\_TO\_DECIMAL (7), HEX\_TO\_DECIMAL (8), SIMPLE\_CHANGE (9, calculado: valor recebido - valor anterior), CHANGE\_PER\_SECOND (10, calculado: (valor recebido - valor anterior)/(hora atual - hora da última verificação)), XMLPATH (11), JSONPATH (12), IN\_RANGE (13), MATCHES\_REGEX (14), NOT\_MATCHES\_REGEX (15), CHECK\_JSON\_ERROR (16), CHECK\_XML\_ERROR (17), CHECK\_REGEX\_ERROR (18), DISCARD\_UNCHANGED (19), DISCARD\_UNCHANGED\_HEARTBEAT (20), JAVASCRIPT (21), PROMETHEUS\_PATTERN (22), PROMETHEUS\_TO\_JSON (23), CSV\_TO\_JSON (24), STR\_REPLACE (25), CHECK\_NOT\_SUPPORTED (26), XML\_TO\_JSON (27), SNMP\_WALK\_VALUE (28), SNMP\_WALK\_TO\_JSON (29), SNMP\_GET\_VALUE (30).|
|parameters|<| |(obrigatório) Elemento raiz para os parâmetros da etapa de pré-processamento do valor do item.|
| |parameter|string|Parâmetro individual da etapa de pré-processamento do valor do item.|
|error\_handler|<|string|Tipo de ação usada em caso de falha na etapa de pré-processamento.<br>Valores possíveis:^[1](#footnotes)^ ORIGINAL\_ERROR (0, padrão), DISCARD\_VALUE (1), CUSTOM\_VALUE (2), CUSTOM\_ERROR (3).|
|error\_handler\_params|<|string|Parâmetros do manipulador de erros.|

::: noteclassic
Veja também: [Objeto de pré-processamento do item](/manual/api/reference/item/object#item-preprocessing) (consulte a propriedade relevante com o mesmo nome).
:::

[comment]: # ({/b0814e0a-497cb193})

[comment]: # ({fbceca7a-8aada697})
##### Triggers de item de template

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|uuid|<|string|(obrigatório) Identificador exclusivo para este trigger.|
|expression|<|string|(obrigatório) Expressão do trigger.|
|recovery\_mode|<|string|Base para gerar eventos OK.<br>Valores possíveis:^[1](#footnotes)^ EXPRESSION (0, padrão), RECOVERY\_EXPRESSION (1), NONE (2).|
|recovery\_expression|<|string|Expressão de recuperação do trigger.|
|correlation\_mode|<|string|Modo de correlação (sem correlação de evento ou correlação de evento por tag).<br>Valores possíveis:^[1](#footnotes)^ DISABLED (0, padrão), TAG\_VALUE (1).|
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
|tags|<| |Elemento raiz para tags de trigger.|
|<|tag|string|(obrigatório) Nome da tag.|
|^|value|string|Valor da tag.|

::: noteclassic
Veja também: [Objeto trigger](/manual/api/reference/trigger/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/fbceca7a-8aada697})

[comment]: # ({13cb0aa5-2fdd304e})
#### Regras de descoberta de baixo nível do template

::: noteimportant
A maioria dos elementos da regra de descoberta de baixo nível do template são os mesmos que para [itens do template](#template-items).
A tabela abaixo descreve os elementos que diferem dos itens do template.
:::

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|type|<|string|Tipo de item.<br>Valores possíveis:^[1](#footnotes)^ ZABBIX\_PASSIVE (0, padrão), TRAP (2), SIMPLE (3), INTERNAL (5), ZABBIX\_ACTIVE (7), EXTERNAL (10), ODBC (11), IPMI (12), SSH (13), TELNET (14), JMX (16), DEPENDENT (18), HTTP\_AGENT (19), SNMP\_AGENT (20), ITEM\_TYPE\_SCRIPT (21), ITEM\_TYPE\_BROWSER (22).|
|key|<|string|(obrigatório) A chave da regra de descoberta de baixo nível.|
|filter|<| |Elemento raiz para [filtros de regra de descoberta de baixo nível do template](#template-low-level-discovery-rule-filters).|
|lifetime|<|string|Período de tempo (usando segundos, [sufixo de tempo](/manual/appendix/suffixes#time-suffixes) ou [macro de usuário](/manual/config/macros/user_macros)), após o qual os recursos não descobertos serão excluídos.<br>Padrão: 7d.|
|lifetime_type|<|string|Cenário para excluir recursos LLD perdidos.<br>Valores possíveis: DELETE\_NEVER, DELETE\_IMMEDIATELY, DELETE\_AFTER.|
|enabled_lifetime|<|string|Período de tempo (usando segundos, [sufixo de tempo](/manual/appendix/suffixes#time-suffixes) ou [macro de usuário](/manual/config/macros/user_macros)), após o qual os recursos não descobertos serão desabilitados.|
|enabled_lifetime_type|<|string|Cenário para desabilitar recursos LLD perdidos.<br>Valores possíveis: DISABLE\_NEVER, DISABLE\_IMMEDIATELY, DISABLE\_AFTER.|
|item\_prototypes|<| |Elemento raiz para elementos de protótipo de item do template, que são os mesmos que para [itens do template](#template-items).|
|trigger\_prototypes|<| |Elemento raiz para elementos de protótipo de trigger do template, que são os mesmos que para [triggers de item do template](#template-item-triggers).|
|graph\_prototypes|<| |Elemento raiz para elementos de protótipo de gráfico do template, que são os mesmos que para [gráficos do host](/manual/xml_export_import/hosts#host-graphs).|
|host\_prototypes|<| |Elemento raiz para elementos de protótipo de host do template, que são os mesmos que para [hosts](/manual/xml_export_import/hosts#hosts).|
|master_item|<|string|(obrigatório para regras DEPENDENT) Elemento raiz para o item mestre da regra dependente.|
|lld\_macro\_paths|<| |Elemento raiz para caminhos de macro de regra de descoberta de baixo nível.|
|<|lld\_macro|string|(obrigatório) Nome da macro da regra de descoberta de baixo nível.|
|^|path|string|(obrigatório) Seletor para o valor, que será atribuído à macro correspondente.|
|preprocessing|<| |Elemento raiz para pré-processamento de valor da regra de descoberta de baixo nível.|
| |step| |Elemento raiz para elementos de etapa de pré-processamento de valor da regra de descoberta de baixo nível, que são os mesmos que para [etapas de pré-processamento de valor de item do template](#template-item-preprocessing-steps), exceto com menos valores possíveis. Veja também: [Objeto de pré-processamento de regra LLD](/manual/api/reference/discoveryrule/object#lld-rule-preprocessing).|
|overrides|<| |Elemento raiz para regras de sobrescrita de regra de descoberta de baixo nível.|
|<|name|string|(obrigatório) Nome único da sobrescrita.|
|^|step|string|(obrigatório) Número de ordem único da sobrescrita.|
|^|stop|string|Parar o processamento das próximas sobrescritas se corresponder.|
|^|filter| |Elemento raiz para elementos de filtro de regra de sobrescrita de regra de descoberta de baixo nível do template, que são os mesmos que para [filtros de regra de descoberta de baixo nível do template](#template-low-level-discovery-rule-filters).|
|^|operations| |Elemento raiz para [operações de sobrescrita de regra de descoberta de baixo nível do template](#template-low-level-discovery-rule-override-operations).|

::: noteclassic
Veja também: [Objeto de regra LLD](/manual/api/reference/discoveryrule/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/13cb0aa5-2fdd304e})

[comment]: # ({198effa4-1147e24b})
##### Filtros de regras de descoberta de baixo nível de template

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|evaltype|<|string|Substitui o método de avaliação da condição do filtro.<br>Valores possíveis:^[1](#footnotes)^ AND\_OR (0, padrão), AND (1), OR (2), FORMULA (3).|
|formula|<|string|Fórmula de cálculo personalizada para as condições do filtro.|
|conditions|<| |Elemento raiz para as condições do filtro.|
|<|macro|string|(obrigatório) O nome da macro de descoberta de baixo nível para realizar a verificação.|
|^|value|string|Valor para comparar.|
|^|operator|string|Operador de condição.<br>Valores possíveis:^[1](#footnotes)^ MATCHES\_REGEX (8, padrão), NOT\_MATCHES\_REGEX (9).|
|^|formulaid|string|(obrigatório) ID único arbitrário que é usado para referenciar uma condição da expressão personalizada. Só pode conter letras maiúsculas. O ID deve ser definido pelo usuário ao modificar as condições do filtro, mas será gerado novamente ao solicitá-las posteriormente.|

::: noteclassic
Veja também: [Objeto de filtro de regra LLD](/manual/api/reference/discoveryrule/object#lld-rule-filter) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/198effa4-1147e24b})

[comment]: # ({7eed19ff-18c53e3c})
##### Operações de substituição de regras de descoberta de baixo nível de template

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
|severity|<|string|Severidade do protótipo de trigger definida após a operação de substituição.|
|tags|<| |Elemento raiz para as tags definidas para o objeto após a operação de substituição.|
|<|tag|string|(obrigatório) Nome da tag.|
|^|value|string|Valor da tag.|
|templates|<| |Elemento raiz para os templates vinculados ao protótipo de host após a operação de substituição.|
| |name|string|(obrigatório) Nome do template.|
|inventory_mode|<|string|Modo de inventário do protótipo de host definido após a operação de substituição.|

::: noteclassic
Veja também: [Objeto de operação de substituição de regra LLD](/manual/api/reference/discoveryrule/object#lld-rule-override-operation) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/7eed19ff-18c53e3c})

[comment]: # ({ad2d6df7-fd8f09c1})
#### Template de cenários web

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|uuid|<|string|(obrigatório) Identificador exclusivo para este cenário web.|
|name|<|string|(obrigatório) Nome do cenário web.|
|delay|<|string|Frequência (usando segundos, [sufixo de tempo](/manual/appendix/suffixes#time-suffixes) ou [macro de usuário](/manual/config/macros/user_macros)) de execução do cenário web.<br>Padrão: 1m.|
|attempts|<|integer|O número de tentativas para executar as etapas do cenário web.<br>Valores possíveis:^[1](#footnotes)^ 1-10 (padrão: 1).|
|agent|<|string|Agent do cliente. O Zabbix irá simular o navegador selecionado.<br>Isto é útil quando um site retorna conteúdo diferente para navegadores diferentes.<br>Padrão: Zabbix.|
|http\_proxy|<|string|Proxy que será usado pelo cenário web fornecido como: `http://[username[:password]@]proxy.example.com[:port]`|
|variables|<| |Elemento raiz para variáveis de cenário web que podem ser usadas nas etapas do cenário.|
|<|name|string|(obrigatório) Nome da variável.|
|^|value|text|(obrigatório) Valor da variável.|
|headers|<| |Elemento raiz para cabeçalhos HTTP a serem enviados ao executar uma solicitação.<br>Os cabeçalhos devem ser listados usando a mesma sintaxe que apareceriam no protocolo HTTP.|
|<|name|string|(obrigatório) Nome do cabeçalho.|
|^|value|text|(obrigatório) Valor do cabeçalho.|
|status|<|string|Status do cenário web.<br>Valores possíveis:^[1](#footnotes)^ ENABLED (0, padrão), DISABLED (1).|
|authentication|<|string|Método de autenticação.<br>Valores possíveis:^[1](#footnotes)^ NONE (0, padrão), BASIC (1), NTLM (2), Kerberos (3) ou Digest (4).|
|http\_user|<|string|Nome de usuário usado para autenticação BASIC (HTTP), NTLM, Kerberos ou Digest.|
|http\_password|<|string|Senha usada para autenticação BASIC (HTTP), NTLM, Kerberos ou Digest.|
|verify\_peer|<|string|Verificar o certificado SSL do servidor web.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|verify\_host|<|string|Verificar se o campo *Common Name* ou o campo *Subject Alternate Name* do certificado do servidor web corresponde.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|ssl\_cert\_file|<|string|Nome do arquivo de certificado SSL usado para autenticação do cliente (deve estar no formato PEM).|
|ssl\_key\_file|<|string|Nome do arquivo de chave privada SSL usado para autenticação do cliente (deve estar no formato PEM).|
|ssl\_key\_password|<|string|Senha do arquivo de chave privada SSL.|
|steps|<| |(obrigatório) Elemento raiz para [etapas do cenário web do template](#template-web-scenario-steps).|
|tags|<| |Elemento raiz para tags de cenário web.|
|<|tag|string|(obrigatório) Nome da tag.|
|^|value|string|Valor da tag.|

::: noteclassic
Veja também: [Objeto de cenário web](/manual/api/reference/httptest/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/ad2d6df7-fd8f09c1})

[comment]: # ({5f667fc1-0dcf2b63})
##### Etapas do cenário web do template

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|name|<|string|(obrigatório) Nome da etapa do cenário web.|
|url|<|string|(obrigatório) URL para monitoramento.|
|query\_fields|<| |Elemento raiz para parâmetros de consulta (um array de campos HTTP a serem adicionados à URL ao executar uma solicitação).|
|<|name|string|(obrigatório) Nome do parâmetro de consulta.|
|^|value|string|Valor do parâmetro de consulta.|
|posts|<| |Elemento raiz para variáveis HTTP POST (uma string (dados brutos do post) ou um array de campos HTTP (dados do campo do formulário)).|
|<|name|string|(obrigatório) Nome do campo do post.|
|^|value|string|(obrigatório) Valor do campo do post.|
|variables|<| |Elemento raiz das variáveis (macros) no nível da etapa que devem ser aplicadas após esta etapa.<br>Se o valor da variável tiver o prefixo 'regex:', então seu valor será extraído dos dados retornados por esta etapa de acordo com o padrão de expressão regular que segue o prefixo 'regex:'|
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
Veja também: [Objeto de etapa do cenário web](/manual/api/reference/httptest/object#scenario-step) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/5f667fc1-0dcf2b63})

[comment]: # ({d872388a-51ede6fc})
#### Dashboards de template

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|uuid|<|string|(obrigatório) Identificador exclusivo para este dashboard.|
|name|<|string|(obrigatório) Nome do dashboard do template.|
|display period|<|integer|Período de exibição das páginas do dashboard.|
|auto\_start|<|string|Início automático da apresentação de slides.<br>Valores possíveis:^[1](#footnotes)^ NO (0), YES (1, padrão).|
|pages|<| |Elemento raiz para páginas do dashboard do template.|
|<|name|string|Nome da página.|
|^|display period|integer|Período de exibição da página.|
|^|sortorder|integer|Ordem de classificação da página.|
|widgets|<| |Elemento raiz para [widgets do dashboard do template](#template-dashboard-widgets).|

::: noteclassic
Veja também: [Objeto dashboard do template](/manual/api/reference/templatedashboard/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/d872388a-51ede6fc})

[comment]: # ({30097c1f-c1a97fff})
##### Widgets do dashboard de template

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|type|<|string|(obrigatório) Tipo de widget.|
|name|<|string|Nome do widget.|
|x|<|integer|Posição horizontal a partir do lado esquerdo do dashboard de template.<br>Valores possíveis:^[1](#footnotes)^ 0-71.|
|y|<|integer|Posição vertical a partir do topo do dashboard de template.<br>Valores possíveis:^[1](#footnotes)^ 0-63.|
|width|<|integer|Largura do widget.<br>Valores possíveis:^[1](#footnotes)^ 1-72.|
|height|<|integer|Altura do widget.<br>Valores possíveis:^[1](#footnotes)^ 1-64.|
|hide\_header|<|string|Ocultar o cabeçalho do widget.<br>Valores possíveis:^[1](#footnotes)^ NO (0, padrão), YES (1).|
|fields|<| |Elemento raiz para os campos do widget do dashboard de template.|
|<|type|string|(obrigatório) Tipo de campo do widget.<br>Valores possíveis:^[1](#footnotes)^ INTEGER (0), STRING (1), ITEM (4), ITEM\_PROTOTYPE (5), GRAPH (6), GRAPH\_PROTOTYPE (7), MAP (8), SERVICE (9), SLA (10), USER (11), ACTION (12), MEDIA_TYPE (13).|
|^|name|string|(obrigatório) Nome do campo do widget.|
|^|value|mixed|(obrigatório) Valor do campo do widget, dependendo do tipo de campo.|

::: noteclassic
Veja também: [Objeto widget do dashboard de template](/manual/api/reference/templatedashboard/object#template-dashboard-widget) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/30097c1f-c1a97fff})

[comment]: # ({6863a601-8e4db88d})
#### Mapas de valores de template

|Elemento|<|Tipo|Descrição|
|-|---|---|-----------------------|
|uuid|<|string|(obrigatório) Identificador exclusivo para este mapa de valores.|
|name|<|string|(obrigatório) Nome do mapa de valores.|
|mapping|<| |Elemento raiz para mapeamentos.|
|<|type|string|Tipo de correspondência do mapeamento.<br>Valores possíveis:^[1](#footnotes)^ EQUAL (0, padrão), GREATER_OR_EQUAL (2), LESS_OR_EQUAL (3), IN_RANGE (4), REGEXP (5), DEFAULT (6).|
|^|value|string|Valor original.|
|^|newvalue|string|(obrigatório) Valor para o qual o valor original é mapeado.|

::: noteclassic
Veja também: [Objeto de mapa de valores](/manual/api/reference/valuemap/object) (consulte a propriedade relevante com o nome correspondente).
:::

[comment]: # ({/6863a601-8e4db88d})

[comment]: # ({8a9ebde1-869bd76e})
## Notas de rodapé

^1^ Os valores inteiros da API entre parênteses, por exemplo, ENABLED (0), são mencionados apenas para referência.
Para obter mais informações, consulte a página do objeto da API vinculada na entrada da tabela ou no final de cada seção.

[comment]: # ({/8a9ebde1-869bd76e})

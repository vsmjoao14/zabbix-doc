[comment]: # aside: 1

[comment]: # ({b839f372-d8014f4f})
# Objeto settings

Os seguintes objetos estão diretamente relacionados à API `settings`.

[comment]: # ({/b839f372-d8014f4f})

[comment]: # ({6ba4780e-a08f9118})
### Configurações

O objeto de configurações possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|default\_lang|string|Idioma do sistema por padrão.<br><br>Padrão: `en_US`.|
|default\_timezone|string|Fuso horário do sistema por padrão.<br><br>Padrão: `system` - padrão do sistema.<br><br>Para a lista completa de fusos horários suportados, consulte a [documentação do PHP](https://www.php.net/manual/pt_BR/timezones.php).|
|default\_theme|string|Tema padrão.<br><br>Valores possíveis:<br>`blue-theme` - *(padrão)* Azul;<br>`dark-theme` - Escuro;<br>`hc-light` - Alto contraste claro;<br>`hc-dark` - Alto contraste escuro.|
|search\_limit|integer|Limite para resultados de pesquisa e filtro.<br><br>Padrão: 1000.|
|max\_overview\_table\_size|integer|Número máximo de colunas e linhas nos widgets de painel Visão geral de dados e Visão geral de triggers.<br><br>Padrão: 50.|
|max\_in\_table|integer|Quantidade máxima de elementos a serem exibidos dentro da célula da tabela.<br><br>Padrão: 50.|
|server\_check\_interval|integer|Exibir aviso se o Zabbix server estiver inativo.<br><br>Valores possíveis:<br>0 - Não exibir aviso;<br>10 - *(padrão)* Exibir aviso.|
|work\_period|string|Horário de trabalho.<br><br>Padrão: 1-5,09:00-18:00.|
|show\_technical\_errors|integer|Exibir erros técnicos (PHP/SQL) para usuários que não são Super administradores e para usuários que não fazem parte de grupos de usuários com modo de depuração ativado.<br><br>Valores possíveis:<br>0 - *(padrão)* Não exibir erros técnicos;<br>1 - Exibir erros técnicos.|
|history\_period|string|Período máximo para exibir dados históricos nos widgets de painel Últimos dados, Web e Visão geral de dados.<br>Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 24h.|
|period\_default|string|Período padrão do filtro de tempo.<br>Aceita segundos e unidade de tempo com sufixo, com suporte a mês e ano (30s, 1m, 2h, 1d, 1M, 1y).<br><br>Padrão: 1h.|
|max\_period|string|Período máximo para o filtro de tempo.<br>Aceita segundos e unidade de tempo com sufixo, com suporte a mês e ano (30s, 1m, 2h, 1d, 1M, 1y).<br><br>Padrão: 2y.|
|severity\_color\_0|string|Cor para o nível de severidade "Não classificado" como código hexadecimal.<br><br>Padrão: 97AAB3.|
|severity\_color\_1|string|Cor para o nível de severidade "Informação" como código hexadecimal.<br><br>Padrão: 7499FF.|
|severity\_color\_2|string|Cor para o nível de severidade "Aviso" como código hexadecimal.<br><br>Padrão: FFC859.|
|severity\_color\_3|string|Cor para o nível de severidade "Média" como código hexadecimal.<br><br>Padrão: FFA059.|
|severity\_color\_4|string|Cor para o nível de severidade "Alta" como código hexadecimal.<br><br>Padrão: E97659.|
|severity\_color\_5|string|Cor para o nível de severidade "Desastre" como código hexadecimal.<br><br>Padrão: E45959.|
|severity\_name\_0|string|Nome para o nível de severidade "Não classificado".<br><br>Padrão: Not classified.|
|severity\_name\_1|string|Nome para o nível de severidade "Informação".<br><br>Padrão: Information.|
|severity\_name\_2|string|Nome para o nível de severidade "Aviso".<br><br>Padrão: Warning.|
|severity\_name\_3|string|Nome para o nível de severidade "Média".<br><br>Padrão: Average.|
|severity\_name\_4|string|Nome para o nível de severidade "Alta".<br><br>Padrão: High.|
|severity\_name\_5|string|Nome para o nível de severidade "Desastre".<br><br>Padrão: Disaster.|
|custom\_color|integer|Usar cores personalizadas para status de eventos.<br><br>Valores possíveis:<br>0 - *(padrão)* Não usar cores personalizadas para status de eventos;<br>1 - Usar cores personalizadas para status de eventos.|
|ok\_period|string|Período de exibição de triggers OK.<br>Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 5m.|
|blink\_period|string|Período de piscar triggers na mudança de status.<br>Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 2m.|
|problem\_unack\_color|string|Cor para eventos PROBLEM não reconhecidos como código hexadecimal.<br><br>Padrão: CC0000.|
|problem\_ack\_color|string|Cor para eventos PROBLEM reconhecidos como código hexadecimal.<br><br>Padrão: CC0000.|
|ok\_unack\_color|string|Cor para eventos RESOLVED não reconhecidos como código hexadecimal.<br><br>Padrão: 009900.|
|ok\_ack\_color|string|Cor para eventos RESOLVED reconhecidos como código hexadecimal.<br><br>Padrão: 009900.|
|problem\_unack\_style|integer|Piscar para eventos PROBLEM não reconhecidos.<br><br>Valores possíveis:<br>0 - Não exibir piscando;<br>1 - *(padrão)* Exibir piscando.|
|problem\_ack\_style|integer|Piscar para eventos PROBLEM reconhecidos.<br><br>Valores possíveis:<br>0 - Não exibir piscando;<br>1 - *(padrão)* Exibir piscando.|
|ok\_unack\_style|integer|Piscar para eventos RESOLVED não reconhecidos.<br><br>Valores possíveis:<br>0 - Não exibir piscando;<br>1 - *(padrão)* Exibir piscando.|
|ok\_ack\_style|integer|Piscar para eventos RESOLVED reconhecidos.<br><br>Valores possíveis:<br>0 - Não exibir piscando;<br>1 - *(padrão)* Exibir piscando.|
|url|string|URL do frontend.|
|discovery\_groupid|ID|ID do grupo de hosts ao qual os hosts descobertos serão automaticamente atribuídos.|
|default\_inventory\_mode|integer|Modo de inventário de host padrão.<br><br>Valores possíveis:<br>-1 - *(padrão)* Desabilitado;<br>0 - Manual;<br>1 - Automático.|
|alert\_usrgrpid|ID|ID do grupo de usuários para o qual será enviada a mensagem de alarme de banco de dados inativo.<br><br>Se definido como "0", a mensagem de alarme não será enviada.|
|snmptrap\_logging|integer|Registrar traps SNMP não correspondentes.<br><br>Valores possíveis:<br>0 - Não registrar traps SNMP não correspondentes;<br>1 - *(padrão)* Registrar traps SNMP não correspondentes.|
|login\_attempts|integer|Número de tentativas de login com falha após as quais o formulário de login será bloqueado.<br><br>Padrão: 5.|
|login\_block|string|Intervalo de tempo durante o qual o formulário de login será bloqueado se o número de tentativas de login com falha exceder o definido no campo login\_attempts.<br>Aceita segundos e unidade de tempo com sufixo.<br><br>Padrão: 30s.|
|validate\_uri\_schemes|integer|Validar esquemas de URI.<br><br>Valores possíveis:<br>0 - Não validar;<br>1 - *(padrão)* Validar.|
|uri\_valid\_schemes|string|Esquemas de URI válidos.<br><br>Padrão: http,https,ftp,file,mailto,tel,ssh.|
|x\_frame\_options|string|Cabeçalho HTTP X-Frame-Options.<br><br>Padrão: SAMEORIGIN.|
|iframe\_sandboxing\_enabled|integer|Usar sandboxing em iframe.<br><br>Valores possíveis:<br>0 - Não usar;<br>1 - *(padrão)* Usar.|
|iframe\_sandboxing\_exceptions|string|Exceções de sandboxing para iframe.|
|connect\_timeout|string|Tempo limite de conexão com o Zabbix server.<br><br>Faixa de valores possíveis: 1-30s.<br><br>Padrão: 3s.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|socket\_timeout|string|Tempo limite de rede padrão.<br><br>Faixa de valores possíveis: 1-300s.<br><br>Padrão: 3s.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|media\_type\_test\_timeout|string|Tempo limite de rede para teste de tipo de mídia.<br><br>Faixa de valores possíveis: 1-300s.<br><br>Padrão: 65s.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|item\_test\_timeout|string|Tempo limite de rede para testes de item.<br><br>Faixa de valores possíveis: 1-600s.<br><br>Padrão: 60s.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|script\_timeout|string|Tempo limite de rede para execução de script.<br><br>Faixa de valores possíveis: 1-300s.<br><br>Padrão: 60s.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|report\_test\_timeout|string|Tempo limite de rede para teste de relatório agendado.<br><br>Faixa de valores possíveis: 1-300s.<br><br>Padrão: 60s.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|auditlog\_enabled|integer|Se o registro de auditoria está habilitado.<br><br>Valores possíveis:<br>0 - Desabilitar;<br>1 - *(padrão)* Habilitar.|
|auditlog\_mode|integer|Se o registro de auditoria de descoberta de baixo nível, descoberta de rede e atividades de autorregistro realizadas pelo server (usuário do sistema) está habilitado.<br><br>Valores possíveis:<br>0 - Desabilitar;<br>1 - *(padrão)* Habilitar.|
|ha\_failover\_delay|string|Atraso de failover em segundos.<br><br>Padrão: 1m.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|geomaps\_tile\_provider|string|Provedor de tiles para geomapas.<br><br>Valores possíveis:<br>`OpenStreetMap.Mapnik` - *(padrão)* OpenStreetMap Mapnik;<br>`OpenTopoMap` - OpenTopoMap;<br>`Stamen.TonerLite` - Stamen Toner Lite;<br>`Stamen.Terrain` - Stamen Terrain;<br>`USGS.USTopo` - USGS US Topo;<br>`USGS.USImagery` - USGS US Imagery.<br><br>Suporta string vazia para especificar valores personalizados de `geomaps_tile_url`, `geomaps_max_zoom` e `geomaps_attribution`.|
|geomaps\_tile\_url|string|URL do tile do geomapa.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `geomaps_tile_provider` estiver definido como string vazia|
|geomaps\_max\_zoom|integer|Nível máximo de zoom do geomapa.<br><br>Valores possíveis: 0-30.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `geomaps_tile_provider` estiver definido como string vazia|
|geomaps\_attribution|string|Texto de atribuição do geomapa.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `geomaps_tile_provider` estiver definido como string vazia|
|vault\_provider|integer|Provedor de Vault.<br><br>Valores possíveis:<br>0 - *(padrão)* HashiCorp Vault;<br>1 - CyberArk Vault.|
|timeout\_zabbix\_agent|string|Não gastar mais do que `timeout_*` segundos no processamento.<br>Aceita segundos ou unidade de tempo com sufixo (ex.: 30s, 1m). Também aceita macros de usuário.<br><br>Faixa de valores possíveis: 1-600s.<br><br>Padrão: 3s.<br>Padrão para `timeout_browser`: 60s.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|timeout\_simple\_check|^|^|
|timeout\_snmp\_agent|^|^|
|timeout\_external\_check|^|^|
|timeout\_db\_monitor|^|^|
|timeout\_http\_agent|^|^|
|timeout\_ssh\_agent|^|^|
|timeout\_telnet\_agent|^|^|
|timeout\_script|^|^|
|timeout\_browser|^|^|

[comment]: # ({/6ba4780e-a08f9118})

[comment]: # ({82e9563a-5c4b1cd4})
# 10 Plugin Oracle

[comment]: # ({/82e9563a-5c4b1cd4})

[comment]: # ({be1d37f5-e123c786})
#### Visão geral

Esta seção lista os parâmetros suportados no arquivo de configuração do plugin Oracle Zabbix agent 2 (oracle.conf).

Observe que:

- Os valores padrão refletem os padrões do processo, não os valores nos arquivos de configuração fornecidos;
- O Zabbix suporta arquivos de configuração apenas na codificação UTF-8 sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark);
- Comentários iniciados com "\#" são suportados apenas no início da linha.

[comment]: # ({/be1d37f5-e123c786})

[comment]: # ({bda5b8e1-a8434132})
#### Parâmetros

|Parâmetro|Obrigatório|Intervalo|Padrão|Descrição|
|--|--|--|--|----------|
|Plugins.Oracle.CallTimeout|não|1-30|timeout global|O tempo máximo de espera em segundos para que uma solicitação seja concluída.|
|Plugins.Oracle.ConnectTimeout|não|1-30|timeout global|O tempo máximo de espera em segundos para que uma conexão seja estabelecida.|
|Plugins.Oracle.CustomQueriesPath|não| | |Caminho completo de um diretório contendo arquivos .sql com consultas personalizadas.<br>Desabilitado por padrão.<br>Exemplo: `/etc/zabbix/oracle/sql`|
|Plugins.Oracle.Default.Password|não| | |Senha padrão para conexão com o Oracle; usada se nenhum valor for especificado em uma chave de item ou sessão nomeada.|
|Plugins.Oracle.Default.Service|não| | |Nome do serviço padrão para conexão com o Oracle (SID não é suportado); usado se nenhum valor for especificado em uma chave de item ou sessão nomeada.|
|Plugins.Oracle.Default.Uri|não| |tcp://localhost:1521|URI padrão para conexão com o Oracle; usada se nenhum valor for especificado em uma chave de item ou sessão nomeada.<br><br>Não deve incluir credenciais embutidas (serão ignoradas).<br>Deve corresponder ao formato de URI.<br>Apenas o esquema `tcp` é suportado; um esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=1521).<br>Desde o **Zabbix 7.0.19** também é possível especificar a chave TNS ou o valor TNS como a string de conexão. O valor TNS deve ser composto sem espaços em branco.<br>Exemplos: `tcp://127.0.0.1:1521`<br>`localhost`<br>`zbx_tns_example` (chave TNS)<br>`(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=localhost)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=xe)))` (valor TNS)|
|Plugins.Oracle.Default.User|não| | |Nome de usuário padrão para conexão com o Oracle; usado se nenhum valor for especificado em uma chave de item ou sessão nomeada.|
|Plugins.Oracle.KeepAlive|não|60-900|300|O tempo máximo de espera (em segundos) antes que conexões de plugin não utilizadas sejam fechadas.|
|Plugins.Oracle.ResolveTNS|não|true / false|false|A opção especifica como interpretar a string de conexão (ConnString) na chave de métrica 'commonParams' para conectar ao servidor Oracle.<br>Se estiver definida como false, o esquema e a porta padrão serão adicionados à ConnString (se ausentes). Se a opção estiver definida como true, o esquema e a porta padrão serão omitidos (a menos que explicitamente especificados na ConnString), e a ConnString será passada para o cliente Oracle como está. Se o cliente Oracle encontrar a ConnString no arquivo tnsnames.ora, a descrição da conexão encontrada será usada para conectar ao servidor Oracle.<br>Este parâmetro é suportado desde o Zabbix 7.0.19.|
|Plugins.Oracle.Sessions.<SessionName>.Password|não| | |Senha da sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso em chaves de item.|
|Plugins.Oracle.Sessions.<SessionName>.Service|não| | |Nome do serviço da sessão nomeada a ser usado para conexão (SID não é suportado).<br>**<SessionName>** - define o nome de uma sessão para uso em chaves de item.|
|Plugins.Oracle.Sessions.<SessionName>.Uri|não| | |String de conexão da sessão nomeada para o Oracle.<br>**<SessionName>** - define o nome de uma sessão para uso em chaves de item.<br><br>Não deve incluir credenciais embutidas (serão ignoradas).<br>Deve corresponder ao formato de URI.<br>Apenas o esquema `tcp` é suportado; um esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=1521).<br>Desde o **Zabbix 7.0.19** também é possível especificar a chave TNS ou o valor TNS como a string de conexão. O valor TNS deve ser composto sem espaços em branco.<br>Exemplos: `tcp://127.0.0.1:1521`<br>`localhost`<br>`zbx_tns_example` (chave TNS)<br>`(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=localhost)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=xe)))` (valor TNS)|
|Plugins.Oracle.Sessions.<SessionName>.User|não| | |Nome de usuário da sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso em chaves de item.|

Veja também:

-   Descrição dos parâmetros gerais de configuração do Zabbix agent 2:
    [Zabbix agent 2 (UNIX)](/manual/appendix/config/zabbix_agent2) /
    [Zabbix agent 2
    (Windows)](/manual/appendix/config/zabbix_agent2_win)
-   Instruções para configurar [plugins](/manual/extensions/plugins)

[comment]: # ({/bda5b8e1-a8434132})

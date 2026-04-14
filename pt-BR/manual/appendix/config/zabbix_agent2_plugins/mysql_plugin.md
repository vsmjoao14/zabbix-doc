[comment]: # ({b33e61aa-f957ad95})
# 9 Plugin MySQL

[comment]: # ({/b33e61aa-f957ad95})

[comment]: # ({7e8aa5c3-7e8aa5c3})
#### Visão geral

Esta seção lista os parâmetros suportados no arquivo de configuração
do MySQL para o Zabbix Agent 2 (mysql.conf). Note que:

-   Os valores padrão refletem os padrões do processo, não os valores
    nos arquivos de configuração transportados;
-   O Zabbix suporta apenas arquivos de configuração codificados em UTF-8
    sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark);
-   Comentários começando com "\#" são suportados apenas no início da linha.

[comment]: # ({/7e8aa5c3-7e8aa5c3})

[comment]: # ({72a2c5d0-b9c98913})
#### Parâmetros

|Parâmetro|Obrigatório|Intervalo|Padrão|Descrição|
|--|--|--|--|----------|
|Plugins.Mysql.CallTimeout|não|1-30|timeout global|Tempo máximo em segundos para aguardar a conclusão de uma solicitação.|
|Plugins.Mysql.CustomQueriesPath|não| |vazio|Caminho completo para o diretório usado para armazenar consultas personalizadas.|
|Plugins.Mysql.Default.Password|não| | |Senha padrão para conectar ao MySQL; usada se nenhum valor for especificado na chave do item ou na sessão nomeada.|
|Plugins.Mysql.Default.TLSCAFile|não<br>(sim, se Plugins.Mysql.Default.TLSConnect estiver definido como *verify_ca* ou *verify_full*)| | |Caminho completo para um arquivo contendo os certificados da(s) CA(s) de nível superior para verificação do certificado do par para comunicações criptografadas entre o Zabbix agent 2 e os bancos de dados monitorados; usado se nenhum valor for especificado em uma sessão nomeada.|
|Plugins.Mysql.Default.TLSCertFile|não<br>(sim, se Plugins.Mysql.Default.TLSConnect estiver definido como *verify_ca* ou *verify_full*)| | |Caminho completo para um arquivo contendo o certificado do agent ou cadeia de certificados para comunicações criptografadas entre o Zabbix agent 2 e os bancos de dados monitorados; usado se nenhum valor for especificado em uma sessão nomeada.|
|Plugins.Mysql.Default.TLSConnect|não| | |Tipo de criptografia para comunicações entre o Zabbix agent 2 e os bancos de dados monitorados; usado se nenhum valor for especificado em uma sessão nomeada.<br><br>Valores suportados:<br>*required* - requer conexão TLS;<br>*verify\_ca* - verifica certificados;<br>*verify\_full* - verifica certificados e endereço IP.|
|Plugins.Mysql.Default.TLSKeyFile|não<br>(sim, se Plugins.Mysql.Default.TLSConnect estiver definido como *verify_ca* ou *verify_full*)| | |Caminho completo para um arquivo contendo a chave privada do banco de dados para comunicações criptografadas entre o Zabbix agent 2 e os bancos de dados monitorados; usado se nenhum valor for especificado em uma sessão nomeada.|
|Plugins.Mysql.Default.Uri|não| |tcp://localhost:3306|URI padrão para conectar ao MySQL; usado se nenhum valor for especificado na chave do item ou na sessão nomeada.<br><br>Não deve incluir credenciais incorporadas (serão ignoradas).<br>Deve corresponder ao formato URI.<br>Esquemas suportados: `tcp`, `unix`; um esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=3306).<br>Exemplos: `tcp://localhost:3306`<br>`localhost`<br>`unix:/var/run/mysql.sock`|
|Plugins.Mysql.Default.User|não| | |Nome de usuário padrão para conectar ao MySQL; usado se nenhum valor for especificado na chave do item ou na sessão nomeada.|
|Plugins.Mysql.KeepAlive|não|60-900|300|Tempo máximo de espera (em segundos) antes que conexões de plugin não utilizadas sejam fechadas.|
|Plugins.Mysql.Sessions.<SessionName>.Password|não| | |Senha da sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.Mysql.Sessions.<SessionName>.TLSCAFile|não<br>(sim, se Plugins.Mysql.Sessions.<SessionName>.TLSConnect estiver definido como *verify_ca* ou *verify_full*)| | |Caminho completo para um arquivo contendo os certificados da(s) CA(s) de nível superior para verificação do certificado do par, usado para comunicações criptografadas entre o Zabbix agent 2 e os bancos de dados monitorados.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.Mysql.Sessions.<SessionName>.TLSCertFile|sim, se Plugins.Mysql.Sessions.<SessionName>.TLSKeyFile for especificado| | |Caminho completo para um arquivo contendo o certificado do agent ou cadeia de certificados, usado para comunicações criptografadas entre o Zabbix agent 2 e os bancos de dados monitorados.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.Mysql.Sessions.<SessionName>.TLSConnect|não| | |Tipo de criptografia para comunicações entre o Zabbix agent 2 e os bancos de dados monitorados.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.<br><br>Valores suportados:<br>*required* - requer conexão TLS;<br>*verify\_ca* - verifica certificados;<br>*verify\_full* - verifica certificados e endereço IP.|
|Plugins.Mysql.Sessions.<SessionName>.TLSKeyFile|sim, se Plugins.Mysql.Sessions.<SessionName>.TLSCertFile for especificado| | |Caminho completo para um arquivo contendo a chave privada do banco de dados usada para comunicações criptografadas entre o Zabbix agent 2 e os bancos de dados monitorados.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.Mysql.Sessions.<SessionName>.Uri|não| | |String de conexão de uma sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.<br><br>Não deve incluir credenciais incorporadas (serão ignoradas).<br>Deve corresponder ao formato URI.<br>Esquemas suportados: `tcp`, `unix`; um esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=3306).<br>Exemplos: `tcp://localhost:3306`<br>`localhost`<br>`unix:/var/run/mysql.sock`|
|Plugins.Mysql.Sessions.<SessionName>.User|não| | |Nome de usuário da sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.Mysql.Timeout|não|1-30|timeout global|Tempo máximo em segundos para aguardar o estabelecimento de uma conexão.|

Veja também:

-   Descrição dos parâmetros gerais de configuração do Zabbix agent 2:
    [Zabbix agent 2 (UNIX)](/manual/appendix/config/zabbix_agent2) /
    [Zabbix agent 2
    (Windows)](/manual/appendix/config/zabbix_agent2_win)
-   Instruções para configurar [plugins](/manual/extensions/plugins)

[comment]: # ({/72a2c5d0-b9c98913})

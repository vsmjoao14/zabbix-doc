[comment]: # ({3811eac3-88671f5d})
# 4 Plugin Memcached

[comment]: # ({/3811eac3-88671f5d})

[comment]: # ({2abeb49a-2abeb49a})
#### Overview

Esta seção lista os parâmetros suportados no arquivo de configuração
do Memcached para o Zabbix Agent 2 (memcached.conf). Note que:

-   Os valores padrão refletem os padrões do processo, não os valores
    nos arquivos de configuração transportados;
-   O Zabbix suporta apenas arquivos de configuração codificados em UTF-8
    sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark);
-   Comentários começando com "\#" são suportados apenas no início da linha.

[comment]: # ({/2abeb49a-2abeb49a})

[comment]: # ({da498a8b-63c43789})
#### Parâmetros

|Parâmetro|Obrigatório|Intervalo|Padrão|Descrição|
|--|--|--|--|----------|
|Plugins.Memcached.Default.Password|não| | |Senha padrão para conectar ao Memcached; usada se nenhum valor for especificado na chave do item ou na sessão nomeada.|
|Plugins.Memcached.Default.Uri|não| |tcp://localhost:11211|URI padrão para conectar ao Memcached; usada se nenhum valor for especificado na chave do item ou na sessão nomeada. <br><br>Não deve incluir credenciais embutidas (serão ignoradas).<br>Deve corresponder ao formato de URI.<br>Esquemas suportados: `tcp`, `unix`; um esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=11211).<br>Exemplos: `tcp://localhost:11211`<br>`localhost`<br>`unix:/var/run/memcached.sock`|
|Plugins.Memcached.Default.User|não| | |Nome de usuário padrão para conectar ao Memcached; usado se nenhum valor for especificado na chave do item ou na sessão nomeada.|
|Plugins.Memcached.KeepAlive|não|60-900|300|Tempo máximo de espera (em segundos) antes que conexões de plugin não utilizadas sejam fechadas.|
|Plugins.Memcached.Sessions.<SessionName>.Password|não| | |Senha da sessão nomeada.<br>**<SessionName>** - defina o nome da sessão para usar nas chaves dos itens.|
|Plugins.Memcached.Sessions.<SessionName>.Uri|não| | |String de conexão da sessão nomeada.<br>**<SessionName>** - defina o nome da sessão para usar nas chaves dos itens.<br><br>Não deve incluir credenciais embutidas (serão ignoradas).<br>Deve corresponder ao formato de URI.<br>Esquemas suportados: `tcp`, `unix`; um esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=11211).<br>Exemplos: `tcp://localhost:11211`<br>`localhost`<br>`unix:/var/run/memcached.sock`|
|Plugins.Memcached.Sessions.<SessionName>.User|não| | |Nome de usuário da sessão nomeada.<br>**<SessionName>** - defina o nome da sessão para usar nas chaves dos itens.|
|Plugins.Memcached.Timeout|não|1-30|timeout global|Tempo limite de execução da requisição (a duração, em segundos, para aguardar a conclusão de uma requisição antes de encerrá-la).|

Veja também:

-   Descrição dos parâmetros gerais de configuração do Zabbix agent 2:
    [Zabbix agent 2 (UNIX)](/manual/appendix/config/zabbix_agent2) /
    [Zabbix agent 2
    (Windows)](/manual/appendix/config/zabbix_agent2_win)
-   Instruções para configurar [plugins](/manual/extensions/plugins)

[comment]: # ({/da498a8b-63c43789})

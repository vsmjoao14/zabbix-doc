[comment]: # ({7549d0ca-7549d0ca})
# 1 Plugin Ceph

[comment]: # ({/7549d0ca-7549d0ca})

[comment]: # ({e123c786-e123c786})
#### Visão geral

Esta seção lista os parâmetros suportados no arquivo de configuração do
plugin Ceph do Zabbix agent 2 (ceph.conf). Note que:

-   Os valores padrão refletem os padrões do processo, não os valores nos
    arquivos de configuração transportados;
-   O Zabbix suporta apenas arquivos de configuração codificados em UTF-8
    sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark);
-   Comentários começando com "\#" são suportados apenas no início da linha.

[comment]: # ({/e123c786-e123c786})

[comment]: # ({58a2e06d-30c690c4})
#### Parâmetros

|Parâmetro|Obrigatório|Intervalo|Padrão|Descrição|
|--|--|--|--|----------|
|Plugins.Ceph.Default.ApiKey|não| | |Chave de API padrão para conexão com o Ceph; usada se nenhum valor for especificado em uma chave de item ou sessão nomeada.|
|Plugins.Ceph.Default.User|não| | |Nome de usuário padrão para conexão com o Ceph; usado se nenhum valor for especificado em uma chave de item ou sessão nomeada.|
|Plugins.Ceph.Default.Uri|não| |https://localhost:8003 |URI padrão para conexão com o Ceph; usada se nenhum valor for especificado em uma chave de item ou sessão nomeada. <br><br>Não deve incluir credenciais embutidas (serão ignoradas).<br>Deve corresponder ao formato de URI.<br>Apenas o esquema `https` é suportado; um esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=8003).<br>Exemplos: `https://127.0.0.1:8003`<br>`localhost`|
|Plugins.Ceph.InsecureSkipVerify|não|false / true|false|Determina se um cliente http deve verificar a cadeia de certificados do servidor e o nome do host.<br>Se *true*, o TLS aceita qualquer certificado apresentado pelo servidor e qualquer nome de host nesse certificado. Neste modo, o TLS é suscetível a ataques man-in-the-middle (deve ser usado apenas para testes).|
|Plugins.Ceph.KeepAlive|não|60-900|300|O tempo máximo de espera (em segundos) antes que conexões de plugin não utilizadas sejam fechadas.|
|Plugins.Ceph.Sessions.<SessionName>.ApiKey|não| | |Chave de API da sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso em chaves de item.|
|Plugins.Ceph.Sessions.<SessionName>.User|não| | |Nome de usuário da sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso em chaves de item.|
|Plugins.Ceph.Sessions.<SessionName>.Uri|não| | |String de conexão de uma sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso em chaves de item.<br><br>Não deve incluir credenciais embutidas (serão ignoradas).<br>Deve corresponder ao formato de URI.<br>Apenas o esquema `https` é suportado; um esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=8003).<br>Exemplos: `https://127.0.0.1:8003`<br>`localhost`|
|Plugins.Ceph.Timeout|não|1-30|timeout global|Timeout de execução da requisição (a duração, em segundos, para aguardar a conclusão de uma requisição antes de encerrá-la).|

Veja também:

-   Descrição dos parâmetros gerais de configuração do Zabbix agent 2:
    [Zabbix agent 2 (UNIX)](/manual/appendix/config/zabbix_agent2) /
    [Zabbix agent 2
    (Windows)](/manual/appendix/config/zabbix_agent2_win)
-   Instruções para configurar [plugins](/manual/extensions/plugins)

[comment]: # ({/58a2e06d-30c690c4})

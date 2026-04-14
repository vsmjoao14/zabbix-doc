[comment]: # ({df291f06-fd969ff7})
# 12 Plugin Redis

[comment]: # ({/df291f06-fd969ff7})

[comment]: # ({1851e0e4-2519af2c})
#### Visão geral

Esta seção lista os parâmetros suportados no arquivo de configuração do plugin Redis Zabbix agent 2 (redis.conf).

Observe que:

-   Os valores padrão refletem os padrões do processo, não os valores nos arquivos de configuração fornecidos.
-   O Zabbix suporta arquivos de configuração apenas na codificação UTF-8 sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark).
-   Comentários iniciados com "\#" são suportados apenas no início da linha.

[comment]: # ({/1851e0e4-2519af2c})

[comment]: # ({d8e618df-2a4e55b0})
#### Parâmetros

|Parâmetro|Obrigatório|Intervalo|Padrão|Descrição|
|--|--|--|--|----------|
|Plugins.Redis.Default.Password|não| | |Senha padrão para conexão com o Redis; usada se nenhum valor for especificado na chave do item ou na sessão nomeada.|
|Plugins.Redis.Default.TLSConnect|não| | |Requisito de verificação TLS do cliente (Zabbix agent 2).<br><br>Valores suportados:<br>`required` - criptografado, não verificado (apenas para testes)<br>`verify_ca` - criptografado, certificado do servidor<br>`verify_full` - criptografado, certificado do servidor e nome do servidor verificado com SAN<br>Um valor vazio ou não definido é tratado como sem tls.|
|Plugins.Redis.Default.TLSCAFile|não| | |Caminho completo padrão de um arquivo contendo os certificados da(s) CA(s) de nível superior.|
|Plugins.Redis.Default.TLSCertFile|não| | |Caminho completo padrão de um arquivo contendo o certificado do agent.|
|Plugins.Redis.Default.TLSKeyFile|não| | |Caminho completo padrão de um arquivo contendo a chave privada do agent.|
|Plugins.Redis.Default.Uri|não| |tcp://localhost:6379|URI padrão para conexão com o Redis; usada se nenhum valor for especificado na chave do item ou na sessão nomeada.<br><br>Não deve incluir credenciais incorporadas (serão ignoradas).<br>Deve corresponder ao formato URI.<br>Esquemas suportados: `tcp`, `unix`; um esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=6379).<br>Exemplos: `tcp://localhost:6379`<br>`localhost`<br>`unix:/var/run/redis.sock`|
|Plugins.Redis.Default.User|não| |default|Usuário padrão para enviar ao servidor Redis protegido; usado se nenhum valor for especificado na chave do item ou na sessão nomeada.|
|Plugins.Redis.KeepAlive|não|60-900|300|Tempo máximo de espera (em segundos) antes que conexões de plugin não utilizadas sejam fechadas.|
|Plugins.Redis.Sessions.<SessionName>.Password|não| | |Senha da sessão nomeada.<br>**<SessionName>** - defina o nome da sessão a ser usado nas chaves dos itens.|
|Plugins.Redis.Sessions.<SessionName>.TLSConnect|não| | |Requisito de verificação TLS do cliente (Zabbix agent 2).<br>**<SessionName>** - defina o nome da sessão a ser usado nas chaves dos itens.<br><br>Valores suportados:<br>`required` - criptografado, não verificado (apenas para testes)<br>`verify_ca` - criptografado, certificado do servidor<br>`verify_full` - criptografado, certificado do servidor e nome do servidor verificado com SAN<br>Um valor vazio ou não definido é tratado como sem tls.|
|Plugins.Redis.Sessions.<SessionName>.TLSCAFile|não<br>(sim, se TLSConnect for `verify_ca` ou `verify_full`)| | |Caminho completo de um arquivo contendo os certificados da(s) CA(s) de nível superior para verificação do certificado do servidor Redis.<br>**<SessionName>** - defina o nome da sessão a ser usado nas chaves dos itens.|
|Plugins.Redis.Sessions.<SessionName>.TLSCertFile|não| | |Caminho completo de um arquivo contendo o certificado do agent para autenticação do cliente.<br>**<SessionName>** - defina o nome da sessão a ser usado nas chaves dos itens.|
|Plugins.Redis.Sessions.<SessionName>.TLSKeyFile|não| | |Caminho completo de um arquivo contendo a chave privada do agent para autenticação do cliente.<br>**<SessionName>** - defina o nome da sessão a ser usado nas chaves dos itens.|
|Plugins.Redis.Sessions.<SessionName>.Uri|não| |localhost:6379|String de conexão de uma sessão nomeada.<br>**<SessionName>** - defina o nome da sessão a ser usado nas chaves dos itens.<br><br>Não deve incluir credenciais incorporadas (serão ignoradas).<br>Deve corresponder ao formato URI.<br>Esquemas suportados: `tcp`, `unix`; um esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=6379).<br>Exemplos: `tcp://localhost:6379`<br>`localhost`<br>`unix:/var/run/redis.sock`|
|Plugins.Redis.Sessions.<SessionName>.User|não| |default|Usuário para enviar ao servidor Redis protegido.<br>**<SessionName>** - defina o nome da sessão a ser usado nas chaves dos itens.<br>Suportado desde a versão 7.0.10.|
|Plugins.Redis.Timeout|não|1-30|timeout global|Tempo limite de execução da solicitação (a duração, em segundos, para aguardar a conclusão de uma solicitação antes de encerrá-la).|

Veja também:

-   Descrição dos parâmetros gerais de configuração do Zabbix agent 2: [Zabbix agent 2 (UNIX)](/manual/appendix/config/zabbix_agent2) / [Zabbix agent 2 (Windows)](/manual/appendix/config/zabbix_agent2_win)
-   Instruções para configurar [plugins](/manual/extensions/plugins)

[comment]: # ({/d8e618df-2a4e55b0})

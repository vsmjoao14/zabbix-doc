[comment]: # ({65195f5c-f68118e5})
# 6 Plugin do MongoDB

[comment]: # ({/65195f5c-f68118e5})

[comment]: # ({1eedbbc8-a831e9b6})
#### Visão geral

Esta seção lista os parâmetros suportados no arquivo de configuração do plugin MongoDB Zabbix agent 2 (mongo.conf).

O plugin MongoDB é um plugin carregável e está disponível e totalmente descrito no [repositório do plugin MongoDB](https://git.zabbix.com/projects/AP/repos/mongodb/browse).

Observe que:

-   Os valores padrão refletem os padrões do processo, não os valores nos arquivos de configuração fornecidos.
-   O Zabbix suporta arquivos de configuração apenas na codificação UTF-8 sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark).
-   Comentários iniciados com "\#" são suportados apenas no início da linha.

[comment]: # ({/1eedbbc8-a831e9b6})

[comment]: # ({500a1356-eaba6cbf})
#### Options

|Parameter|Description|
|---------|-----------|
|-V --version|Print the plugin version and license information.|
|-h --help|Print help information (shorthand).|

[comment]: # ({/500a1356-eaba6cbf})

[comment]: # ({1cb3c732-83498ede})
#### Parâmetros

|Parâmetro|Obrigatório|Intervalo|Padrão|Descrição|
|--|--|--|--|----------|
|Plugins.MongoDB.Default.Password|não| | |Senha padrão para conexão com o MongoDB; usada se nenhum valor for especificado na chave do item ou na sessão nomeada.|
|Plugins.MongoDB.Default.Uri|não| | |URI padrão para conexão com o MongoDB; usada se nenhum valor for especificado na chave do item ou na sessão nomeada. <br><br>Não deve incluir credenciais embutidas (serão ignoradas).<br>Deve corresponder ao formato URI.<br>Apenas o esquema `tcp` é suportado; o esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=27017).<br>Exemplos: `tcp://127.0.0.1:27017`, `tcp:localhost`, `localhost`|
|Plugins.MongoDB.Default.User|não| | |Nome de usuário padrão para conexão com o MongoDB; usado se nenhum valor for especificado na chave do item ou na sessão nomeada.|
|Plugins.MongoDB.KeepAlive|não|60-900|300|Tempo máximo de espera (em segundos) antes que conexões de plugin não utilizadas sejam fechadas.|
|Plugins.MongoDB.Sessions.<SessionName>.Password|não| | |Senha da sessão nomeada.<br>**<SessionName>** - defina o nome da sessão para uso nas chaves dos itens.|
|Plugins.MongoDB.Sessions.<SessionName>.TLSCAFile|não <br>(sim, se Plugins.MongoDB.Sessions.<SessionName>.TLSConnect estiver definido como um dos valores: verify_ca, verify_full)| | |Caminho completo para um arquivo contendo os certificados da(s) CA(s) de nível superior para verificação do certificado do peer, usado para comunicações criptografadas entre o Zabbix agent 2 e os bancos de dados monitorados.<br>**<SessionName>** - defina o nome da sessão para uso nas chaves dos itens. |
|Plugins.MongoDB.Sessions.<SessionName>.TLSCertFile|sim, se Plugins.MongoDB.Sessions.<SessionName>.TLSKeyFile for especificado| | |Caminho completo para um arquivo contendo o certificado do agent ou cadeia de certificados, usado para comunicações criptografadas entre o Zabbix agent 2 e os bancos de dados monitorados.<br>**<SessionName>** - defina o nome da sessão para uso nas chaves dos itens. |
|Plugins.MongoDB.Sessions.<SessionName>.TLSConnect|não | | |Tipo de criptografia para comunicações entre o Zabbix agent 2 e os bancos de dados monitorados.<br>**<SessionName>** - defina o nome da sessão para uso nas chaves dos itens.<br><br>Valores suportados:<br>*required* - requer conexão TLS;<br>*verify\_ca* - verifica certificados;<br>*verify\_full* - verifica certificados e endereço IP. <br><br> Suportado desde a versão 1.2.1 do plugin|
|Plugins.MongoDB.Sessions.<SessionName>.TLSKeyFile|sim, se Plugins.MongoDB.Sessions.<SessionName>.TLSCertFile for especificado| | |Caminho completo para um arquivo contendo a chave privada do banco de dados usada para comunicações criptografadas entre o Zabbix agent 2 e os bancos de dados monitorados.<br>**<SessionName>** - defina o nome da sessão para uso nas chaves dos itens. |
|Plugins.MongoDB.Sessions.<SessionName>.Uri|não| | |String de conexão de uma sessão nomeada.<br>**<SessionName>** - defina o nome da sessão para uso nas chaves dos itens.<br><br>Não deve incluir credenciais embutidas (serão ignoradas).<br>Deve corresponder ao formato URI.<br>Apenas o esquema `tcp` é suportado; o esquema pode ser omitido.<br>Uma porta pode ser omitida (padrão=27017).<br>Exemplos: `tcp://127.0.0.1:27017`, `tcp:localhost`, `localhost`|
|Plugins.MongoDB.Sessions.<SessionName>.User|não| | |Nome de usuário da sessão nomeada.<br>**<SessionName>** - defina o nome da sessão para uso nas chaves dos itens.|
|Plugins.MongoDB.System.Path|não| | |Caminho para o executável do plugin.|
|Plugins.MongoDB.Timeout|não|1-30|timeout global|Timeout de execução da requisição (a duração, em segundos, para aguardar a conclusão de uma requisição antes de encerrá-la).|

Veja também:

-   Descrição dos parâmetros gerais de configuração do Zabbix agent 2: [Zabbix agent 2 (UNIX)](/manual/appendix/config/zabbix_agent2) / [Zabbix agent 2 (Windows)](/manual/appendix/config/zabbix_agent2_win)
-   Instruções para configurar [plugins](/manual/extensions/plugins)

[comment]: # ({/1cb3c732-83498ede})

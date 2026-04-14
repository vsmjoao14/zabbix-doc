[comment]: # (tags: mssql)

[comment]: # ({12942068-8f0f2ec2})
# 8 Plugin MSSQL

[comment]: # ({/12942068-8f0f2ec2})

[comment]: # ({ea7583ee-72431074})
#### Visão geral

Esta seção lista os parâmetros suportados no arquivo de configuração do plugin MSSQL Zabbix agent 2 (mssql.conf).

O plugin MSSQL é um plugin carregável e está disponível e totalmente descrito no [repositório do plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse).

Observe que:

-   Os valores padrão refletem os padrões do processo, não os valores nos arquivos de configuração fornecidos.
-   O Zabbix suporta arquivos de configuração apenas na codificação UTF-8 sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark).
-   Comentários iniciados com "\#" são suportados apenas no início da linha.

[comment]: # ({/ea7583ee-72431074})

[comment]: # ({500a1356-eaba6cbf})
#### Opções

|Parâmetro|Descrição|
|---------|-----------|
|-V --version|Imprime a versão do plugin e informações de licença.|
|-h --help|Imprime informações de ajuda (forma abreviada).|

[comment]: # ({/500a1356-eaba6cbf})

[comment]: # ({ca4250a2-989bf5bf})
#### Parâmetros

|Parâmetro|Obrigatório|Intervalo|Padrão|Descrição|
|--|--|--|--|----------|
|Plugins.MSSQL.CustomQueriesDir|não| |vazio|Especifica o caminho do arquivo para um diretório contendo arquivos .sql definidos pelo usuário com consultas personalizadas que o plugin pode executar. O plugin carrega todos os arquivos .sql disponíveis no diretório configurado na inicialização. Isso significa que quaisquer alterações nos arquivos de consulta personalizada não serão refletidas até que o plugin seja reiniciado. O plugin é iniciado e parado junto com o Zabbix agent 2.|
|Plugins.MSSQL.Default.CACertPath|não| | |O caminho padrão do arquivo para o certificado da chave pública da autoridade certificadora (CA) que emitiu o certificado do servidor MSSQL. O certificado deve estar no formato PEM.|
|Plugins.MSSQL.Default.Database|não| | |O nome padrão do banco de dados para conectar.|
|Plugins.MSSQL.Default.Encrypt|não| | |Especifica o tipo de criptografia de conexão padrão. Os valores possíveis são:<br>*true* - o envio de dados entre o plugin e o servidor é criptografado;<br>*false* - o envio de dados entre o plugin e o servidor não é criptografado além do pacote de login;<br>*strict* - o envio de dados entre o plugin e o servidor é criptografado E2E usando [TDS8](https://learn.microsoft.com/en-us/sql/relational-databases/security/networking/tds-8?view=sql-server-ver16);<br>*disable* - o envio de dados entre o plugin e o servidor não é criptografado.|
|Plugins.MSSQL.Default.HostNameInCertificate|não| | |O nome comum (CN) do certificado do servidor MSSQL por padrão.|
|Plugins.MSSQL.Default.Password|não| | |A senha a ser enviada para um servidor MSSQL protegido por padrão.|
|Plugins.MSSQL.Default.TLSMinVersion|não| | |A versão mínima do TLS a ser usada por padrão. Os valores possíveis são: `1.0`, `1.1`, `1.2`, `1.3`.|
|Plugins.MSSQL.Default.TrustServerCertificate|não| | |Se o plugin deve confiar no certificado do servidor sem validá-lo por padrão. Valores possíveis: `true`, `false`.|
|Plugins.MSSQL.Default.Uri|não| |sqlserver://localhost:1433|O URI padrão para conectar. O único esquema suportado é `sqlserver://`. Um esquema pode ser omitido. Credenciais embutidas serão ignoradas.|
|Plugins.MSSQL.Default.User|não| | |O nome de usuário padrão a ser enviado para um servidor MSSQL protegido.|
|Plugins.MSSQL.KeepAlive|não|60-900|300|O tempo máximo de espera (em segundos) antes que conexões de plugin não utilizadas sejam fechadas.|
|Plugins.MSSQL.Sessions.<SessionName>.CACertPath|não| | |O caminho do arquivo para o certificado da chave pública da autoridade certificadora (CA) que emitiu o certificado do servidor MSSQL para a sessão nomeada. O certificado deve estar no formato PEM.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.MSSQL.Sessions.<SessionName>.Database|não| | |O nome do banco de dados para conectar para a sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.MSSQL.Sessions.<SessionName>.Encrypt|não| | |Especifica o tipo de criptografia de conexão para a sessão nomeada. Os valores possíveis são:<br>*true* - o envio de dados entre o plugin e o servidor é criptografado;<br>*false* - o envio de dados entre o plugin e o servidor não é criptografado além do pacote de login;<br>*strict* - o envio de dados entre o plugin e o servidor é criptografado E2E usando [TDS8](https://learn.microsoft.com/en-us/sql/relational-databases/security/networking/tds-8?view=sql-server-ver16);<br>*disable* - o envio de dados entre o plugin e o servidor não é criptografado.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.MSSQL.Sessions.<SessionName>.HostNameInCertificate|não| | |O nome comum (CN) do certificado do servidor MSSQL para a sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.MSSQL.Sessions.<SessionName>.Password|não| | |A senha a ser enviada para um servidor MSSQL protegido para a sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.MSSQL.Sessions.<SessionName>.TLSMinVersion|não| | |A versão mínima do TLS a ser usada para a sessão nomeada. Os valores possíveis são: `1.0`, `1.1`, `1.2`, `1.3`.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.MSSQL.Sessions.<SessionName>.TrustServerCertificate|não| | |Se o plugin deve confiar no certificado do servidor sem validá-lo para a sessão nomeada. Valores possíveis: `true`, `false`.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.MSSQL.Sessions.<SessionName>.Uri|não| |sqlserver://localhost:1433|O URI para conectar, para a sessão nomeada. O único esquema suportado é `sqlserver://`. Um esquema pode ser omitido. Credenciais embutidas serão ignoradas.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.MSSQL.Sessions.<SessionName>.User|não| | |O nome de usuário a ser enviado para um servidor MSSQL protegido para a sessão nomeada.<br>**<SessionName>** - define o nome de uma sessão para uso nas chaves de item.|
|Plugins.MSSQL.System.Path|não| | |Caminho para o executável do plugin MSSQL.<br>Configuração global para o plugin MSSQL. Aplicado a todas as conexões.<br>Exemplo de uso: `Plugins.MSSQL.System.Path=/usr/sbin/zabbix-agent2-plugin/zabbix-agent2-plugin-mssql`|
|Plugins.MSSQL.Timeout|não|1-30|timeout global|A duração, em segundos, para aguardar uma resposta do servidor ao conectar pela primeira vez e em operações subsequentes na sessão.|

Veja também:

-   Descrição dos parâmetros gerais de configuração do Zabbix agent 2: [Zabbix agent 2 (UNIX)](/manual/appendix/config/zabbix_agent2) / [Zabbix agent 2 (Windows)](/manual/appendix/config/zabbix_agent2_win)
-   Instruções para configurar [plugins](/manual/extensions/plugins)

[comment]: # ({/ca4250a2-989bf5bf})

[comment]: # attributes: notoc

[comment]: # ({dbb2a1f5-dbb2a1f5})
# 1 servidor Zabbix

[comment]: # ({/dbb2a1f5-dbb2a1f5})

[comment]: # ({8e27f6ba-16f1be5f})
### Visão geral

Os parâmetros suportados pelo arquivo de configuração do Zabbix server (zabbix\_server.conf) estão listados nesta seção.

Os parâmetros são listados sem informações adicionais.
Clique no parâmetro para ver os detalhes completos.

|Parâmetro|Descrição|
|--|--------|
|[AlertScriptsPath](#alertscriptspath)|O local dos scripts de alerta personalizados.|
|[AllowRoot](#allowroot)|Permite que o server seja executado como 'root'.|
|[AllowSoftwareUpdateCheck](#allowsoftwareupdatecheck)|Permite que o Zabbix UI receba informações sobre atualizações de software do zabbix.com.|
|[AllowUnsupportedDBVersions](#allowunsupporteddbversions)|Permite que o server funcione com versões de banco de dados não suportadas.|
|[CacheSize](#cachesize)|O tamanho do cache de configuração.|
|[CacheUpdateFrequency](#cacheupdatefrequency)|Este parâmetro determina com que frequência o Zabbix executará a atualização do cache de configuração em segundos.|
|[DBHost](#dbhost)|O nome do host do banco de dados.|
|[DBName](#dbname)|O nome do banco de dados.|
|[DBPassword](#dbpassword)|A senha do banco de dados.|
|[DBPort](#dbport)|A porta do banco de dados quando não estiver usando o socket local.|
|[DBSchema](#dbschema)|O nome do schema do banco de dados. Usado para PostgreSQL.|
|[DBSocket](#dbsocket)|O caminho para o arquivo de socket do MySQL.|
|[DBUser](#dbuser)|O usuário do banco de dados.|
|[DBTLSConnect](#dbtlsconnect)|Definir esta opção para o valor especificado força o uso de uma conexão TLS com o banco de dados.|
|[DBTLSCAFile](#dbtlscafile)|O caminho completo de um arquivo contendo os certificados da(s) CA(s) de nível superior para verificação do certificado do banco de dados.|
|[DBTLSCertFile](#dbtlscertfile)|O caminho completo de um arquivo contendo o certificado do Zabbix server para autenticação no banco de dados.|
|[DBTLSKeyFile](#dbtlskeyfile)|O caminho completo de um arquivo contendo a chave privada para autenticação no banco de dados.|
|[DBTLSCipher](#dbtlscipher)|A lista de cifras de criptografia que o Zabbix server permite para protocolos TLS até o TLS v1.2. Suportado apenas para MySQL.|
|[DBTLSCipher13](#dbtlscipher13)|A lista de cifras de criptografia que o Zabbix server permite para o protocolo TLS v1.3. Suportado apenas para MySQL, a partir da versão 8.0.16.|
|[DebugLevel](#debuglevel)|Especifica o nível de debug.|
|[EnableGlobalScripts](#enableglobalscripts)|Habilita scripts globais no Zabbix server.|
|[ExportDir](#exportdir)|O diretório para exportação em tempo real de eventos, histórico e tendências em formato JSON delimitado por nova linha. Se definido, habilita a exportação em tempo real.|
|[ExportFileSize](#exportfilesize)|O tamanho máximo por arquivo de exportação em bytes.|
|[ExportType](#exporttype)|A lista de tipos de entidades separados por vírgula (eventos, histórico, tendências) para exportação em tempo real (todos os tipos por padrão).|
|[ExternalScripts](#externalscripts)|O local dos scripts externos.|
|[Fping6Location](#fping6location)|O local do fping6.|
|[FpingLocation](#fpinglocation)|O local do fping.|
|[HANodeName](#hanodename)|O nome do nó do cluster de alta disponibilidade.|
|[HistoryCacheSize](#historycachesize)|O tamanho do cache de histórico.|
|[HistoryIndexCacheSize](#historyindexcachesize)|O tamanho do cache de índice de histórico.|
|[HistoryStorageDateIndex](#historystoragedateindex)|Habilita o pré-processamento de valores de histórico no armazenamento de histórico para armazenar valores em índices diferentes com base na data.|
|[HistoryStorageURL](#historystorageurl)|A URL HTTP\[S\] do armazenamento de histórico.|
|[HistoryStorageTypes](#historystoragetypes)|Uma lista separada por vírgulas de tipos de valores a serem enviados para o armazenamento de histórico.|
|[HousekeepingFrequency](#housekeepingfrequency)|Este parâmetro determina com que frequência o Zabbix executará o procedimento de housekeeping em horas.|
|[Include](#include)|Você pode incluir arquivos individuais ou todos os arquivos em um diretório no arquivo de configuração.|
|[JavaGateway](#javagateway)|O endereço IP (ou nome do host) do Zabbix Java gateway.|
|[JavaGatewayPort](#javagatewayport)|A porta que o Zabbix Java gateway escuta.|
|[ListenBacklog](#listenbacklog)|O número máximo de conexões pendentes na fila TCP.|
|[ListenIP](#listenip)|Uma lista de endereços IP separados por vírgula que o trapper deve escutar.|
|[ListenPort](#listenport)|A porta de escuta para o trapper.|
|[LoadModule](#loadmodule)|O módulo a ser carregado na inicialização do server.|
|[LoadModulePath](#loadmodulepath)|O caminho completo para o local dos módulos do server.|
|[LogFile](#logfile)|O nome do arquivo de log.|
|[LogFileSize](#logfilesize)|O tamanho máximo do arquivo de log.|
|[LogSlowQueries](#logslowqueries)|Determina quanto tempo uma consulta ao banco de dados pode levar antes de ser registrada em milissegundos.|
|[LogType](#logtype)|O tipo de saída do log.|
|[MaxConcurrentChecksPerPoller](#maxconcurrentchecksperpoller)|O número máximo de verificações assíncronas que podem ser executadas de uma vez por cada poller HTTP agent, poller agent ou poller SNMP.|
|[MaxHousekeeperDelete](#maxhousekeeperdelete)|Não mais do que 'MaxHousekeeperDelete' linhas (correspondentes a [tablename], [field], [value]) serão excluídas por uma tarefa em um ciclo de housekeeping.|
|[NodeAddress](#nodeaddress)|O IP ou nome do host com porta opcional para substituir como o frontend deve se conectar ao server.|
|[PidFile](#pidfile)|O nome do arquivo PID.|
|[ProblemHousekeepingFrequency](#problemhousekeepingfrequency)|Determina com que frequência o Zabbix excluirá problemas de triggers excluídos.|
|[ProxyConfigFrequency](#proxyconfigfrequency)|Determina com que frequência o Zabbix server envia dados de configuração para um Zabbix proxy.|
|[ProxyDataFrequency](#proxydatafrequency)|Determina com que frequência o Zabbix server solicita dados históricos de um Zabbix proxy.|
|[ServiceManagerSyncFrequency](#servicemanagersyncfrequency)|Determina com que frequência o Zabbix sincronizará a configuração de um gerenciador de serviços.|
|[SMSDevices](#smsdevices)|Uma lista de arquivos de modem separados por vírgula permitidos para uso pelo Zabbix server.|
|[SNMPTrapperFile](#snmptrapperfile)|O arquivo temporário usado para passar dados do daemon de trap SNMP para o server.|
|[SocketDir](#socketdir)|O diretório para armazenar os sockets IPC usados pelos serviços internos do Zabbix.|
|[SourceIP](#sourceip)|O endereço IP de origem.|
|[SSHKeyLocation](#sshkeylocation)|O local das chaves públicas e privadas para verificações e ações SSH.|
|[SSLCertLocation](#sslcertlocation)|O local dos arquivos de certificado de cliente SSL para autenticação de cliente.|
|[SSLKeyLocation](#sslkeylocation)|O local dos arquivos de chave privada SSL para autenticação de cliente.|
|[SSLCALocation](#sslcalocation)|Substitui o local dos arquivos da autoridade certificadora (CA) para verificação do certificado do server SSL.|
|[StartAgentPollers](#startagentpollers)|O número de instâncias pré-forked de agent pollers assíncronos do Zabbix.|
|[StartAlerters](#startalerters)|O número de instâncias pré-forked de alerters.|
|[StartBrowserPollers](#startbrowserpollers)|O número de instâncias pré-forked de browser item pollers.|
|[StartConnectors](#startconnectors)|O número de instâncias pré-forked de workers de conector.|
|[StartDBSyncers](#startdbsyncers)|O número de instâncias pré-forked de history syncers.|
|[StartDiscoverers](#startdiscoverers)|O número de instâncias pré-forked de discovery workers.|
|[StartEscalators](#startescalators)|O número de instâncias pré-forked de escalators.|
|[StartHistoryPollers](#starthistorypollers)|O número de instâncias pré-forked de history pollers.|
|[StartHTTPAgentPollers](#starthttpagentpollers)|O número de instâncias pré-forked de HTTP agent pollers assíncronos.|
|[StartHTTPPollers](#starthttppollers)|O número de instâncias pré-forked de HTTP pollers.|
|[StartIPMIPollers](#startipmipollers)|O número de instâncias pré-forked de IPMI pollers.|
|[StartJavaPollers](#startjavapollers)|O número de instâncias pré-forked de Java pollers.|
|[StartLLDProcessors](#startlldprocessors)|O número de instâncias pré-forked de workers de descoberta de baixo nível (LLD).|
|[StartODBCPollers](#startodbcpollers)|O número de instâncias pré-forked de ODBC pollers.|
|[StartPingers](#startpingers)|O número de instâncias pré-forked de ICMP pingers.|
|[StartPollersUnreachable](#startpollersunreachable)|O número de instâncias pré-forked de pollers para hosts inacessíveis (incluindo IPMI e Java).|
|[StartPollers](#startpollers)|O número de instâncias pré-forked de pollers.|
|[StartPreprocessors](#startpreprocessors)|O número de instâncias pré-iniciadas de workers de pré-processamento.|
|[StartProxyPollers](#startproxypollers)|O número de instâncias pré-forked de pollers para proxies passivos.|
|[StartReportWriters](#startreportwriters)|O número de instâncias pré-forked de report writers.|
|[StartSNMPPollers](#startsnmppollers)|O número de instâncias pré-forked de SNMP pollers assíncronos.|
|[StartSNMPTrapper](#startsnmptrapper)|Se definido como 1, um processo SNMP trapper será iniciado.|
|[StartTimers](#starttimers)|O número de instâncias pré-forked de timers.|
|[StartTrappers](#starttrappers)|O número de instâncias pré-forked de trappers.|
|[StartVMwareCollectors](#startvmwarecollectors)|O número de instâncias pré-forked de VMware collector.|
|[StatsAllowedIP](#statsallowedip)|Uma lista de endereços IP separados por vírgula, opcionalmente na notação CIDR, ou nomes DNS de instâncias externas do Zabbix. A solicitação de estatísticas será aceita apenas dos endereços listados aqui.|
|[Timeout](#timeout)|Especifica quanto tempo esperar (em segundos) para estabelecer conexão e trocar dados com Zabbix proxy, agent, serviço web e para verificações SNMP (exceto itens SNMP `walk[OID]` e `get[OID]`).|
|[TLSCAFile](#tlscafile)|O caminho completo de um arquivo contendo os certificados da(s) CA(s) de nível superior para verificação do certificado do peer, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSCertFile](#tlscertfile)|O caminho completo de um arquivo contendo o certificado do server ou cadeia de certificados, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSCipherAll](#tlscipherall)|A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.|
|[TLSCipherAll13](#tlscipherall13)|A string de cifra para OpenSSL 1.1.1 ou mais recente em TLS 1.3. Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.|
|[TLSCipherCert](#tlsciphercert)|A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.|
|[TLSCipherCert13](#tlsciphercert13)|A string de cifra para OpenSSL 1.1.1 ou mais recente em TLS 1.3. Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.|
|[TLSCipherPSK](#tlscipherpsk)|A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.|
|[TLSCipherPSK13](#tlscipherpsk13)|A string de cifra para OpenSSL 1.1.1 ou mais recente em TLS 1.3. Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.|
|[TLSCRLFile](#tlscrlfile)|O caminho completo de um arquivo contendo certificados revogados. Este parâmetro é usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSKeyFile](#tlskeyfile)|O caminho completo de um arquivo contendo a chave privada do server, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TmpDir](#tmpdir)|O diretório temporário.|
|[TrapperTimeout](#trappertimeout)|Especifica o timeout em segundos para:<br>- recuperação de dados históricos do Zabbix proxy;<br>- envio de dados de configuração para o Zabbix proxy;<br>- execução de script global ou execução de comando remoto no Zabbix server.|
|[TrendCacheSize](#trendcachesize)|O tamanho do cache de tendências.|
|[TrendFunctionCacheSize](#trendfunctioncachesize)|O tamanho do cache de função de tendências.|
|[UnavailableDelay](#unavailabledelay)|Determina com que frequência o host é verificado quanto à disponibilidade durante o período de indisponibilidade.|
|[UnreachableDelay](#unreachabledelay)|Determina com que frequência o host é verificado quanto à disponibilidade durante o período de inacessibilidade.|
|[UnreachablePeriod](#unreachableperiod)|Determina após quantos segundos de inacessibilidade um host é tratado como indisponível.|
|[User](#user)|Remove privilégios para um usuário específico e existente no sistema.|
|[ValueCacheSize](#valuecachesize)|O tamanho do cache de valores históricos.|
|[Vault](#vault)|Especifica o provedor de vault.|
|[VaultDBPath](#vaultdbpath)|Especifica um local de onde as credenciais do banco de dados devem ser recuperadas por chaves.|
|[VaultPrefix](#vaultprefix)|Prefixo personalizado para o caminho ou consulta do vault.|
|[VaultTLSCertFile](#vaulttlscertfile)|O nome do arquivo de certificado SSL usado para autenticação de cliente.|
|[VaultTLSKeyFile](#vaulttlskeyfile)|O nome do arquivo de chave privada SSL usado para autenticação de cliente.|
|[VaultToken](#vaulttoken)|O token de autenticação do HashiCorp vault.|
|[VaultURL](#vaulturl)|A URL HTTP\[S\] do vault server.|
|[VMwareCacheSize](#vmwarecachesize)|O tamanho da memória compartilhada para armazenar dados do VMware.|
|[VMwareFrequency](#vmwarefrequency)|O atraso em segundos entre a coleta de dados de um único serviço VMware.|
|[VMwarePerfFrequency](#vmwareperffrequency)|O atraso em segundos entre a recuperação de estatísticas de contadores de desempenho de um único serviço VMware.|
|[VMwareTimeout](#vmwaretimeout)|O número máximo de segundos que um vmware collector aguardará por uma resposta do serviço VMware.|
|[WebDriverURL](#webdriverurl)|URL HTTP\[S\] da interface WebDriver.|
|[WebServiceURL](#webserviceurl)|URL HTTP\[S\] para o Zabbix web service no formato \<host:port\>/report.|

Todos os parâmetros são não obrigatórios, a menos que explicitamente declarado que o parâmetro é obrigatório.

Observe que:

-   Os valores padrão refletem os padrões do daemon, não os valores nos arquivos de configuração fornecidos;
-   O Zabbix suporta arquivos de configuração apenas em codificação UTF-8 sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark);
-   Comentários iniciados com "\#" são suportados apenas no início da linha.

[comment]: # ({/8e27f6ba-16f1be5f})

[comment]: # ({8085875f-6428a44e})
### Detalhes do parâmetro

[comment]: # ({/8085875f-6428a44e})

[comment]: # ({1b65bc0f-e273f2ed})
##### AlertScriptsPath

O local dos [scripts de alerta personalizados](/manual/config/notifications/media/script) (depende da variável de instalação *datadir* em tempo de compilação).

Padrão: `/usr/local/share/zabbix/alertscripts`

[comment]: # ({/1b65bc0f-e273f2ed})

[comment]: # ({64bce851-1edb700a})
##### AllowRoot

Permite que o server seja executado como 'root'.
Se desabilitado e o server for iniciado por 'root', o server tentará alternar para o usuário 'zabbix'.
Não tem efeito se iniciado sob um usuário comum.

Padrão: `0`<br>
Valores: 0 - não permitir; 1 - permitir

[comment]: # ({/64bce851-1edb700a})

[comment]: # ({8275632c-11bebeca})
##### AllowSoftwareUpdateCheck

Permitir que a interface do Zabbix receba informações sobre atualizações de software do zabbix.com.

Padrão: `1`<br>
Valores: 0 - não permitir; 1 - permitir

[comment]: # ({/8275632c-11bebeca})

[comment]: # ({8d9264f2-37f8828a})
##### AllowUnsupportedDBVersions
Permite que o servidor trabalhe com versões de banco de dados sem suporte.

Padrão: `0`<br>
Valores: 0 - não permitir; 1 - permitir

[comment]: # ({/8d9264f2-37f8828a})

[comment]: # ({87d14cf3-6c704994})
##### CacheSize

O tamanho do cache de configuração, em bytes.
O tamanho da memória compartilhada para armazenar dados de host, item e trigger.

Padrão: `32M`<br>
Intervalo: 128K-64G

[comment]: # ({/87d14cf3-6c704994})

[comment]: # ({772ebdc0-2c956137})
##### CacheUpdateFrequency

Este parâmetro determina com que frequência o Zabbix irá realizar a atualização do cache de configuração em segundos.
Veja também as opções de [controle em tempo de execução](/manual/concepts/server#runtime-control).

Padrão: `10`<br>
Intervalo: 1-3600

[comment]: # ({/772ebdc0-2c956137})

[comment]: # ({ab496de3-d92a7b2b})
##### DBHost

O nome do host do banco de dados.<br>Com MySQL, `localhost` ou string vazia resulta no uso de um socket.
Com PostgreSQL, se definido como string vazia, o socket padrão do domínio Unix é usado; se definido como um caminho (por exemplo, /var/run/pgbouncer), o socket do domínio Unix especificado é usado.
Com [Oracle](/manual/appendix/install/oracle#connection_set_up), string vazia resulta no uso do método de conexão Net Service Name; nesse caso, considere usar a variável de ambiente TNS\_ADMIN para especificar o diretório do arquivo tnsnames.ora.

Padrão: `localhost`

[comment]: # ({/ab496de3-d92a7b2b})

[comment]: # ({26659e19-1058c650})
##### DBName
O nome do banco de dados.<br>Com [Oracle](/manual/appendix/install/oracle#connection_set_up), se o método de conexão Net Service Name for usado, especifique o nome do serviço em tnsnames.ora ou defina-o como uma cadeia de caracteres vazia; defina a variável de ambiente TWO\_TASK se DBName for definido como uma cadeia de caracteres vazia.

Obrigatório: Sim

[comment]: # ({/26659e19-1058c650})

[comment]: # ({830b4e54-479ee610})
##### DBPassword

A senha do banco de dados.
Comente esta linha se nenhuma senha for usada.

[comment]: # ({/830b4e54-479ee610})

[comment]: # ({af9fe544-1b941880})
##### DBPort

A porta do banco de dados quando não estiver usando o socket de domínio Unix padrão.**^[3](zabbix_server#footnotes)^**<br>Com [Oracle](/manual/appendix/install/oracle#connection_set_up), se o método de conexão Net Service Name for usado, este parâmetro será ignorado; o número da porta do arquivo tnsnames.ora será usado em vez disso.

Padrão para MySQL: `3306`

Padrão para PostgreSQL: `5432`

Intervalo: 1024-65535

[comment]: # ({/af9fe544-1b941880})

[comment]: # ({63b5abd1-abcff68d})
##### DBSchema

O nome do schema do banco de dados.
Usado para PostgreSQL.

[comment]: # ({/63b5abd1-abcff68d})

[comment]: # ({e8698dc4-3a14461c})
##### DBSocket

O caminho para o arquivo de socket do MySQL.**^[3](zabbix_server#footnotes)^**

[comment]: # ({/e8698dc4-3a14461c})

[comment]: # ({d143a7f3-94782f63})
##### DBUser
O usuário do banco de dados.

[comment]: # ({/d143a7f3-94782f63})

[comment]: # ({a08d4bce-500737d5})
##### DBTLSConnect
Definir essa opção com os seguintes valores obriga o uso de uma conexão TLS com o banco de dados:<br>*required* - conecta-se usando TLS<br>*verify\_ca* - conecta-se usando TLS e verifica o certificado<br>*verify\_full* - conecta-se usando TLS, verifica o certificado e verifica se a identidade do banco de dados especificada pelo DBHost corresponde ao seu certificado<br><br>No MySQL, a partir da versão 5.7.11, e no PostgreSQL, os seguintes valores são suportados: `required`, `verify_ca`, `verify_full`.<br>Com o MariaDB, a partir da versão 10.2.6, os valores `required` e `verify_full` são suportados.<br>Por padrão, não é definida nenhuma opção e o comportamento depende da configuração do banco de dados.

[comment]: # ({/a08d4bce-500737d5})

[comment]: # ({cbc09c0c-fc356178})
##### DBTLSCAFile
O nome completo do caminho de um arquivo que contém os certificados da(s) CA(s) de nível superior para verificação do certificado do banco de dados.

Obrigatório: não (sim, se DBTLSConnect estiver definido como *verify\_ca* ou *verify\_full*)

[comment]: # ({/cbc09c0c-fc356178})

[comment]: # ({888a6d90-5f286da4})
##### DBTLSCertFile
O nome completo do caminho de um arquivo que contém o certificado do servidor Zabbix para autenticação no banco de dados.

[comment]: # ({/888a6d90-5f286da4})

[comment]: # ({7e76481a-dd8b56f5})
##### DBTLSKeyFile
O nome completo do caminho de um arquivo que contém a chave privada para autenticação no banco de dados.

[comment]: # ({/7e76481a-dd8b56f5})

[comment]: # ({eb72c86c-d8056d7a})
##### DBTLSCipher

A lista de cifras de criptografia que o Zabbix server permite para protocolos TLS até o TLS v1.2.
Suportado apenas para MySQL.

[comment]: # ({/eb72c86c-d8056d7a})

[comment]: # ({0a7409b7-a327c2f2})
##### DBTLSCipher13

A lista de conjuntos de cifras de criptografia que o Zabbix server permite para o protocolo TLS v1.3.
Suportado apenas para MySQL, a partir da versão 8.0.16.

[comment]: # ({/0a7409b7-a327c2f2})

[comment]: # ({bf5620c1-d82f69fb})
##### DebugLevel

Especifica o nível de debug:<br>*0* - informações básicas sobre o início e parada dos processos do Zabbix<br>*1* - informações críticas;<br>*2* - informações de erro;<br>*3* - avisos;<br>*4* - para depuração (gera muitas informações);<br>*5* - depuração estendida (gera ainda mais informações).<br>Veja também as opções de [controle em tempo de execução](/manual/concepts/server#runtime-control).

Padrão: `3`<br>
Intervalo: 0-5

[comment]: # ({/bf5620c1-d82f69fb})

[comment]: # ({b5209659-662e1c94})
##### EnableGlobalScripts

Habilita scripts globais no Zabbix server.<br>
Nota: A execução de scripts globais está habilitada por padrão.
No entanto, para novas instalações a partir do Zabbix 7.0, EnableGlobalScripts é explicitamente definido como 0 (desabilitado).

Padrão: `1`<br>
Valores: 0 - desabilitar; 1 - habilitar

[comment]: # ({/b5209659-662e1c94})

[comment]: # ({36e83c4a-99815de4})
##### ExportDir

O diretório para [exportação em tempo real](/manual/config/export/files) de eventos, histórico e tendências no formato JSON delimitado por nova linha.
Se definido, ativa a exportação em tempo real.

[comment]: # ({/36e83c4a-99815de4})

[comment]: # ({bf6063bf-965e757e})
##### ExportFileSize

O tamanho máximo por arquivo de exportação em bytes.
Usado para rotação se `ExportDir` estiver definido.

Padrão: `1G`<br>
Intervalo: 1M-1G

[comment]: # ({/bf6063bf-965e757e})

[comment]: # ({2d373ad2-5447304d})
##### ExportType

A lista de tipos de entidades separados por vírgula (events, history, trends) para [exportação em tempo real](/manual/config/export/files) (todos os tipos por padrão).
Válido apenas se ExportDir estiver definido.<br>*Observação*: se ExportType for especificado, mas ExportDir não, isso é um erro de configuração e o server não será iniciado.

Exemplo para exportação de history e trends:

```default
ExportType=history,trends
```

Exemplo para exportação apenas de events:

```default
ExportType=events
```

[comment]: # ({/2d373ad2-5447304d})

[comment]: # ({79e29f6f-d0a46edf})
##### ExternalScripts
O local dos scripts externos (depende da variável de instalação de tempo de compilação `datadir`).

Padrão: `/usr/local/share/zabbix/externalscripts`

[comment]: # ({/79e29f6f-d0a46edf})

[comment]: # ({da063303-bdd6796f})
##### Fping6Location

O local do fping6.
Certifique-se de que o binário fping6 tenha propriedade de root e a flag SUID definida.
Deixe vazio ("Fping6Location=") se sua ferramenta fping for capaz de processar endereços IPv6.

Padrão: `/usr/sbin/fping6`

[comment]: # ({/da063303-bdd6796f})

[comment]: # ({7c42a8ee-025648b5})
##### FpingLocation

O local do fping.
Certifique-se de que o binário fping tenha propriedade root e o sinalizador SUID definido.

Padrão: `/usr/sbin/fping`

[comment]: # ({/7c42a8ee-025648b5})

[comment]: # ({171ecfd1-8bb05e99})
##### HANodeName

O nome do nó do cluster de alta disponibilidade.
Quando vazio, o server está funcionando em modo standalone e um nó com nome vazio é criado.

[comment]: # ({/171ecfd1-8bb05e99})

[comment]: # ({8ccd95a7-c802a26c})
##### HistoryCacheSize

O tamanho do cache de histórico, em bytes.
O tamanho da memória compartilhada para armazenar dados de histórico.

Padrão: `16M`<br>
Intervalo: 128K-2G

[comment]: # ({/8ccd95a7-c802a26c})

[comment]: # ({ae7f83b2-2753befa})
##### HistoryIndexCacheSize

O tamanho do cache de índice de histórico, em bytes.
O tamanho da memória compartilhada para indexar os dados de histórico armazenados no cache de histórico.
O tamanho do cache de índice precisa de aproximadamente 100 bytes para armazenar um item.

Padrão: `4M`<br>
Intervalo: 128K-2G

[comment]: # ({/ae7f83b2-2753befa})

[comment]: # ({9ba97300-b5dc4ecc})
##### HistoryStorageDateIndex
Habilita o pré-processamento de valores de histórico no armazenamento de histórico para armazenar valores em índices diferentes com base na data.

Padrão: `0`<br>
Valores: 0 - desativar; 1 - ativar

[comment]: # ({/9ba97300-b5dc4ecc})

[comment]: # ({f75df5e5-08949761})
##### HistoryStorageURL

A URL HTTP\[S\] de armazenamento do histórico.
Este parâmetro é usado para a configuração do [Elasticsearch](/manual/appendix/install/elastic_search_setup).

[comment]: # ({/f75df5e5-08949761})

[comment]: # ({0954f270-131c3d46})
##### HistoryStorageTypes

Uma lista separada por vírgulas de tipos de valores a serem enviados para o armazenamento de histórico.
Este parâmetro é usado para a configuração do [Elasticsearch](/manual/appendix/install/elastic_search_setup).

Padrão: `uint,dbl,str,log,text`

[comment]: # ({/0954f270-131c3d46})

[comment]: # ({3000d7fe-42928b03})
##### HousekeepingFrequency

Este parâmetro determina com que frequência o Zabbix executará o procedimento de housekeeping em horas.
Housekeeping é a remoção de informações desatualizadas do banco de dados.<br>*Nota*: Para evitar que o housekeeper fique sobrecarregado (por exemplo, quando os períodos de histórico e tendências são muito reduzidos), não mais do que 4 vezes o número de horas definido em HousekeepingFrequency de informações desatualizadas são excluídas em um ciclo de housekeeping, para cada item.
Assim, se HousekeepingFrequency for 1, não mais do que 4 horas de informações desatualizadas (começando pela entrada mais antiga) serão excluídas por ciclo.<br>*Nota*: Para reduzir a carga na inicialização do server, o housekeeping é adiado por 30 minutos após o início do server.
Assim, se HousekeepingFrequency for 1, o primeiro procedimento de housekeeping após o início do server será executado após 30 minutos e será repetido com um atraso de uma hora a partir de então.<br>É possível desabilitar o housekeeping automático definindo HousekeepingFrequency como 0.
Neste caso, o procedimento de housekeeping só pode ser iniciado pela opção de controle em tempo de execução *housekeeper\_execute* e o período de informações desatualizadas excluídas em um ciclo de housekeeping é 4 vezes o período desde o último ciclo de housekeeping, mas não menos que 4 horas e não mais que 4 dias.<br>Veja também as opções de [controle em tempo de execução](/manual/concepts/server#runtime-control).

Padrão: `1`<br>
Intervalo: 0-24

[comment]: # ({/3000d7fe-42928b03})

[comment]: # ({e98b9bb0-5836e8ba})
##### Include

Você pode incluir arquivos individuais ou todos os arquivos em um diretório no arquivo de configuração.
Para incluir apenas arquivos relevantes no diretório especificado, o caractere curinga asterisco é suportado para correspondência de padrões.
Veja [notas especiais](special_notes_include) sobre limitações.

Exemplo:

```default
Include=/absolute/path/to/config/files/*.conf
```

[comment]: # ({/e98b9bb0-5836e8ba})

[comment]: # ({14ee47f5-97c00865})
##### JavaGateway

O endereço IP (ou nome do host) do Zabbix Java gateway.
Necessário apenas se os pollers Java forem iniciados.

[comment]: # ({/14ee47f5-97c00865})

[comment]: # ({9e49dbe0-fc4d246a})
##### JavaGatewayPort
A porta em que o gateway Java do Zabbix escuta.

Padrão: `10052`<br>
Intervalo: 1024-32767

[comment]: # ({/9e49dbe0-fc4d246a})

[comment]: # ({fcd70e26-22241946})
##### ListenBacklog
O número máximo de conexões pendentes na fila TCP.<br>O valor padrão é uma constante codificada, que depende do sistema.<br>O valor máximo suportado depende do sistema; valores muito altos podem ser silenciosamente truncados para o "máximo especificado pela implementação".

Padrão: `SOMAXCONN`<br>
Intervalo: 0 - INT\_MAX

[comment]: # ({/fcd70e26-22241946})

[comment]: # ({1baa7180-33f1aea9})
##### ListenIP
Uma lista de endereços IP delimitados por vírgulas nos quais o trapper deve escutar.<br>O trapper escutará em todas as interfaces de rede se esse parâmetro estiver ausente.

Padrão: `0.0.0.0`

[comment]: # ({/1baa7180-33f1aea9})

[comment]: # ({e2d7152a-98e0be1b})
##### ListenPort
A porta de escuta do trapper.

Padrão: `10051`<br>
Intervalo: 1024-32767

[comment]: # ({/e2d7152a-98e0be1b})

[comment]: # ({0b5d26df-55309e9c})
##### LoadModule

O módulo a ser carregado na inicialização do server.
Os módulos são usados para estender a funcionalidade do server.
O módulo deve estar localizado no diretório especificado por LoadModulePath ou o caminho deve preceder o nome do módulo.
Se o caminho anterior for absoluto (começar com '/') então LoadModulePath será ignorado.<br>Formatos:<br>LoadModule=<module.so><br>LoadModule=<path/module.so><br>LoadModule=</abs\_path/module.so><br>É permitido incluir vários parâmetros LoadModule.

[comment]: # ({/0b5d26df-55309e9c})

[comment]: # ({530865a5-0c0c0723})
##### LoadModulePath

O caminho completo para o local dos módulos do server.
O padrão depende das opções de compilação.

[comment]: # ({/530865a5-0c0c0723})

[comment]: # ({ce9b40ca-c650f3c9})
##### LogFile
O nome do arquivo de registro.

Obrigatório: Sim, se LogType estiver definido como *file*; caso contrário, não

[comment]: # ({/ce9b40ca-c650f3c9})

[comment]: # ({21f561eb-9c05648a})
##### LogFileSize
O tamanho máximo do arquivo de registro em MB.<br>0 - desativa a rotação automática do registro.<br>*Nota*: Se o limite de tamanho do arquivo de log for atingido e a rotação de arquivos falhar, por qualquer motivo, o arquivo de log existente será truncado e iniciado novamente.

Padrão: `1`<br>
Intervalo: 0-1024<br>
Obrigatório: Sim, se LogType estiver definido como *file*; caso contrário, não

[comment]: # ({/21f561eb-9c05648a})

[comment]: # ({a42094ee-2f20d22f})
##### LogSlowQueries
Determina o tempo que uma consulta ao banco de dados pode levar antes de ser registrada em milissegundos.<br>0 - não registrar consultas lentas.<br>Essa opção é ativada a partir de DebugLevel=3.

Padrão: `0`<br>
Intervalo: 0-3600000

[comment]: # ({/a42094ee-2f20d22f})

[comment]: # ({5d1bf62c-926c45e2})
##### LogType
O tipo de saída de registro:<br>*file* - grava o registro no arquivo especificado pelo parâmetro LogFile;<br>*system* - grava o registro no syslog;<br>*console* - grava o registro na saída padrão.

Padrão: `file`

[comment]: # ({/5d1bf62c-926c45e2})

[comment]: # ({08cad744-809662b4})
##### MaxConcurrentChecksPerPoller

O número máximo de verificações assíncronas que podem ser executadas de uma vez por cada poller HTTP agent, poller agent ou poller SNMP.
Veja [StartHTTPAgentPollers](#starthttpagentpollers), [StartAgentPollers](#startagentpollers) e [StartSNMPPollers](#startsnmppollers).

Padrão: `1000`<br>
Intervalo: 1-1000

[comment]: # ({/08cad744-809662b4})

[comment]: # ({e1df1a38-124ae689})
##### MaxHousekeeperDelete

Não serão excluídas mais do que 'MaxHousekeeperDelete' linhas (correspondentes a \[tablename\], \[field\], \[value\]) por tarefa em um ciclo de housekeeping.<br>Se definido como 0, nenhum limite será usado.
Neste caso, você deve saber o que está fazendo para não sobrecarregar o banco de dados.**^[2](zabbix_server#footnotes)^**<br>Este parâmetro se aplica apenas à exclusão de dados deixados para trás por items já excluídos.

Padrão: `5000`<br>
Intervalo: 0-1000000

[comment]: # ({/e1df1a38-124ae689})

[comment]: # ({ed910468-9cfb79d4})
##### NodeAddress

IP ou nome do host com porta opcional para substituir como o frontend deve se conectar ao server.<br>Formato: \<address>\[:\<port>\]<br><br>Se o IP ou nome do host não for definido, o valor de ListenIP será usado.
Se ListenIP não for definido, o valor `localhost` será usado.<br>Se a porta não for definida, o valor de ListenPort será usado.
Se ListenPort não for definido, o valor `10051` será usado.<br><br>Esta opção pode ser substituída pelo endereço especificado na configuração do frontend.<br><br>Veja também: parâmetro [HANodeName](#hanodename); [Habilitando alta disponibilidade](/manual/concepts/server/ha#enabling-high-availability).

Padrão: `localhost:10051`

[comment]: # ({/ed910468-9cfb79d4})

[comment]: # ({70607c45-8153735c})
##### PidFile
Nome do arquivo PID.

Padrão: `/tmp/zabbix_server.pid`

[comment]: # ({/70607c45-8153735c})

[comment]: # ({c64dc750-b0d337ac})
##### ProblemHousekeepingFrequency
Determina a frequência com que o Zabbix excluirá os problemas de triggers excluídos, em segundos.

Padrão: `60`<br>
Faixa: 1-3600

[comment]: # ({/c64dc750-b0d337ac})

[comment]: # ({5f2750c1-b3642a43})
##### ProxyConfigFrequency

Determina com que frequência o Zabbix server envia dados de configuração para um Zabbix proxy em segundos.
Usado apenas para proxies em modo passivo.

Padrão: `10`<br>
Intervalo: 1-604800

[comment]: # ({/5f2750c1-b3642a43})

[comment]: # ({08d1c4dc-3bb5827f})
##### ProxyDataFrequency

Determina com que frequência o Zabbix server solicita dados históricos de um Zabbix proxy em segundos.
Usado apenas para proxies no modo passivo.

Padrão: `1`<br>
Intervalo: 1-3600

[comment]: # ({/08d1c4dc-3bb5827f})

[comment]: # ({dc7c58ce-7df5a0e9})
##### ServiceManagerSyncFrequency
Determina a frequência com que o Zabbix sincronizará a configuração de um gerenciador de serviços em segundos.

Padrão: `60`<br>
Faixa: 1-3600

[comment]: # ({/dc7c58ce-7df5a0e9})

[comment]: # ({155e90fa-8acd7e01})
##### SMSDevices

Uma lista de arquivos de modem separados por vírgulas permitidos para uso pelo Zabbix server.
Este parâmetro é suportado desde o Zabbix 7.0.0.
<br>O envio de SMS não é possível se este parâmetro não estiver definido.

Exemplo:

```default
SMSDevices=/dev/ttyUSB0,/dev/ttyUSB1
```

[comment]: # ({/155e90fa-8acd7e01})

[comment]: # ({45fb51c5-9c385986})
##### SNMPTrapperFile
Arquivo temporário usado para passar dados do daemon de interceptação SNMP para o servidor.<br>Deve ser o mesmo que em zabbix\_trap\_receiver.pl ou no arquivo de configuração SNMPTT.

Padrão: `/tmp/zabbix_traps.tmp`

[comment]: # ({/45fb51c5-9c385986})

[comment]: # ({d3999f18-cd750f09})
##### SocketDir
Diretório para armazenar os soquetes IPC usados pelos serviços internos do Zabbix.

Padrão: `/tmp`

[comment]: # ({/d3999f18-cd750f09})

[comment]: # ({b21ff1aa-bf3120f2})
##### SourceIP

Endereço IP de origem para:

-   conexões de saída para o proxy Zabbix e o agent Zabbix;
-   conexões sem agent (VMware, SSH, JMX, SNMP, Telnet e verificações simples);
-   conexões do agente HTTP;
-   solicitações HTTP JavaScript de item de script;
-   solicitações HTTP JavaScript de pré-processamento;
-   envio de e-mails de notificação (conexões com o servidor SMTP);
-   notificações webhook (conexões HTTP JavaScript);
-   conexões com o Vault

[comment]: # ({/b21ff1aa-bf3120f2})

[comment]: # ({4beb1f20-8edbdae2})
##### SSHKeyLocation
Localização das chaves públicas e privadas para verificações e ações de SSH.

[comment]: # ({/4beb1f20-8edbdae2})

[comment]: # ({b465011c-f14a0fc6})
##### SSLCertLocation
Localização dos arquivos de certificado do cliente SSL para autenticação do cliente.<br>Esse parâmetro é usado somente no monitoramento da Web.

[comment]: # ({/b465011c-f14a0fc6})

[comment]: # ({156e51d2-d38d629d})
##### SSLKeyLocation
Localização dos arquivos de chave privada SSL para autenticação do cliente.<br>Esse parâmetro é usado somente no monitoramento da Web.

[comment]: # ({/156e51d2-d38d629d})

[comment]: # ({6caec47b-d4ecaa9a})
##### SSLCALocation

Substitui o local dos arquivos da autoridade certificadora (CA) para verificação do certificado SSL do servidor.
Se não definido, o diretório do sistema será usado.<br>Observe que o valor deste parâmetro será definido como a opção libcurl CURLOPT\_CAPATH.
Para versões do libcurl anteriores à 7.42.0, isso só terá efeito se o libcurl tiver sido compilado para usar o OpenSSL.
Para mais informações, consulte a [página da web do cURL](http://curl.haxx.se/libcurl/c/CURLOPT_CAPATH.html).<br>Este parâmetro é usado no monitoramento web e na autenticação SMTP.

[comment]: # ({/6caec47b-d4ecaa9a})

[comment]: # ({b88b4413-206670d7})
##### StartAgentPollers

O número de instâncias pré-forked dos [pollers](/manual/concepts/server#server_process_types_and_threads) de agent do Zabbix.
Veja [MaxConcurrentChecksPerPoller](#maxconcurrentchecksperpoller).

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/b88b4413-206670d7})

[comment]: # ({1f3cbbdb-49587d38})
##### StartAlerters

O número de instâncias pré-forked de [alerters](/manual/concepts/server#server_process_types_and_threads).

Padrão: `3`<br>
Intervalo: 1-100

[comment]: # ({/1f3cbbdb-49587d38})

[comment]: # ({27daec2e-3a5cd4ee})
##### StartBrowserPollers

O número de instâncias pré-forked de [pollers](/manual/concepts/server#server_process_types_and_threads) de item de navegador.

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/27daec2e-3a5cd4ee})

[comment]: # ({513bbcb8-4404a76d})
##### StartConnectors

O número de instâncias pré-forked de [conector workers](/manual/concepts/server#server_process_types_and_threads).
O processo de gerenciamento de conector é iniciado automaticamente quando um conector worker é iniciado.

Padrão: `0`<br>
Intervalo: 0-1000

[comment]: # ({/513bbcb8-4404a76d})

[comment]: # ({525e91e2-25c85aff})
##### StartDBSyncers

O número de instâncias pré-forked de [history syncers](/manual/concepts/server#server_process_types_and_threads).<br>*Nota*: Tenha cuidado ao alterar este valor, aumentá-lo pode causar mais problemas do que benefícios.
Em termos gerais, o valor padrão deve ser suficiente para lidar com até 4000 NVPS.

Padrão: `4`<br>
Intervalo: 1-100

[comment]: # ({/525e91e2-25c85aff})

[comment]: # ({64151046-40a86c5a})
##### StartDiscoverers

O número de instâncias pré-forked de [discovery workers](/manual/concepts/server#server_process_types_and_threads)**^[1](zabbix_server#footnotes)^**.

Padrão: `5`<br>
Intervalo: 0-1000

[comment]: # ({/64151046-40a86c5a})

[comment]: # ({4a3e32ff-5a8be3fd})
##### StartEscalators

O número de instâncias pré-forked de [escalators](/manual/concepts/server#server_process_types_and_threads).

Padrão: `1`<br>
Intervalo: 1-100

[comment]: # ({/4a3e32ff-5a8be3fd})

[comment]: # ({cca6b91b-97ad4fb5})
##### StartHistoryPollers

O número de instâncias pré-forked de [history pollers](/manual/concepts/server#server_process_types_and_threads).<br>Necessário apenas para verificações calculadas.

Padrão: `5`<br>
Intervalo: 0-1000

[comment]: # ({/cca6b91b-97ad4fb5})

[comment]: # ({daebd23a-bef8767a})
##### StartHTTPAgentPollers

O número de instâncias pré-forked de HTTP agent [pollers](/manual/concepts/server#server_process_types_and_threads).
Veja [MaxConcurrentChecksPerPoller](#maxconcurrentchecksperpoller).

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/daebd23a-bef8767a})

[comment]: # ({3e393675-565030c6})
##### StartHTTPPollers

O número de instâncias pré-forked de [HTTP pollers](/manual/concepts/server#server_process_types_and_threads)**^[1](zabbix_server#footnotes)^**.

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/3e393675-565030c6})

[comment]: # ({c9d902b7-70082588})
##### StartIPMIPollers

O número de instâncias pré-forked de [IPMI pollers](/manual/concepts/server#server_process_types_and_threads).

Padrão: `0`<br>
Intervalo: 0-1000

[comment]: # ({/c9d902b7-70082588})

[comment]: # ({474a8c80-5dbd1f62})
##### StartJavaPollers

O número de instâncias pré-forked de [Java pollers](/manual/concepts/server#server_process_types_and_threads)**^[1](zabbix_server#footnotes)^**.

Padrão: `0`<br>
Intervalo: 0-1000

[comment]: # ({/474a8c80-5dbd1f62})

[comment]: # ({0935a1b4-d9d80e3e})
##### StartLLDProcessors

O número de instâncias pré-criadas de [workers](/manual/concepts/server#server_process_types_and_threads) de descoberta de baixo nível (LLD)**^[1](zabbix_server#footnotes)^**.<br>O processo de gerenciamento de LLD é iniciado automaticamente quando um worker de LLD é iniciado.

Padrão: `2`<br>
Intervalo: 1-100

[comment]: # ({/0935a1b4-d9d80e3e})

[comment]: # ({b609065d-79d5cf2e})
##### StartODBCPollers

O número de instâncias pré-forked de [ODBC pollers](/manual/concepts/server#server_process_types_and_threads)**^[1](zabbix_server#footnotes)^**.

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/b609065d-79d5cf2e})

[comment]: # ({3fc7678d-e788444b})
##### StartPingers

O número de instâncias pré-criadas de [ICMP pingers](/manual/concepts/server#server_process_types_and_threads)**^[1](zabbix_server#footnotes)^**.

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/3fc7678d-e788444b})

[comment]: # ({1db13f8f-a12742d5})
##### StartPollersUnreachable

O número de instâncias pré-forked de [pollers para hosts inalcançáveis](/manual/concepts/server#server_process_types_and_threads) (incluindo IPMI e Java)**^[1](zabbix_server#footnotes)^**.<br>Pelo menos um poller para hosts inalcançáveis deve estar em execução se pollers regulares, IPMI ou Java forem iniciados.

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/1db13f8f-a12742d5})

[comment]: # ({3d73d806-5a731224})
##### StartPollers

O número de instâncias pré-forked de [pollers](/manual/concepts/server#server_process_types_and_threads)**^[1](zabbix_server#footnotes)^**.

Padrão: `5`<br>
Intervalo: 0-1000

[comment]: # ({/3d73d806-5a731224})

[comment]: # ({b1e07c54-bdcb0d21})
##### StartPreprocessors

O número de instâncias pré-iniciadas de threads de [worker](/manual/concepts/server#server_process_types_and_threads) de pré-processamento deve ser definido para não menos do que a contagem de núcleos de CPU disponíveis.
Mais workers devem ser definidos se o pré-processamento não for limitado pela CPU e tiver muitas solicitações de rede.

Padrão: `16` (antes do Zabbix 7.0.6: `3`)<br>
Intervalo: 1-1000

[comment]: # ({/b1e07c54-bdcb0d21})

[comment]: # ({088fd7f6-d6d62537})
##### StartProxyPollers

O número de instâncias pré-forked de [pollers para proxies passivos](/manual/concepts/server#server_process_types_and_threads)**^[1](zabbix_server#footnotes)^**.

Padrão: `1`<br>
Intervalo: 0-250

[comment]: # ({/088fd7f6-d6d62537})

[comment]: # ({6526015e-469b0927})
##### StartReportWriters

O número de instâncias pré-forked de [report writers](/manual/concepts/server#server_process_types_and_threads).<br>Se definido como 0, a geração de relatórios agendada é desabilitada.<br>O processo do gerenciador de relatórios é iniciado automaticamente quando um report writer é iniciado.

Padrão: `0`<br>
Intervalo: 0-100

[comment]: # ({/6526015e-469b0927})

[comment]: # ({77dc64ae-95051e96})
##### StartSNMPPollers

O número de instâncias pré-forked de SNMP [pollers](/manual/concepts/server#server_process_types_and_threads).
Veja [MaxConcurrentChecksPerPoller](#maxconcurrentchecksperpoller).

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/77dc64ae-95051e96})

[comment]: # ({52d4d3c3-9cccc249})
##### StartSNMPTrapper

Se definido como 1, um processo [SNMP trapper](/manual/concepts/server#server_process_types_and_threads) será iniciado.

Padrão: `0`<br>
Intervalo: 0-1

[comment]: # ({/52d4d3c3-9cccc249})

[comment]: # ({e5ece10c-f1f30b44})
##### StartTimers

O número de instâncias pré-forked de [timers](/manual/concepts/server#server_process_types_and_threads).<br>Timers processam períodos de manutenção.

Padrão: `1`<br>
Intervalo: 1-1000

[comment]: # ({/e5ece10c-f1f30b44})

[comment]: # ({d9dc2772-368a443a})
##### StartTrappers

O número de instâncias pré-criadas de [trappers](/manual/concepts/server#server_process_types_and_threads)**^[1](zabbix_server#footnotes)^**.<br>Trappers aceitam conexões recebidas do Zabbix sender, agents ativos e proxies ativos.

Padrão: `5`<br>
Intervalo: 0-1000

[comment]: # ({/d9dc2772-368a443a})

[comment]: # ({2dcedecb-16e17139})
##### StartVMwareCollectors

O número de instâncias pré-forked do [coletor VMware](/manual/concepts/server#server_process_types_and_threads).

Padrão: `0`<br>
Intervalo: 0-250

[comment]: # ({/2dcedecb-16e17139})

[comment]: # ({ef3014a4-0da7c397})
##### StatsAllowedIP

Uma lista de endereços IP separados por vírgula, opcionalmente na notação CIDR, ou nomes DNS de instâncias Zabbix externas.
A solicitação de estatísticas será aceita apenas dos endereços listados aqui.
Se este parâmetro não for definido, nenhuma solicitação de estatísticas será aceita.<br>Se o suporte a IPv6 estiver habilitado, então '127.0.0.1', '::127.0.0.1', '::ffff:127.0.0.1' são tratados igualmente e '::/0' permitirá qualquer endereço IPv4 ou IPv6.
'0.0.0.0/0' pode ser usado para permitir qualquer endereço IPv4.

Exemplo:

```default
StatsAllowedIP=127.0.0.1,192.168.1.0/24,::1,2001:db8::/32,zabbix.example.com
```

[comment]: # ({/ef3014a4-0da7c397})

[comment]: # ({bb3932c0-db780aaa})
##### Timeout

Especifica quanto tempo esperar (em segundos) para estabelecer conexão e trocar dados com o proxy, agent, serviço web do Zabbix e verificações SNMP legadas (número único de OID ou string).<br>

Este parâmetro define a duração para várias operações de comunicação:

-   execução de comandos remotos no agent Zabbix
-   execução de comandos SSH/Telnet
-   solicitações ao serviço web do Zabbix
-   tempo limite de comunicação para solicitação de teste de tipo de mídia e o método `history.push`
-   reagendamento de items quando uma interface IPMI se torna indisponível
-   envio de resposta ao proxy Zabbix ao falhar na troca de dados devido a problemas de direitos ou criptografia
-   prazo para sockets IPC assíncronos e opções de controle em tempo de execução
-   conexões JMX
-   obtenção de estatísticas de um proxy ou server Zabbix remoto
-   envio de respostas para o frontend Zabbix
-   solicitações DNS do poller assíncrono
-   resposta para heartbeat de verificação ativa
-   recuperação de dados (valores) do agent Zabbix de agents ativos
-   recuperação de dados do Zabbix sender
-   resposta quando o trapper falha ao processar uma solicitação
-   envio da lista de verificações ativas para o agent Zabbix

Este timeout **não** será usado para aquelas verificações que possuem configurações de [timeout flexível](/manual/config/items/item#item-timeout) configuradas no frontend (em nível global, proxy ou por item).
Por exemplo, items SNMP `walk[OID]` e `get[OID]` usam o timeout configurado no frontend; verificações SNMP legadas ainda usam o valor de timeout do server.

Padrão: `3`<br>
Intervalo: 1-30

[comment]: # ({/bb3932c0-db780aaa})

[comment]: # ({ab7b9064-68df390b})
##### TLSCAFile
O nome completo do caminho de um arquivo que contém os certificados da(s) CA(s) de nível superior para verificação de certificados de pares, usados para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/ab7b9064-68df390b})

[comment]: # ({17bd8bac-24534d6d})
##### TLSCertFile
O nome completo do caminho de um arquivo que contém o certificado do servidor ou a cadeia de certificados, usado para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/17bd8bac-24534d6d})

[comment]: # ({84033417-0c9251b8})
##### TLSCipherAll

A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2).
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.

Exemplo:

```default
TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
```

[comment]: # ({/84033417-0c9251b8})

[comment]: # ({f7176746-74bef172})
##### TLSCipherAll13

A string de cifra para OpenSSL 1.1.1 ou mais recente em TLS 1.3.
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.

Exemplo para GnuTLS: 

```default
NONE:+VERS-TLS1.2:+ECDHE-RSA:+RSA:+ECDHE-PSK:+PSK:+AES-128-GCM:+AES-128-CBC:+AEAD:+SHA256:+SHA1:+CURVE-ALL:+COMP-NULL::+SIGN-ALL:+CTYPE-X.509
```

Exemplo para OpenSSL: 

```default
EECDH+aRSA+AES128:RSA+aRSA+AES128:kECDHEPSK+AES128:kPSK+AES128
```

[comment]: # ({/f7176746-74bef172})

[comment]: # ({00c9e2e3-a0eeb337})
##### TLSCipherCert

A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2).
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.

Exemplo para GnuTLS:

```default
NONE:+VERS-TLS1.2:+ECDHE-RSA:+RSA:+AES-128-GCM:+AES-128-CBC:+AEAD:+SHA256:+SHA1:+CURVE-ALL:+COMP-NULL:+SIGN-ALL:+CTYPE-X.509
```

Exemplo para OpenSSL:

```default
EECDH+aRSA+AES128:RSA+aRSA+AES128
```

[comment]: # ({/00c9e2e3-a0eeb337})

[comment]: # ({fdf185a8-07722feb})
##### TLSCipherCert13

A string de cifra para OpenSSL 1.1.1 ou mais recente em TLS 1.3.
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.

[comment]: # ({/fdf185a8-07722feb})

[comment]: # ({c201c168-b3e6744e})
##### TLSCipherPSK

A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2).
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.

Exemplo para GnuTLS: 

```default
NONE:+VERS-TLS1.2:+ECDHE-PSK:+PSK:+AES-128-GCM:+AES-128-CBC:+AEAD:+SHA256:+SHA1:+CURVE-ALL:+COMP-NULL:+SIGN-ALL
```

Exemplo para OpenSSL: 

```default
kECDHEPSK+AES128:kPSK+AES128
```

[comment]: # ({/c201c168-b3e6744e})

[comment]: # ({c74deda4-a67b06d2})
##### TLSCipherPSK13

A string de cifra para OpenSSL 1.1.1 ou mais recente em TLS 1.3.
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.

Exemplo:

```default
TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
```

[comment]: # ({/c74deda4-a67b06d2})

[comment]: # ({86c3fae2-7b53bee4})
##### TLSCRLFile

O caminho completo de um arquivo contendo certificados revogados.
Este parâmetro é usado para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/86c3fae2-7b53bee4})

[comment]: # ({8267f910-e236df69})
##### TLSKeyFile
O nome completo do caminho de um arquivo que contém a chave privada do servidor, usada para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/8267f910-e236df69})

[comment]: # ({ddb80460-0b008346})
##### TmpDir
O diretório temporário.

Padrão: `/tmp`

[comment]: # ({/ddb80460-0b008346})

[comment]: # ({4251440b-621f6e9f})
##### TrapperTimeout

Especifica o tempo limite em segundos para:

-   recuperação de dados históricos do proxy Zabbix;
-   envio de dados de configuração para o proxy Zabbix;
-   execução de script global ou execução de comando remoto no server Zabbix.

Padrão: `300`<br>
Intervalo: 1-300

[comment]: # ({/4251440b-621f6e9f})

[comment]: # ({d4dbd0ad-02c73c1a})
##### TrendCacheSize
O tamanho do cache de tendências, em bytes.<br>O tamanho da memória compartilhada para armazenar dados de tendências.

Padrão: `4M`<br>
Intervalo: 128K-2G

[comment]: # ({/d4dbd0ad-02c73c1a})

[comment]: # ({9ce42d11-5eeafa8d})
##### TrendFunctionCacheSize
O tamanho do cache da função de tendência, em bytes.<br>O tamanho da memória compartilhada para armazenar em cache os dados calculados da função de tendência.

Padrão: `4M`<br>
Intervalo: 128K-2G

[comment]: # ({/9ce42d11-5eeafa8d})

[comment]: # ({bc096e2b-f61cf9e1})
##### UnavailableDelay

Determina com que frequência o host é verificado quanto à disponibilidade durante o período de [indisponibilidade](/manual/appendix/items/unreachability#unavailable-interface), em segundos.

Padrão: `60`<br>
Intervalo: 1-3600

[comment]: # ({/bc096e2b-f61cf9e1})

[comment]: # ({d01b541d-98b994ea})
##### UnreachableDelay

Determina com que frequência o host é verificado quanto à disponibilidade durante o período de [inacessibilidade](/manual/appendix/items/unreachability#unreachable-interface), em segundos.

Padrão: `15`<br>
Intervalo: 1-3600

[comment]: # ({/d01b541d-98b994ea})

[comment]: # ({b96c5244-df350752})
##### UnreachablePeriod

Determina após quantos segundos de [inacessibilidade](/manual/appendix/items/unreachability#unreachable-interface) trata um host como indisponível.

Padrão: `45`<br>
Intervalo: 1-3600

[comment]: # ({/b96c5244-df350752})

[comment]: # ({ee4ad0a4-a9a2ec9d})
##### Usuário
Reduz os privilégios de um usuário específico existente no sistema.<br>Só terá efeito se for executado como "root" e se AllowRoot estiver desativado.

Padrão: `zabbix`

[comment]: # ({/ee4ad0a4-a9a2ec9d})

[comment]: # ({e75cbec4-20ddb562})
##### ValueCacheSize
O tamanho do cache de valores do histórico, em bytes.<br>O tamanho da memória compartilhada para armazenar em cache as solicitações de dados do histórico do item.<br>A configuração como 0 desativa o cache de valores (não recomendado).<br>Quando o cache de valores esgota a memória compartilhada, uma mensagem de aviso é gravada no log do servidor a cada 5 minutos.

Padrão: `8M`<br>
Intervalo: 0,128K-64G

[comment]: # ({/e75cbec4-20ddb562})

[comment]: # ({7c856e0c-35521bcc})
##### Cofre
Especifica o provedor do cofre:<br>*HashiCorp* - HashiCorp KV Secrets Engine versão 2<br>*CyberArk* - CyberArk Central Credential Provider<br>Deve corresponder ao provedor do cofre definido no frontend.

Padrão: `HashiCorp`

[comment]: # ({/7c856e0c-35521bcc})

[comment]: # ({2d9608b6-664924ee})
##### VaultDBPath

Caminho ou consulta do Vault, dependendo do Vault, de onde as credenciais para o banco de dados serão recuperadas pelas chaves.

As chaves usadas para [HashiCorp](/manual/config/secrets/hashicorp#retrieving-database-credentials) são 'password' e 'username'.

Exemplo de caminho com VaultPrefix=/v1/secret/data/zabbix/:

```default
database
```

Exemplo de caminho sem VaultPrefix:

```default
secret/zabbix/database
```

As chaves usadas para [CyberArk](/manual/config/secrets/cyberark#database-credentials) são 'Content' e 'UserName'.

Exemplo:

```default
AppID=zabbix_server&Query=Safe=passwordSafe;Object=zabbix_server_database
```

Esta opção só pode ser usada se DBUser e DBPassword não estiverem especificados.

[comment]: # ({/2d9608b6-664924ee})

[comment]: # ({c5f9e38e-2f778b45})
##### VaultPrefix

Um prefixo personalizado para o caminho ou consulta do Vault, dependendo do Vault.
Os padrões mais adequados serão usados se não especificado.<br>Observe que 'data' é automaticamente anexado após o ponto de montagem para HashiCorp se VaultPrefix não for especificado.

Exemplo de prefixo para Hashicorp: 

```default
v1/secret/data/zabbix/
```

Exemplo de prefixo para Cyberark: 

```default
/AIMWebService/api/Accounts?
```

[comment]: # ({/c5f9e38e-2f778b45})

[comment]: # ({2162f35c-778803e5})
##### VaultTLSCertFile

O nome do arquivo de certificado SSL usado para autenticação do cliente.<br> O arquivo de certificado deve estar no formato PEM1.<br> Se o arquivo de certificado também contiver a chave privada, deixe o campo do arquivo de chave SSL vazio.<br> O diretório que contém este arquivo é especificado pelo parâmetro de configuração SSLCertLocation.<br>Esta opção pode ser omitida, mas é recomendada para o cofre CyberArkCCP.

[comment]: # ({/2162f35c-778803e5})

[comment]: # ({e8e87e65-755d874e})
##### VaultTLSKeyFile
O nome do arquivo de chave privada SSL usado para autenticação do cliente. <br> O arquivo de chave privada deve estar no formato PEM1. <br> O diretório que contém esse arquivo é especificado pelo parâmetro de configuração SSLKeyLocation. <br>Essa opção pode ser omitida, mas é recomendada para o cofre do CyberArkCCP.

[comment]: # ({/e8e87e65-755d874e})

[comment]: # ({30558bb7-cc25a6c8})
##### VaultToken
O token de autenticação do HashiCorp Vault que deveria ter sido gerado exclusivamente para o servidor Zabbix com permissão somente de leitura para os caminhos especificados em [Vault macros](/manual/config/macros/user_macros#configuration) e permissão somente de leitura para o caminho especificado no parâmetro de configuração opcional VaultDBPath.<br>É um erro se VaultToken e a variável de ambiente VAULT\_TOKEN forem definidas ao mesmo tempo.

Obrigatório: Sim, se o Vault estiver definido como *HashiCorp*; caso contrário, não

[comment]: # ({/30558bb7-cc25a6c8})

[comment]: # ({b24241d5-f46a0763})
##### VaultURL

A URL HTTP\[S\] do servidor Vault.
O diretório de certificados CA do sistema será usado se SSLCALocation não for especificado.

Padrão: `https://127.0.0.1:8200`

[comment]: # ({/b24241d5-f46a0763})

[comment]: # ({141b81e3-854dfe73})
##### VMwareCacheSize
O tamanho da memória compartilhada para armazenar dados do VMware.<br>Uma verificação interna do VMware zabbix\[vmware,buffer,...\] pode ser usada para monitorar o uso do cache do VMware (consulte [Internal checks](/manual/config/items/itemtypes/internal)).<br>Observe que a memória compartilhada não é alocada se não houver instâncias do coletor do VMware configuradas para iniciar.

Padrão: `8M`<br>
Intervalo: 256K-2G

[comment]: # ({/141b81e3-854dfe73})

[comment]: # ({fefd3f8c-2a646d43})
##### VMwareFrequency
O atraso, em segundos, entre a coleta de dados de um único serviço da VMware.<br>Esse atraso deve ser definido como o menor intervalo de atualização de qualquer item de monitoramento da VMware.

Padrão: `60`<br>
Intervalo: 10-86400

[comment]: # ({/fefd3f8c-2a646d43})

[comment]: # ({a5ec3359-cf5957ec})
##### VMwarePerfFrequency

O atraso em segundos entre a recuperação das estatísticas do contador de desempenho de um único serviço VMware.
Esse atraso deve ser definido para o menor intervalo de atualização de qualquer [item](/manual/vm_monitoring/vmware_keys#footnotes) de monitoramento VMware que use contadores de desempenho VMware.

Padrão: `60`<br>
Intervalo: 10-86400

[comment]: # ({/a5ec3359-cf5957ec})

[comment]: # ({80852117-eefd2428})
##### VMwareTimeout
O número máximo de segundos que um coletor vmware aguardará por uma resposta do serviço VMware (hipervisor vCenter ou ESX).

Padrão: `10`<br>
Intervalo: 1-300

[comment]: # ({/80852117-eefd2428})

[comment]: # ({14cfbe93-738954e5})
##### WebServiceURL

A URL HTTP\[S\] para o serviço web do Zabbix no formato `http[s]://host:port/report`.

Exemplo:

```default
WebServiceURL=http://localhost:10053/report
```

Observação: o esquema (`http://`) pode ser omitido apenas para conexões sem TLS (HTTP); se o TLS estiver configurado, `https://` deve ser usado.

[comment]: # ({/14cfbe93-738954e5})

[comment]: # ({3695d80b-56fee0e5})
##### WebDriverURL

URL HTTP\[S\] da interface WebDriver.

Exemplo (usado com o Selenium WebDriver standalone server):

```default
WebDriverURL=http://localhost:4444
```

[comment]: # ({/3695d80b-56fee0e5})

[comment]: # ({9e165b65-2ab44494})
#### Notas de rodapé

^**1**^ Observe que muitos processos de coleta de dados (pollers, unreachable pollers, ODBC pollers, HTTP pollers, Java pollers, pingers, trappers, proxypollers) juntamente com o IPMI manager, SNMP trapper, preprocessing workers e discovery workers podem esgotar o limite de descritores de arquivos por processo para o preprocessing manager.

::: notewarning
Esgotar o limite de descritores de arquivos fará com que o Zabbix server pare, normalmente logo após a inicialização, mas às vezes pode demorar mais.
Para evitar esses problemas, revise o [arquivo de configuração do Zabbix server](/manual/appendix/config/zabbix_server) para otimizar o número de verificações e processos simultâneos.
Além disso, se necessário, certifique-se de que o limite de descritores de arquivos esteja definido suficientemente alto, verificando e ajustando os limites do sistema.
:::

^**2**^ Quando muitos items são excluídos, isso aumenta a carga no banco de dados, porque o housekeeper precisará remover todos os dados de histórico que esses items possuíam.
Por exemplo, se precisarmos remover apenas 1 protótipo de item do template, mas esse template está vinculado a 50 hosts e para cada host o protótipo é expandido para 100 items reais, 5000 items no total terão que ser removidos (1\*50\*100).
Se 500 for definido para MaxHousekeeperDelete (MaxHousekeeperDelete=500), o processo housekeeper terá que remover até 2500000 valores (5000\*500) dos items excluídos das tabelas de histórico e tendências em um ciclo.

^**3**^ DBSocket e DBPort são mutuamente exclusivos na configuração do server.
Especifique apenas um ou deixe ambos indefinidos.

[comment]: # ({/9e165b65-2ab44494})

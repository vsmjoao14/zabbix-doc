[comment]: # attributes: notoc

[comment]: # ({4963afdf-4963afdf})
# 6 Agente Zabbix 2 (Windows)

[comment]: # ({/4963afdf-4963afdf})

[comment]: # ({9907985f-9fe069f9})
### Visão geral

O Zabbix agent 2 é uma nova geração do Zabbix agent e pode ser usado no lugar do Zabbix agent.

Os parâmetros suportados pelo arquivo de configuração do Zabbix agent 2 para Windows (zabbix\_agent2.conf) estão listados nesta seção.

Os parâmetros são listados sem informações adicionais.
Clique no parâmetro para ver os detalhes completos.

|Parâmetro|Descrição|
|--|--------|
|[Alias](#alias)|Define um alias para uma chave de item.|
|[AllowKey](#allowkey)|Permite a execução das chaves de item que correspondem a um padrão.|
|[BufferSend](#buffersend)|Não manter dados por mais de N segundos no buffer.|
|[BufferSize](#buffersize)|O número máximo de valores no buffer de memória.|
|[ControlSocket](#controlsocket)|O socket de controle, usado para enviar comandos em tempo de execução com a opção '-R'.|
|[DebugLevel](#debuglevel)|O nível de debug.|
|[DenyKey](#denykey)|Nega a execução das chaves de item que correspondem a um padrão.|
|[EnablePersistentBuffer](#enablepersistentbuffer)|Habilita o uso de armazenamento persistente local para itens ativos.|
|[ForceActiveChecksOnStart](#forceactivechecksonstart)|Executa checagens ativas imediatamente após o reinício para a primeira configuração recebida.|
|[HeartbeatFrequency](#heartbeatfrequency)|A frequência das mensagens de heartbeat em segundos.|
|[HostInterface](#hostinterface)|Um parâmetro opcional que define a interface do host.|
|[HostInterfaceItem](#hostinterfaceitem)|Um parâmetro opcional que define um item usado para obter a interface do host.|
|[HostMetadata](#hostmetadata)|Um parâmetro opcional que define os metadados do host.|
|[HostMetadataItem](#hostmetadataitem)|Um parâmetro opcional que define um item do Zabbix agent usado para obter os metadados do host.|
|[Hostname](#hostname)|Um parâmetro opcional que define o nome do host.|
|[HostnameItem](#hostnameitem)|Um parâmetro opcional que define um item do Zabbix agent usado para obter o nome do host.|
|[Include](#include)|Você pode incluir arquivos individuais ou todos os arquivos em um diretório no arquivo de configuração.|
|[ListenIP](#listenip)|Uma lista de endereços IP separados por vírgula nos quais o agent deve escutar.|
|[ListenPort](#listenport)|O agent irá escutar nesta porta por conexões do server.|
|[LogFile](#logfile)|O nome do arquivo de log.|
|[LogFileSize](#logfilesize)|O tamanho máximo do arquivo de log.|
|[LogType](#logtype)|O tipo de saída do log.|
|[PersistentBufferFile](#persistentbufferfile)|O arquivo onde o Zabbix agent 2 deve manter o banco de dados SQLite.|
|[PersistentBufferPeriod](#persistentbufferperiod)|O período de tempo pelo qual os dados devem ser armazenados quando não houver conexão com o server ou proxy.|
|[Plugins.<PluginName>.System.Capacity](#plugins.systemcapacity)|O limite de checagens por plugin que podem ser executadas ao mesmo tempo.|
|[Plugins.Log.MaxLinesPerSecond](#plugins.log.maxlinespersecond)|O número máximo de novas linhas que o agent enviará por segundo para o Zabbix server ou proxy ao processar checagens ativas 'log' e 'logrt'.|
|[Plugins.SystemRun.LogRemoteCommands](#plugins.systemrun.logremotecommands)|Habilita o registro dos comandos shell executados como avisos.|
|[PluginSocket](#pluginsocket)|O caminho para o socket UNIX para comunicações de plugins carregáveis.|
|[PluginTimeout](#plugintimeout)|O tempo limite para conexões com plugins carregáveis, em segundos.|
|[PerfCounter](#perfcounter)|Define um novo parâmetro <parameter\_name> que é o valor médio para o contador de desempenho do sistema <perf\_counter\_path> para o período de tempo especificado <period> (em segundos).|
|[PerfCounterEn](#perfcounteren)|Define um novo parâmetro <parameter\_name> que é o valor médio para o contador de desempenho do sistema <perf\_counter\_path> para o período de tempo especificado <period> (em segundos). Em comparação com PerfCounter, os caminhos perfcounter devem estar em inglês.|
|[RefreshActiveChecks](#refreshactivechecks)|Com que frequência a lista de checagens ativas é atualizada.|
|[Server](#server)|Uma lista de endereços IP separados por vírgula, opcionalmente em notação CIDR, ou nomes DNS dos Zabbix servers e Zabbix proxies.|
|[ServerActive](#serveractive)|O endereço do Zabbix server/proxy ou configuração de cluster para obter checagens ativas.|
|[SourceIP](#sourceip)|O endereço IP de origem.|
|[StatusPort](#statusport)|Se definido, o agent irá escutar nesta porta por requisições de status HTTP (http://localhost:<port>/status).|
|[Timeout](#timeout)|Especifica quanto tempo esperar (em segundos) para estabelecer conexão e trocar dados com o Zabbix proxy ou server.|
|[TLSAccept](#tlsaccept)|Quais conexões de entrada aceitar.|
|[TLSCAFile](#tlscafile)|O caminho completo de um arquivo contendo os certificados CA(s) de nível superior para verificação de certificado de peer, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSCertFile](#tlscertfile)|O caminho completo de um arquivo contendo o certificado do agent ou cadeia de certificados, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSCipherAll13](#tlscipherall13)|A string de cifra do OpenSSL (TLS 1.3). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.|
|[TLSCipherCert13](#tlsciphercert13)|A string de cifra do OpenSSL (TLS 1.3). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.|
|[TLSCipherPSK13](#tlscipherpsk13)|A string de cifra do OpenSSL (TLS 1.3). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.|
|[TLSConnect](#tlsconnect)|Como o agent deve se conectar ao Zabbix server ou proxy.|
|[TLSCRLFile](#tlscrlfile)|O caminho completo de um arquivo contendo certificados revogados. Este parâmetro é usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSKeyFile](#tlskeyfile)|O caminho completo de um arquivo contendo a chave privada do agent, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSPSKFile](#tlspskfile)|O caminho completo de um arquivo contendo a chave pré-compartilhada do agent, usado para comunicações criptografadas com o Zabbix server.|
|[TLSPSKIdentity](#tlspskidentity)|A string de identidade da chave pré-compartilhada, usada para comunicações criptografadas com o Zabbix server.|
|[TLSServerCertIssuer](#tlsservercertissuer)|O emissor do certificado do server (proxy) permitido.|
|[TLSServerCertSubject](#tlsservercertsubject)|O assunto do certificado do server (proxy) permitido.|
|[UnsafeUserParameters](#unsafeuserparameters)|Permite que todos os caracteres sejam passados como argumentos para parâmetros definidos pelo usuário.|
|[UserParameter](#userparameter)|Um parâmetro definido pelo usuário para monitorar.|
|[UserParameterDir](#userparameterdir)|O caminho de busca padrão para comandos UserParameter.|

Todos os parâmetros são não obrigatórios, a menos que explicitamente declarado que o parâmetro é obrigatório.

Observe que:

-   Os valores padrão refletem os padrões do processo, não os valores nos arquivos de configuração fornecidos;
-   O Zabbix suporta arquivos de configuração apenas na codificação UTF-8 sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark);
-   Comentários iniciados com "\#" são suportados apenas no início da linha.
<br>

[comment]: # ({/9907985f-9fe069f9})

[comment]: # ({8085875f-324d4c30})
### Detalhes do parâmetro

[comment]: # ({/8085875f-324d4c30})

[comment]: # ({0e8f6372-fa6993fd})
##### Alias

Define um alias para uma chave de item.
Pode ser usado para substituir uma chave de item longa e complexa por uma mais curta e simples.<br>
Vários parâmetros *Alias* podem estar presentes.
Não são permitidos vários parâmetros com a mesma chave *Alias*.<br>
Chaves *Alias* diferentes podem referenciar a mesma chave de item.<br>
Aliases podem ser usados em *HostMetadataItem*, mas não no parâmetro *HostnameItem*.

Exemplo 1: Recuperando o uso do arquivo de paginação em porcentagem do server.

```default
Alias=pg_usage:perf_counter[\Paging File(_Total)\% Usage]
```

Agora a chave abreviada **pg_usage** pode ser usada para recuperar dados.

Exemplo 2: Obtendo a carga da CPU com parâmetros padrão e personalizados.

```default
Alias=cpu.load:system.cpu.load
Alias=cpu.load[*]:system.cpu.load[*]
```

Isso permite usar a chave **cpu.load** para obter a carga da CPU com parâmetros padrão, bem como usar **cpu.load[percpu,avg15]** para obter dados específicos sobre a carga da CPU.

Exemplo 3: Executando várias regras de [descoberta de baixo nível](/manual/discovery/low_level_discovery) processando os mesmos itens de descoberta.

```default
Alias=vfs.fs.discovery[*]:vfs.fs.discovery
```

Agora é possível configurar várias regras de descoberta usando **vfs.fs.discovery** com parâmetros diferentes para cada regra, por exemplo, **vfs.fs.discovery[foo]**, **vfs.fs.discovery[bar]**, etc.

[comment]: # ({/0e8f6372-fa6993fd})

[comment]: # ({3ed0c834-e05b8a23})
##### AllowKey

Permite a execução de chaves de item que correspondam a um padrão.
O padrão da chave é uma expressão curinga que suporta o caractere "\*" para corresponder a qualquer número de quaisquer caracteres.<br>Várias regras de correspondência de chaves podem ser definidas em combinação com DenyKey.
Os parâmetros são processados um a um de acordo com a ordem de aparição.
Veja também: [Restringindo verificações do agent](/manual/config/items/restrict_checks).

[comment]: # ({/3ed0c834-e05b8a23})

[comment]: # ({fc56d912-5d573779})
##### BufferSend

O intervalo de tempo em segundos que determina a frequência com que os valores são enviados do buffer para o servidor Zabbix.<br>Observe que, se o buffer estiver cheio, os dados serão enviados mais cedo.

Padrão: `5`<br>
Intervalo: 1-3600

[comment]: # ({/fc56d912-5d573779})

[comment]: # ({bd027b5f-adbf2018})
##### BufferSize

O número máximo de valores no buffer de memória.
O agent enviará todos os dados coletados para o Zabbix server ou proxy se o buffer estiver cheio.<br>Este parâmetro só deve ser usado se o buffer persistente estiver desabilitado (*EnablePersistentBuffer=0*).

Padrão: `1000`<br>
Intervalo: 2-65535

[comment]: # ({/bd027b5f-adbf2018})

[comment]: # ({78069119-dee4d084})
##### ControlSocket

O soquete de controle, usado para enviar comandos de tempo de execução com a opção '-R'.

Padrão: `\\.\pipe\agent.sock`

[comment]: # ({/78069119-dee4d084})

[comment]: # ({9c071f70-74594585})
##### DebugLevel

Especifique o nível de depuração:<br>*0* - informações básicas sobre a inicialização e a interrupção dos processos do Zabbix<br>*1* - informações críticas;<br>*2* - informações sobre erros;<br>*3* - avisos;<br>*4* - para depuração (produz muitas informações);<br>*5* - depuração estendida (produz ainda mais informações).

Padrão: `3`<br>
Intervalo: 0-5

[comment]: # ({/9c071f70-74594585})

[comment]: # ({26eddabd-ad027e43})
##### DenyKey

Nega a execução das chaves de item que correspondam a um padrão.
O padrão da chave é uma expressão curinga que suporta o caractere "\*" para corresponder a qualquer número de quaisquer caracteres.<br>Várias regras de correspondência de chaves podem ser definidas em combinação com AllowKey.
Os parâmetros são processados um a um de acordo com a ordem de aparição.
Veja também: [Restringindo verificações do agent](/manual/config/items/restrict_checks).

[comment]: # ({/26eddabd-ad027e43})

[comment]: # ({ae3ff74a-d9d538db})
##### EnablePersistentBuffer

Habilita o uso de armazenamento persistente local para items ativos.
Se o armazenamento persistente estiver desabilitado, o buffer de memória será usado.

Padrão: `0`<br>
Valores: 0 - desabilitado, 1 - habilitado

[comment]: # ({/ae3ff74a-d9d538db})

[comment]: # ({da2ce1bd-1970c2c5})
##### ForceActiveChecksOnStart

Executa verificações ativas imediatamente após a reinicialização para a primeira configuração recebida.
Também disponível como um parâmetro de configuração por plugin, por exemplo: `Plugins.Uptime.System.ForceActiveChecksOnStart=1`

Padrão: `0`<br>
Valores: 0 - desabilitado, 1 - habilitado

[comment]: # ({/da2ce1bd-1970c2c5})

[comment]: # ({70ff69c8-bce527af})
##### HeartbeatFrequency

A frequência das mensagens de heartbeat em segundos.
Usado para monitorar a disponibilidade de verificações ativas.<br>0 - mensagens de heartbeat desabilitadas.

Padrão: `60`<br>
Intervalo: 0-3600

[comment]: # ({/70ff69c8-bce527af})

[comment]: # ({1d584bf3-9d3624af})
##### HostInterface

Um parâmetro opcional que define a interface do host (endereço IP ou nome DNS) usada durante o processo de [autoregistro](/manual/discovery/auto_registration) do host.
Esse valor será usado para preencher a interface no host recém-criado e permite configurar explicitamente o endereço IP ou DNS.
Para mais detalhes, consulte [Usando DNS como interface padrão](/manual/discovery/auto_registration#using_dns_as_default_interface).

Se não for definido, o valor será obtido de HostInterfaceItem.

O agent emitirá um erro e não iniciará se o valor ultrapassar o limite de 255 caracteres.

Intervalo: 0-255 caracteres

[comment]: # ({/1d584bf3-9d3624af})

[comment]: # ({46385051-7378e07f})
##### HostInterfaceItem

Um parâmetro opcional que define um item usado para determinar a interface do host (endereço IP ou nome DNS) durante o processo de [autoregistro](/manual/discovery/auto_registration) do host.
Este valor é usado apenas se HostInterface não estiver definido.
Para mais detalhes, consulte [Usando DNS como interface padrão](/manual/discovery/auto_registration#using_dns_as_default_interface).

Durante uma solicitação de autoregistro, o agent registrará uma mensagem de aviso se o valor retornado pelo item especificado exceder o limite de 255 caracteres.

O item [system.run[]](/manual/config/items/itemtypes/zabbix_agent#system.run) é suportado independentemente das configurações AllowKey/DenyKey.

[comment]: # ({/46385051-7378e07f})

[comment]: # ({ed067cab-3b42353f})
##### HostMetadata

Um parâmetro opcional que define os [metadados](/manual/discovery/auto_registration#using-host-metadata) usados para identificar ou distinguir o host durante o processo de [autoregistro](/manual/discovery/auto_registration) do host (agent ativo).
HostMetadata permite distinguir entre hosts além do nome do host.

Se não for definido, o valor será adquirido de HostMetadataItem.

O agent emitirá um erro e não iniciará se o valor especificado ultrapassar o limite de 2034 bytes ou for uma string não UTF-8.
Quando um parâmetro espera um endereço IP ou nome DNS, valores que são UTF-8 válidos, mas não são IPs ou nomes DNS válidos, também serão rejeitados e relatados como inválidos.

Metadados de várias linhas não são suportados — a saída será truncada na primeira quebra de linha.

Intervalo: 0-2034 bytes

[comment]: # ({/ed067cab-3b42353f})

[comment]: # ({1ef8844f-eff97518})
##### HostMetadataItem

Um parâmetro opcional que define um item do agent Zabbix usado para obter os [metadados do host](/manual/discovery/auto_registration#using-host-metadata).
Esta opção só é usada quando HostMetadata não está definido.

O valor de HostMetadataItem é obtido em cada tentativa de [autoregistro](/manual/discovery/auto_registration) e é usado apenas no processo de autoregistro do host (agent ativo).
HostMetadataItem permite distinguir entre hosts além do nome do host.

Parâmetros de usuário e aliases são suportados.
O item [system.run[]](/manual/config/items/itemtypes/zabbix_agent#system.run) é suportado independentemente das configurações AllowKey/DenyKey.

Durante uma solicitação de autoregistro, o agent registrará uma mensagem de aviso se o valor retornado pelo item especificado ultrapassar o limite de 65535 pontos de código UTF-8.
O valor retornado pelo item deve ser uma string UTF-8, caso contrário, será ignorado.
Quando um parâmetro espera um endereço IP ou nome DNS, valores que são UTF-8 válidos, mas não são IPs ou nomes DNS válidos, também serão rejeitados e relatados como inválidos.

Metadados de múltiplas linhas não são suportados — a saída será truncada na primeira quebra de linha.

[comment]: # ({/1ef8844f-eff97518})

[comment]: # ({39406dda-542b591a})
##### Hostname

Uma lista de nomes de host exclusivos, sensíveis a maiúsculas e minúsculas, separados por vírgulas.
Necessário para verificações ativas e deve corresponder aos nomes de host configurados no server.
O valor é obtido de HostnameItem se não estiver definido.<br>Caracteres permitidos: alfanuméricos, '.', ' ', '\_' e '-'.
Comprimento máximo: 128 caracteres por nome de host, 2048 caracteres para toda a linha.

Padrão: Definido por HostnameItem

[comment]: # ({/39406dda-542b591a})

[comment]: # ({77a62307-085b8ddc})
##### HostnameItem

Um parâmetro opcional que define um item usado para obter o nome do host.
Esta opção só é usada quando Hostname não está definido.
Parâmetros de usuário ou aliases não são suportados, mas o item [system.run[]](/manual/config/items/itemtypes/zabbix_agent#system.run) é suportado independentemente dos valores AllowKey/DenyKey.

Padrão: `system.hostname`

[comment]: # ({/77a62307-085b8ddc})

[comment]: # ({183802f3-d06cc342})
##### Include

Você pode incluir arquivos individuais ou todos os arquivos em um diretório no arquivo de configuração (localizado em `C:\Program Files\Zabbix Agent 2` por padrão se o agent do Zabbix for instalado usando os pacotes do instalador MSI do Windows; localizado na pasta especificada durante a instalação se o agent do Zabbix for instalado como um arquivo zip).
Todos os arquivos incluídos devem ter
sintaxe correta, caso contrário o agent não iniciará.
O caminho pode ser relativo à localização do arquivo *zabbix_agent2.conf* (por exemplo,
`Include=.\zabbix_agent2.d\plugins.d\*.conf`).<br>Para incluir apenas arquivos relevantes no diretório especificado, o caractere curinga asterisco é suportado para correspondência de padrões.<br>Veja [notas especiais](special_notes_include) sobre limitações.

Exemplo:

```default
Include=C:\Program Files\Zabbix Agent2\zabbix_agent2.d\*.conf
```

[comment]: # ({/183802f3-d06cc342})

[comment]: # ({43e741ee-21abf7b1})
##### ListenIP

Uma lista de endereços IP separados por vírgula nos quais o agent deve escutar.
O primeiro endereço IP é enviado ao Zabbix server, se conectado a ele, para recuperar a lista de verificações ativas.

Padrão: `0.0.0.0`

[comment]: # ({/43e741ee-21abf7b1})

[comment]: # ({5f95bc53-2f2c8140})
##### ListenPort

O agente escutará nessa porta as conexões do servidor.

Padrão: `10050`<br>
Intervalo: 1024-32767

[comment]: # ({/5f95bc53-2f2c8140})

[comment]: # ({d3241aab-988826b6})
##### LogFile

O nome do arquivo de log do agent.

Padrão: `c:\zabbix_agent2.log`<br>
Obrigatório: Sim, se LogType estiver definido como *file*; caso contrário, não

[comment]: # ({/d3241aab-988826b6})

[comment]: # ({f7604f8f-ae05fc8d})
##### LogFileSize

O tamanho máximo de um arquivo de log em MB.<br>0 - desativa a rotação automática de logs.<br>*Nota*: Se o limite de tamanho do arquivo de log for atingido e a rotação do arquivo falhar, por qualquer motivo, o arquivo de log existente será truncado e iniciado novamente.

Padrão: `1`<br>
Intervalo: 0-1024

[comment]: # ({/f7604f8f-ae05fc8d})

[comment]: # ({4226072e-e8dc6df9})
##### LogType

O tipo de saída de registro:<br>*file* - grava o registro no arquivo especificado pelo parâmetro LogFile;<br>*console* - grava o registro na saída padrão.

Padrão: `file`

[comment]: # ({/4226072e-e8dc6df9})

[comment]: # ({357a4f09-dde3e6b9})
##### PersistentBufferFile

O arquivo onde o agent Zabbix 2 deve manter o banco de dados SQLite.
Deve ser um nome de arquivo completo.
Este parâmetro só é usado se o buffer persistente estiver habilitado (*EnablePersistentBuffer=1*).

[comment]: # ({/357a4f09-dde3e6b9})

[comment]: # ({2937cc76-379dc265})
##### PersistentBufferPeriod

O período de tempo durante o qual os dados devem ser armazenados quando não houver conexão com o server ou proxy.
Os dados mais antigos serão perdidos.
Os dados de log serão preservados.
Este parâmetro só é usado se o buffer persistente estiver ativado (*EnablePersistentBuffer=1*).

Padrão: `1h`<br>
Intervalo: 1m-365d

[comment]: # ({/2937cc76-379dc265})

[comment]: # ({9b0fb2d6-a2a522ee})
##### Plugins.<PluginName>.System.Capacity {#plugins.systemcapacity}

O limite de verificações por plugin `<PluginName>` que podem ser executadas ao mesmo tempo.

Padrão: `1000`
Intervalo: 1-1000

[comment]: # ({/9b0fb2d6-a2a522ee})

[comment]: # ({99218c04-c6daef84})
##### Plugins.Log.MaxLinesPerSecond

O número máximo de novas linhas que o agent enviará por segundo para o Zabbix server ou proxy ao processar verificações ativas 'log', 'logrt' e 'eventlog'.
O valor fornecido será substituído pelo parâmetro 'maxlines', fornecido na chave do item 'log', 'logrt' ou 'eventlog'.<br>*Nota*: O Zabbix processará 10 vezes mais novas linhas do que o definido em *MaxLinesPerSecond* para buscar a string necessária em itens de log.

Padrão: `20`<br>
Intervalo: 1-1000

[comment]: # ({/99218c04-c6daef84})

[comment]: # ({487e5b60-d7133c6e})
##### Plugins.SystemRun.LogRemoteCommands

Habilita o registro dos comandos shell executados como avisos.
Os comandos serão registrados apenas se executados remotamente.
Entradas de log não serão criadas se system.run\[\] for executado localmente pelos parâmetros HostMetadataItem, HostInterfaceItem ou HostnameItem.

Padrão: `0`<br>
Valores: 0 - desabilitado, 1 - habilitado

[comment]: # ({/487e5b60-d7133c6e})

[comment]: # ({9450d7ef-c712bfb8})
##### PluginSocket

O caminho para o soquete UNIX para comunicações de plug-in carregáveis.

Padrão: `\\.\pipe\agent.plugin.sock`

[comment]: # ({/9450d7ef-c712bfb8})

[comment]: # ({14afe8ce-1db534a6})
##### PluginTimeout

O tempo limite para conexões com plug-ins carregáveis, em segundos.

Padrão: `Timeout`<br>
Intervalo: 1-30

[comment]: # ({/14afe8ce-1db534a6})

[comment]: # ({444f6259-69cf2ccd})
##### PerfCounter

Define um novo parâmetro <parameter\_name> que é o valor médio para o contador de desempenho do sistema <perf\_counter\_path> para o período de tempo especificado <period> (em segundos).<br>Sintaxe: <parameter\_name>,"<perf\_counter\_path>",<period>

Por exemplo, se você deseja receber o número médio de interrupções do processador por segundo no último minuto, pode definir um novo parâmetro "interrupts" da seguinte forma:<br>

```default
PerfCounter = interrupts,"\Processor(0)\Interrupts/sec",60
```

Observe as aspas duplas ao redor do caminho do contador de desempenho.
O nome do parâmetro (interrupts) deve ser usado como a chave do item ao criar um item.
As amostras para calcular o valor médio serão coletadas a cada segundo.<br>Você pode executar "typeperf -qx" para obter a lista de todos os contadores de desempenho disponíveis no Windows.

[comment]: # ({/444f6259-69cf2ccd})

[comment]: # ({c2cc7bf4-e983c97e})
##### PerfCounterEn

Define um novo parâmetro <parameter\_name> que é o valor médio para o contador de desempenho do sistema <perf\_counter\_path> para o período de tempo especificado <period> (em segundos).
Comparado ao PerfCounter, os caminhos do perfcounter devem estar em inglês.
Suportado apenas no **Windows Server 2008/Vista** e posteriores.<br>Sintaxe: <parameter\_name>,"<perf\_counter\_path>",<period>

Por exemplo, se você deseja receber o número médio de interrupções do processador por segundo no último minuto, pode definir um novo parâmetro "interrupts" da seguinte forma:<br>

```default
PerfCounterEn = interrupts,"\Processor(0)\Interrupts/sec",60
```

Observe as aspas duplas ao redor do caminho do contador de desempenho.
O nome do parâmetro (interrupts) deve ser usado como a chave do item ao criar um item.
As amostras para calcular o valor médio serão coletadas a cada segundo.<br>Você pode encontrar a lista de strings em inglês visualizando a seguinte chave de registro: `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Perflib\009`.

[comment]: # ({/c2cc7bf4-e983c97e})

[comment]: # ({3d47a4c2-25e3871b})
##### RefreshActiveChecks

Com que frequência a lista de verificações ativas é atualizada, em segundos.
Observe que, após falhar ao atualizar as verificações ativas, a próxima atualização será tentada em 60 segundos.

Padrão: `5`<br>
Intervalo: 1-86400

[comment]: # ({/3d47a4c2-25e3871b})

[comment]: # ({bb2bfe8d-0ad80cbc})
##### Server

Uma lista de endereços IP separados por vírgula, opcionalmente na notação CIDR, ou nomes DNS de servidores Zabbix ou proxies Zabbix.
Conexões recebidas serão aceitas apenas dos hosts listados aqui.
Se o suporte a IPv6 estiver habilitado, então '127.0.0.1', '::127.0.0.1', '::ffff:127.0.0.1' são tratados igualmente e '::/0' permitirá qualquer endereço IPv4 ou IPv6.
'0.0.0.0/0' pode ser usado para permitir qualquer endereço IPv4.
Espaços são permitidos.
Se este parâmetro não for especificado, desabilita as verificações passivas e o agent não irá escutar em nenhuma porta TCP.

Exemplo:

```default
Server=127.0.0.1,192.168.1.0/24,::1,2001:db8::/32,zabbix.example.com
```

[comment]: # ({/bb2bfe8d-0ad80cbc})

[comment]: # ({56b8410d-0d31e03a})
##### ServerActive

O endereço do Zabbix server/proxy ou a configuração do cluster para obter verificações ativas.
O endereço do server/proxy é um endereço IP ou nome DNS e uma porta opcional separada por dois pontos.<br>A configuração do cluster é um ou mais endereços de membros do grupo de server ou proxy separados por ponto e vírgula.
Vários Zabbix servers/clusters e Zabbix proxies podem ser especificados, separados por vírgula.
A menos que esteja usando grupos de proxy, não deve ser especificado mais de um Zabbix proxy de cada Zabbix server/cluster.
Se um Zabbix proxy for especificado, o Zabbix server/cluster para esse proxy não deve ser especificado.<br>Vários endereços separados por vírgula podem ser fornecidos para usar vários Zabbix servers independentes em paralelo.
Espaços são permitidos.<br>Se a porta não for especificada, a porta padrão será usada.<br>Endereços IPv6 devem ser colocados entre colchetes se a porta para esse host for especificada.
Se a porta não for especificada, os colchetes para endereços IPv6 são opcionais.<br>Se este parâmetro não for especificado, as verificações ativas serão desativadas.

Exemplo para Zabbix proxy: 

```default
ServerActive=127.0.0.1:10051
```

Exemplo para grupo de Zabbix proxy:

    ServerActive=proxy1.example.com;proxy2.example.com;proxy3.example.com;proxy4.example.com;proxy5.example.com

Exemplo para múltiplos servers: 

```default
ServerActive=127.0.0.1:20051,zabbix.domain,\[::1\]:30051,::1,\[12fc::1\]
```

Exemplo para alta disponibilidade:

```default
ServerActive=zabbix.cluster.node1;zabbix.cluster.node2:20051;zabbix.cluster.node3
```

Exemplo para alta disponibilidade com dois clusters e um server:

```default
ServerActive=zabbix.cluster.node1;zabbix.cluster.node2:20051,zabbix.cluster2.node1;zabbix.cluster2.node2,zabbix.domain
```

[comment]: # ({/56b8410d-0d31e03a})

[comment]: # ({76194937-f96761ad})
##### SourceIP

O endereço IP de origem para:

-   conexões de saída para o Zabbix server ou Zabbix proxy;
-   fazer conexões ao executar alguns items (web.page.get, net.tcp.port, etc.).

[comment]: # ({/76194937-f96761ad})

[comment]: # ({7d3f343b-8b9a658a})
##### StatusPort

Se definido, o agente escutará nessa porta as solicitações de status HTTP (http://localhost:<port>/status).

Intervalo: 1024-32767

[comment]: # ({/7d3f343b-8b9a658a})

[comment]: # ({37e987ac-baa42b03})
##### Timeout

Especifica por quanto tempo esperar (em segundos) para estabelecer conexão e trocar dados com o Zabbix proxy ou server.<br>

Este parâmetro define a duração de várias operações de comunicação, incluindo:

-   aguardar uma resposta do Zabbix server;
-   enviar solicitações ao Zabbix server, incluindo solicitações de configuração de item e dados de item em [verificações ativas](/manual/appendix/items/activepassive#active-checks);
-   recuperar dados de log por meio do monitoramento de arquivos de log ou do log de eventos do Windows;
-   enviar mensagens de heartbeat;
-   duração máxima para verificações `vfs.*`;
-   servir como fallback em cenários onde um server ou proxy anterior à versão 7.0 envia verificações sem timeouts.

Este timeout **não** será usado para aquelas verificações de agent que possuem configurações de timeout configuráveis no frontend (em nível global, proxy ou por item).

Padrão: `3`<br>
Intervalo: 1-30

[comment]: # ({/37e987ac-baa42b03})

[comment]: # ({2200adc7-5fffe23e})
##### TLSAccept

As conexões de entrada a serem aceitas.
Usado para verificações passivas.
Vários valores podem ser especificados, separados por vírgula:<br>*unencrypted* - aceitar conexões sem criptografia (padrão)<br>*psk* - aceitar conexões com TLS e uma chave pré-compartilhada (PSK)<br>*cert* - aceitar conexões com TLS e um certificado

Obrigatório: sim, se os parâmetros de certificado TLS ou PSK forem definidos (mesmo para conexão *unencrypted*); caso contrário, não

[comment]: # ({/2200adc7-5fffe23e})

[comment]: # ({65d07bda-01a58fb9})
##### TLSCAFile

O nome completo do caminho do arquivo que contém os certificados da(s) CA(s) de nível superior para verificação de certificados de pares, usados para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/65d07bda-01a58fb9})

[comment]: # ({005f60f1-64ff2b38})
##### TLSCertFile

O nome completo do caminho do arquivo que contém o certificado do agente ou a cadeia de certificados, usado para comunicações criptografadas com os componentes do Zabbix.

[comment]: # ({/005f60f1-64ff2b38})

[comment]: # ({a467b58d-fd228a11})
##### TLSCipherAll13

A string de cifra do OpenSSL (TLS 1.3).
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.

Exemplo:

```default
TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
```

Este parâmetro é suportado desde o Zabbix 7.0.4.

[comment]: # ({/a467b58d-fd228a11})

[comment]: # ({8e8a68b3-2900b2ec})
##### TLSCipherCert13

A string de cifra do OpenSSL (TLS 1.3).
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.

Observe que este parâmetro não pode ser usado junto com `TLSAccept=cert,psk`; para conexão por certificado (`TLSConnect=cert`) use TLSCipherAll13 em vez disso.

Este parâmetro é suportado a partir do Zabbix 7.0.4.

[comment]: # ({/8e8a68b3-2900b2ec})

[comment]: # ({6cb7784a-e8316817})
##### TLSCipherPSK13

A string de cifra do OpenSSL (TLS 1.3).
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.

Exemplo:

```default
TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
```

Este parâmetro é suportado a partir do Zabbix 7.0.4.

[comment]: # ({/6cb7784a-e8316817})

[comment]: # ({e2ebc18f-0c14341a})
##### TLSConnect

Como o agent deve se conectar ao Zabbix server ou proxy.
Usado para verificações ativas.
Apenas um valor pode ser especificado:<br>*unencrypted* - conectar sem criptografia (padrão)<br>*psk* - conectar usando TLS e uma chave pré-compartilhada (PSK)<br>*cert* - conectar usando TLS e um certificado

Obrigatório: sim, se os parâmetros de certificado TLS ou PSK forem definidos (mesmo para conexão *unencrypted*); caso contrário, não

[comment]: # ({/e2ebc18f-0c14341a})

[comment]: # ({ad4dc889-353fa6b2})
##### TLSCRLFile

O caminho completo do arquivo contendo certificados revogados.
Este parâmetro é usado para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/ad4dc889-353fa6b2})

[comment]: # ({c2aa4315-40db7da5})
##### TLSKeyFile

O nome completo do caminho do arquivo que contém a chave privada do agente, usada para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/c2aa4315-40db7da5})

[comment]: # ({11defa44-216346d5})
##### TLSPSKFile

O nome completo do caminho do arquivo que contém a chave pré-compartilhada do agente, usada para comunicações criptografadas com o servidor Zabbix.

[comment]: # ({/11defa44-216346d5})

[comment]: # ({92d3eff0-d9d037af})
##### TLSPSKIdentity

A string de identidade da chave pré-compartilhada, usada para comunicações criptografadas com o servidor Zabbix.

[comment]: # ({/92d3eff0-d9d037af})

[comment]: # ({ae5c568f-4a08c667})
##### TLSServerCertIssuer

O emissor do certificado do servidor (proxy) permitido.

[comment]: # ({/ae5c568f-4a08c667})

[comment]: # ({fb69617f-6446ac76})
##### TLSServerCertSubject

O assunto do certificado do servidor (proxy) permitido.

[comment]: # ({/fb69617f-6446ac76})

[comment]: # ({8fffe818-42a95de3})
##### UnsafeUserParameters

Permitir que todos os caracteres sejam passados como argumentos para parâmetros definidos pelo usuário.
Os seguintes caracteres não são permitidos: \\ ' " \` \* ? \[ \] { } \~ $ ! & ; ( ) < > \| \# @<br>Além disso, caracteres de nova linha não são permitidos.

Padrão: `0`<br>
Valores: 0 - não permitir, 1 - permitir

[comment]: # ({/8fffe818-42a95de3})

[comment]: # ({e817d9a2-cba7618d})
##### UserParameter

Um parâmetro definido pelo usuário para monitoramento.
Pode haver vários parâmetros definidos pelo usuário.<br>Formato: UserParameter=<key>,<comando shell><br>Observe que o comando shell não deve retornar uma string vazia ou apenas EOL.
Os comandos shell podem ter caminhos relativos, se o parâmetro UserParameterDir for especificado.

Exemplo:

```default
UserParameter=system.test,dir /b | find /c /v ""
UserParameter=check_cpu,.\custom\_script.bat
```

[comment]: # ({/e817d9a2-cba7618d})

[comment]: # ({c9cc7c82-f6be7620})
##### UserParameterDir

O caminho de pesquisa padrão para comandos UserParameter.
Se usado, o agent mudará seu diretório de trabalho para o especificado aqui antes de executar um comando.
Assim, os comandos UserParameter podem ter um prefixo relativo `.\` em vez de um caminho completo.<br>Apenas uma entrada é permitida.

Exemplo:

```default
UserParameterDir=C:\opt\myscripts
```

[comment]: # ({/c9cc7c82-f6be7620})

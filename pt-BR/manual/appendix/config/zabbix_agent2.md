[comment]: # attributes: notoc

[comment]: # ({7f44ce82-7f44ce82})
# 4 Agente Zabbix 2 (UNIX)

[comment]: # ({/7f44ce82-7f44ce82})

[comment]: # ({598b0785-d5608d34})
### Visão geral

O Zabbix agent 2 é uma nova geração do Zabbix agent e pode ser usado no lugar do Zabbix agent.

Os parâmetros suportados pelo arquivo de configuração do Zabbix agent 2 (zabbix\_agent2.conf) estão listados nesta seção.

Os parâmetros são listados sem informações adicionais.
Clique no parâmetro para ver os detalhes completos.

|Parâmetro|Descrição|
|--|--------|
|[Alias](#alias)|Define um alias para uma chave de item.|
|[AllowKey](#allowkey)|Permite a execução das chaves de item que correspondem a um padrão.|
|[BufferSend](#buffersend)|Não manter dados no buffer por mais de N segundos.|
|[BufferSize](#buffersize)|O número máximo de valores no buffer de memória.|
|[ControlSocket](#controlsocket)|O socket de controle, usado para enviar comandos em tempo de execução com a opção '-R'.|
|[DebugLevel](#debuglevel)|O nível de debug.|
|[DenyKey](#denykey)|Nega a execução das chaves de item que correspondem a um padrão.|
|[EnablePersistentBuffer](#enablepersistentbuffer)|Habilita o uso de armazenamento persistente local para itens ativos.|
|[ForceActiveChecksOnStart](#forceactivechecksonstart)|Executa verificações ativas imediatamente após a reinicialização para a primeira configuração recebida.|
|[HeartbeatFrequency](#heartbeatfrequency)|A frequência das mensagens de heartbeat em segundos.|
|[HostInterface](#hostinterface)|Um parâmetro opcional que define a interface do host.|
|[HostInterfaceItem](#hostinterfaceitem)|Um parâmetro opcional que define um item usado para obter a interface do host.|
|[HostMetadata](#hostmetadata)|Um parâmetro opcional que define os metadados do host.|
|[HostMetadataItem](#hostmetadataitem)|Um parâmetro opcional que define um item do Zabbix agent usado para obter os metadados do host.|
|[Hostname](#hostname)|Um parâmetro opcional que define o nome do host.|
|[HostnameItem](#hostnameitem)|Um parâmetro opcional que define um item do Zabbix agent usado para obter o nome do host.|
|[Include](#include)|Você pode incluir arquivos individuais ou todos os arquivos em um diretório no arquivo de configuração.|
|[ListenIP](#listenip)|Uma lista de endereços IP separados por vírgula nos quais o agent deve escutar.|
|[ListenPort](#listenport)|O agent irá escutar neste porto por conexões do server.|
|[LogFile](#logfile)|O nome do arquivo de log.|
|[LogFileSize](#logfilesize)|O tamanho máximo do arquivo de log.|
|[LogType](#logtype)|O tipo de saída do log.|
|[PersistentBufferFile](#persistentbufferfile)|O arquivo onde o Zabbix agent 2 deve manter o banco de dados SQLite.|
|[PersistentBufferPeriod](#persistentbufferperiod)|O período de tempo pelo qual os dados devem ser armazenados quando não houver conexão com o server ou proxy.|
|[PidFile](#pidfile)|O nome do arquivo PID.|
|[Plugins.<PluginName>.System.Capacity](#plugins.systemcapacity)|O limite de verificações por plugin que podem ser executadas ao mesmo tempo.|
|[Plugins.Log.MaxLinesPerSecond](#plugins.log.maxlinespersecond)|O número máximo de novas linhas que o agent enviará por segundo para o Zabbix server ou proxy ao processar verificações ativas 'log' e 'logrt'.|
|[Plugins.SystemRun.LogRemoteCommands](#plugins.systemrun.logremotecommands)|Habilita o registro dos comandos shell executados como avisos.|
|[PluginSocket](#pluginsocket)|O caminho para o socket UNIX para comunicações de plugins carregáveis.|
|[PluginTimeout](#plugintimeout)|O tempo limite para conexões com plugins carregáveis, em segundos.|
|[RefreshActiveChecks](#refreshactivechecks)|Com que frequência a lista de verificações ativas é atualizada.|
|[Server](#server)|Uma lista de endereços IP separados por vírgula, opcionalmente em notação CIDR, ou nomes DNS dos Zabbix servers e Zabbix proxies.|
|[ServerActive](#serveractive)|O endereço do Zabbix server/proxy ou configuração de cluster para obter verificações ativas.|
|[SourceIP](#sourceip)|O endereço IP de origem.|
|[StatusPort](#statusport)|Se definido, o agent irá escutar neste porto por solicitações de status HTTP (http://localhost:<port>/status).|
|[Timeout](#timeout)|Especifica quanto tempo esperar (em segundos) para estabelecer conexão e trocar dados com o Zabbix proxy ou server.|
|[TLSAccept](#tlsaccept)|Quais conexões de entrada aceitar.|
|[TLSCAFile](#tlscafile)|O caminho completo de um arquivo contendo os certificados da(s) CA(s) de nível superior para verificação do certificado do par, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSCertFile](#tlscertfile)|O caminho completo de um arquivo contendo o certificado do agent ou cadeia de certificados, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSCipherAll](#tlscipherall)|A string de cifra do OpenSSL (TLS 1.2). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.|
|[TLSCipherAll13](#tlscipherall13)|A string de cifra do OpenSSL (TLS 1.3) para OpenSSL 1.1.1 ou mais recente. Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.|
|[TLSCipherCert](#tlsciphercert)|A string de cifra do OpenSSL (TLS 1.2). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.|
|[TLSCipherCert13](#tlsciphercert13)|A string de cifra do OpenSSL (TLS 1.3) para OpenSSL 1.1.1 ou mais recente. Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.|
|[TLSCipherPSK](#tlscipherpsk)|A string de cifra do OpenSSL (TLS 1.2). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.|
|[TLSCipherPSK13](#tlscipherpsk13)|A string de cifra do OpenSSL (TLS 1.3) para OpenSSL 1.1.1 ou mais recente. Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.|
|[TLSConnect](#tlsconnect)|Como o agent deve se conectar ao Zabbix server ou proxy.|
|[TLSCRLFile](#tlscrlfile)|O caminho completo de um arquivo contendo certificados revogados. Este parâmetro é usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSKeyFile](#tlskeyfile)|O caminho completo de um arquivo contendo a chave privada do agent, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSPSKFile](#tlspskfile)|O caminho completo de um arquivo contendo a chave pré-compartilhada do agent, usado para comunicações criptografadas com o Zabbix server.|
|[TLSPSKIdentity](#tlspskidentity)|A string de identidade da chave pré-compartilhada, usada para comunicações criptografadas com o Zabbix server.|
|[TLSServerCertIssuer](#tlsservercertissuer)|O emissor do certificado do server (proxy) permitido.|
|[TLSServerCertSubject](#tlsservercertsubject)|O assunto do certificado do server (proxy) permitido.|
|[UnsafeUserParameters](#unsafeuserparameters)|Permite que todos os caracteres sejam passados como argumentos para parâmetros definidos pelo usuário.|
|[UserParameter](#userparameter)|Um parâmetro definido pelo usuário para monitorar.|
|[UserParameterDir](#userparameterdir)|O caminho de pesquisa padrão para comandos UserParameter.|

Todos os parâmetros são não obrigatórios, a menos que explicitamente declarado que o parâmetro é obrigatório.

Observe que:

-   Os valores padrão refletem os padrões do processo, não os valores nos arquivos de configuração fornecidos.
-   O Zabbix suporta arquivos de configuração apenas na codificação UTF-8 sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark).
-   Comentários iniciados com "\#" são suportados apenas no início da linha.

[comment]: # ({/598b0785-d5608d34})

[comment]: # ({8085875f-1de2b54e})
### Detalhes do parâmetro

[comment]: # ({/8085875f-1de2b54e})

[comment]: # ({f3842378-29f73be6})
##### Alias

Define um alias para uma chave de item.
Pode ser usado para substituir uma chave de item longa e complexa por uma mais curta e simples.<br>
Vários parâmetros *Alias* podem estar presentes.
Não são permitidos vários parâmetros com a mesma chave *Alias*.<br>
Chaves *Alias* diferentes podem referenciar a mesma chave de item.<br>
Aliases podem ser usados em *HostMetadataItem*, mas não no parâmetro *HostnameItem*.

Exemplo 1: Recuperando o ID do usuário 'zabbix'.

```default
Alias=zabbix.userid:vfs.file.regexp[/etc/passwd,"^zabbix:.:([0-9]+)",,,,\1]
```

Agora a chave abreviada **zabbix.userid** pode ser usada para recuperar dados.

Exemplo 2: Obtendo a utilização da CPU com parâmetros padrão e personalizados.

```default
Alias=cpu.util:system.cpu.util
Alias=cpu.util[*]:system.cpu.util[*]
```

Isso permite usar a chave **cpu.util** para obter a porcentagem de utilização da CPU com parâmetros padrão, bem como usar **cpu.util[all, idle, avg15]** para obter dados específicos sobre a utilização da CPU.

Exemplo 3: Executando várias regras de [descoberta de baixo nível](/manual/discovery/low_level_discovery) processando os mesmos itens de descoberta.

```default
Alias=vfs.fs.discovery[*]:vfs.fs.discovery
```

Agora é possível configurar várias regras de descoberta usando **vfs.fs.discovery** com parâmetros diferentes para cada regra, por exemplo, **vfs.fs.discovery[foo]**, **vfs.fs.discovery[bar]**, etc.

[comment]: # ({/f3842378-29f73be6})

[comment]: # ({3ed0c834-2ef10025})
##### AllowKey

Permite a execução das chaves de item que correspondam a um padrão.
O padrão de chave é uma expressão curinga que suporta o caractere "\*" para corresponder a qualquer número de quaisquer caracteres.<br>Várias regras de correspondência de chaves podem ser definidas em combinação com DenyKey.
Os parâmetros são processados um a um de acordo com a ordem de sua aparição.
Veja também: [Restringindo verificações do agent](/manual/config/items/restrict_checks).

[comment]: # ({/3ed0c834-2ef10025})

[comment]: # ({b6e171ac-9a03d2b3})
##### BufferSend

O intervalo de tempo em segundos que determina com que frequência os valores são enviados do buffer para o Zabbix server.
Observe que, se o buffer estiver cheio, os dados serão enviados mais cedo.

Padrão: `5`<br>
Intervalo: 1-3600

[comment]: # ({/b6e171ac-9a03d2b3})

[comment]: # ({94a46063-2df09503})
##### BufferSize

O número máximo de valores no buffer de memória.
O agent enviará todos os dados coletados para o Zabbix server ou proxy se o buffer estiver cheio.
Este parâmetro só deve ser usado se o buffer persistente estiver desabilitado (*EnablePersistentBuffer=0*).

Padrão: `1000`<br>
Intervalo: 2-65535

[comment]: # ({/94a46063-2df09503})

[comment]: # ({566ec225-17ac979b})
##### ControlSocket

O soquete de controle, usado para enviar comandos de tempo de execução com a opção '-R'.

Padrão: `/tmp/agent.sock`

[comment]: # ({/566ec225-17ac979b})

[comment]: # ({9c071f70-3b3005f3})
##### DebugLevel

Especifique o nível de depuração:<br>*0* - informações básicas sobre a inicialização e a interrupção dos processos do Zabbix<br>*1* - informações críticas;<br>*2* - informações sobre erros;<br>*3* - avisos;<br>*4* - para depuração (produz muitas informações);<br>*5* - depuração estendida (produz ainda mais informações).

Padrão: `3`<br>
Intervalo: 0-5

[comment]: # ({/9c071f70-3b3005f3})

[comment]: # ({26eddabd-df723533})
##### DenyKey

Nega a execução das keys de item que correspondam a um padrão.
O padrão da key é uma expressão curinga que suporta o caractere "\*" para corresponder a qualquer número de caracteres.<br>Várias regras de correspondência de key podem ser definidas em combinação com AllowKey.
Os parâmetros são processados um por um de acordo com sua ordem de aparição.
Veja também: [Restringindo verificações do agent](/manual/config/items/restrict_checks).

[comment]: # ({/26eddabd-df723533})

[comment]: # ({ae3ff74a-c92bd455})
##### EnablePersistentBuffer

Habilita o uso de armazenamento persistente local para items ativos.
Se o armazenamento persistente estiver desabilitado, o buffer de memória será usado.

Padrão: `0`<br>
Valores: 0 - desabilitado, 1 - habilitado

[comment]: # ({/ae3ff74a-c92bd455})

[comment]: # ({da2ce1bd-23af4c3e})
##### ForceActiveChecksOnStart

Executa verificações ativas imediatamente após a reinicialização para a primeira configuração recebida.
Também disponível como um parâmetro de configuração por plugin, por exemplo: `Plugins.Uptime.System.ForceActiveChecksOnStart=1`

Padrão: `0`<br>
Valores: 0 - desabilitado, 1 - habilitado

[comment]: # ({/da2ce1bd-23af4c3e})

[comment]: # ({70ff69c8-5609258c})
##### HeartbeatFrequency

A frequência das mensagens de heartbeat em segundos.
Usado para monitorar a disponibilidade de verificações ativas.<br>0 - mensagens de heartbeat desabilitadas.

Padrão: `60`<br>
Intervalo: 0-3600

[comment]: # ({/70ff69c8-5609258c})

[comment]: # ({1d584bf3-e228570b})
##### HostInterface

Um parâmetro opcional que define a interface do host (endereço IP ou nome DNS) usada durante o processo de [autoregistro](/manual/discovery/auto_registration) do host.
Esse valor será usado para preencher a interface no host recém-criado e permite configurar explicitamente o endereço IP ou DNS.
Para mais detalhes, consulte [Usando DNS como interface padrão](/manual/discovery/auto_registration#using_dns_as_default_interface).

Se não for definido, o valor será obtido de HostInterfaceItem.

O agent emitirá um erro e não iniciará se o valor ultrapassar o limite de 255 caracteres.

Intervalo: 0-255 caracteres

[comment]: # ({/1d584bf3-e228570b})

[comment]: # ({46385051-34145839})
##### HostInterfaceItem

Um parâmetro opcional que define um item usado para determinar a interface do host (endereço IP ou nome DNS) durante o processo de [autoregistro](/manual/discovery/auto_registration) do host.
Este valor é usado apenas se HostInterface não estiver definido.
Para mais detalhes, consulte [Usando DNS como interface padrão](/manual/discovery/auto_registration#using_dns_as_default_interface).

Durante uma solicitação de autoregistro, o agent registrará uma mensagem de aviso se o valor retornado pelo item especificado ultrapassar o limite de 255 caracteres.

O item [system.run[]](/manual/config/items/itemtypes/zabbix_agent#system.run) é suportado independentemente das configurações AllowKey/DenyKey.

[comment]: # ({/46385051-34145839})

[comment]: # ({f344dc84-0351f0ec})
##### HostMetadata

Um parâmetro opcional que define os [metadados](/manual/discovery/auto_registration#using-host-metadata) usados para identificar ou distinguir o host durante o processo de [autoregistro](/manual/discovery/auto_registration) do host.
HostMetadata permite distinguir entre hosts além do nome do host.

Se não for definido, o valor será adquirido de HostMetadataItem.

O agent emitirá um erro e não iniciará se o valor especificado ultrapassar o limite de 2034 bytes ou for uma string não UTF-8.
Quando um parâmetro espera um endereço IP ou nome DNS, valores que são UTF-8 válidos, mas não são IPs ou nomes DNS válidos, também serão rejeitados e relatados como inválidos.

Metadados de múltiplas linhas não são suportados — a saída será truncada na primeira quebra de linha.

Intervalo: 0-2034 bytes

[comment]: # ({/f344dc84-0351f0ec})

[comment]: # ({de201076-62d441b2})
##### HostMetadataItem

Um parâmetro opcional que define um item do agent Zabbix usado para obter [metadados do host](/manual/discovery/auto_registration#using-host-metadata).
Esta opção só é usada quando HostMetadata não está definido.

O valor de HostMetadataItem é obtido em cada tentativa de [autoregistro](/manual/discovery/auto_registration) e é usado apenas no processo de autoregistro do host.
HostMetadataItem permite distinguir entre hosts além do nome do host.

Parâmetros de usuário e aliases são suportados.
O item [system.run[]](/manual/config/items/itemtypes/zabbix_agent#system.run) é suportado independentemente das configurações AllowKey/DenyKey.

Durante uma solicitação de autoregistro, o agent registrará uma mensagem de aviso se o valor retornado pelo item especificado exceder o limite de 65535 pontos de código UTF-8.
O valor retornado pelo item deve ser uma string UTF-8, caso contrário, será ignorado.
Quando um parâmetro espera um endereço IP ou nome DNS, valores que são UTF-8 válidos, mas não são IPs ou nomes DNS válidos, também serão rejeitados e relatados como inválidos.

Metadados de múltiplas linhas não são suportados — a saída será truncada na primeira quebra de linha.

[comment]: # ({/de201076-62d441b2})

[comment]: # ({39406dda-14a36542})
##### Hostname

Uma lista de nomes de host exclusivos, sensíveis a maiúsculas e minúsculas, separados por vírgulas.
Necessário para verificações ativas e deve corresponder aos nomes de host configurados no server.
O valor é obtido de HostnameItem se não estiver definido.<br>Caracteres permitidos: alfanuméricos, '.', ' ', '\_' e '-'.
Comprimento máximo: 128 caracteres por nome de host, 2048 caracteres para toda a linha.

Padrão: Definido por HostnameItem

[comment]: # ({/39406dda-14a36542})

[comment]: # ({77a62307-cbe03ed0})
##### HostnameItem

Um parâmetro opcional que define um item usado para obter o nome do host.
Esta opção só é usada quando Hostname não está definido.
Parâmetros de usuário ou aliases não são suportados, mas o item [system.run[]](/manual/config/items/itemtypes/zabbix_agent#system.run) é suportado independentemente dos valores AllowKey/DenyKey.

Padrão: `system.hostname`

[comment]: # ({/77a62307-cbe03ed0})

[comment]: # ({1f402df9-ba2f3511})
##### Include

Você pode incluir arquivos individuais ou todos os arquivos em um diretório no arquivo de configuração.
Durante a instalação, o Zabbix criará o diretório de inclusão em /usr/local/etc, a menos que seja modificado durante a compilação.
O caminho pode ser relativo à localização do arquivo *zabbix\_agent2.conf*.<br>Para incluir apenas arquivos relevantes no diretório especificado, o caractere curinga asterisco é suportado para correspondência de padrões.<br>Veja [notas especiais](special_notes_include) sobre limitações.

Exemplo:

```default
Include=/absolute/path/to/config/files/*.conf
```

[comment]: # ({/1f402df9-ba2f3511})

[comment]: # ({43e741ee-f99953c8})
##### ListenIP

Uma lista de endereços IP separados por vírgula nos quais o agent deve escutar.
O primeiro endereço IP é enviado ao Zabbix server, se estiver conectando a ele, para recuperar a lista de verificações ativas.

Padrão: `0.0.0.0`

[comment]: # ({/43e741ee-f99953c8})

[comment]: # ({5f95bc53-f0fb838a})
##### ListenPort

O agente escutará nessa porta as conexões do servidor.

Padrão: `10050`<br>
Intervalo: 1024-32767

[comment]: # ({/5f95bc53-f0fb838a})

[comment]: # ({493335d8-b6d7fb90})
##### LogFile

O nome do arquivo de registro.

Padrão: `/tmp/zabbix_agent2.log`<br>
Obrigatório: Sim, se LogType estiver definido como *file*; caso contrário, não

[comment]: # ({/493335d8-b6d7fb90})

[comment]: # ({f7604f8f-3428c3ce})
##### LogFileSize

O tamanho máximo de um arquivo de log em MB.<br>0 - desativa a rotação automática de logs.<br>*Nota*: Se o limite de tamanho do arquivo de log for atingido e a rotação do arquivo falhar, por qualquer motivo, o arquivo de log existente será truncado e iniciado novamente.

Padrão: `1`<br>
Intervalo: 0-1024

[comment]: # ({/f7604f8f-3428c3ce})

[comment]: # ({ae46be35-51e38b5f})
##### LogType

O tipo de saída de registro:<br>*file* - grava o registro no arquivo especificado pelo parâmetro LogFile;<br>*system* - grava o registro no syslog;<br>*console* - grava o registro na saída padrão

Padrão: `file`

[comment]: # ({/ae46be35-51e38b5f})

[comment]: # ({357a4f09-5b3e2c7e})
##### PersistentBufferFile

O arquivo onde o agent Zabbix 2 deve manter o banco de dados SQLite.
Deve ser um nome de arquivo completo.
Este parâmetro só é usado se o buffer persistente estiver habilitado (*EnablePersistentBuffer=1*).

[comment]: # ({/357a4f09-5b3e2c7e})

[comment]: # ({2937cc76-148a8da3})
##### PersistentBufferPeriod

O período de tempo durante o qual os dados devem ser armazenados quando não houver conexão com o server ou proxy.
Os dados mais antigos serão perdidos.
Os dados de log serão preservados.
Este parâmetro só é usado se o buffer persistente estiver ativado (*EnablePersistentBuffer=1*).

Padrão: `1h`<br>
Intervalo: 1m-365d

[comment]: # ({/2937cc76-148a8da3})

[comment]: # ({27678307-8cadd2c5})
##### PidFile

O nome do arquivo PID.

Padrão: `/tmp/zabbix_agent2.pid`

[comment]: # ({/27678307-8cadd2c5})

[comment]: # ({9b0fb2d6-184426b4})
##### Plugins.<PluginName>.System.Capacity {#plugins.systemcapacity}

O limite de verificações por plugin `<PluginName>` que podem ser executadas ao mesmo tempo.

Padrão: `1000`
Intervalo: 1-1000

[comment]: # ({/9b0fb2d6-184426b4})

[comment]: # ({21943486-c391a1f7})
##### Plugins.Log.MaxLinesPerSecond

O número máximo de novas linhas que o agent enviará por segundo para o Zabbix server ou proxy ao processar as verificações ativas 'log' e 'logrt'.
O valor fornecido será substituído pelo parâmetro 'maxlines', fornecido na chave do item 'log' e 'logrt'.<br>*Nota*: O Zabbix processará 10 vezes mais novas linhas do que o definido em *MaxLinesPerSecond* para buscar a string necessária nos itens de log.

Padrão: `20`<br>
Intervalo: 1-1000

[comment]: # ({/21943486-c391a1f7})

[comment]: # ({487e5b60-5e488d60})
##### Plugins.SystemRun.LogRemoteCommands

Habilita o registro dos comandos shell executados como avisos.
Os comandos serão registrados apenas se executados remotamente.
As entradas de log não serão criadas se system.run\[\] for executado localmente pelos parâmetros HostMetadataItem, HostInterfaceItem ou HostnameItem.

Padrão: `0`<br>
Valores: 0 - desabilitado, 1 - habilitado

[comment]: # ({/487e5b60-5e488d60})

[comment]: # ({ab2236de-60653974})
##### PluginSocket

O caminho para o soquete UNIX para comunicações de plug-in carregáveis.

Padrão: `/tmp/agent.plugin.sock`

[comment]: # ({/ab2236de-60653974})

[comment]: # ({14afe8ce-1bc7efe1})
##### PluginTimeout

O tempo limite para conexões com plug-ins carregáveis, em segundos.

Padrão: `Timeout`<br>
Intervalo: 1-30

[comment]: # ({/14afe8ce-1bc7efe1})

[comment]: # ({3d47a4c2-cc91d3f3})
##### RefreshActiveChecks

Com que frequência a lista de verificações ativas é atualizada, em segundos.
Observe que, após falhar ao atualizar as verificações ativas, a próxima atualização será tentada em 60 segundos.

Padrão: `5`<br>
Intervalo: 1-86400

[comment]: # ({/3d47a4c2-cc91d3f3})

[comment]: # ({bb2bfe8d-26a8e7e8})
##### Server

Uma lista de endereços IP separados por vírgula, opcionalmente na notação CIDR, ou nomes DNS de servidores Zabbix ou proxies Zabbix.
Conexões de entrada serão aceitas apenas dos hosts listados aqui.
Se o suporte a IPv6 estiver habilitado, então '127.0.0.1', '::127.0.0.1', '::ffff:127.0.0.1' são tratados igualmente e '::/0' permitirá qualquer endereço IPv4 ou IPv6.
'0.0.0.0/0' pode ser usado para permitir qualquer endereço IPv4.
Espaços são permitidos.
Se este parâmetro não for especificado, desabilita as verificações passivas e o agent não irá escutar em nenhuma porta TCP.

Exemplo:

```default
Server=127.0.0.1,192.168.1.0/24,::1,2001:db8::/32,zabbix.example.com
```

[comment]: # ({/bb2bfe8d-26a8e7e8})

[comment]: # ({06a586ad-c466b0b1})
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
ServerActive=127.0.0.1:20051,zabbix.domain,[::1]:30051,::1,[12fc::1]
```

Exemplo para alta disponibilidade:

```default
ServerActive=zabbix.cluster.node1;zabbix.cluster.node2:20051;zabbix.cluster.node3
```

Exemplo para alta disponibilidade com dois clusters e um server:

```default
ServerActive=zabbix.cluster.node1;zabbix.cluster.node2:20051,zabbix.cluster2.node1;zabbix.cluster2.node2,zabbix.domain
```

[comment]: # ({/06a586ad-c466b0b1})

[comment]: # ({76194937-5212a055})
##### SourceIP

O endereço IP de origem para:

-   conexões de saída para o Zabbix server ou Zabbix proxy.
-   fazer conexões ao executar alguns items (web.page.get, net.tcp.port, etc.).

[comment]: # ({/76194937-5212a055})

[comment]: # ({7d3f343b-14a0e16c})
##### StatusPort

Se definido, o agente escutará nessa porta as solicitações de status HTTP (http://localhost:<port>/status).

Intervalo: 1024-32767

[comment]: # ({/7d3f343b-14a0e16c})

[comment]: # ({4f69df7d-c0cd090f})
##### Timeout

Especifica quanto tempo esperar (em segundos) para estabelecer conexão e trocar dados com o Zabbix proxy ou server.<br>

Este parâmetro define a duração de várias operações de comunicação, incluindo:

-   aguardar uma resposta do Zabbix server;
-   enviar solicitações ao Zabbix server, incluindo solicitações de configuração de item e dados de item em [verificações ativas](/manual/appendix/items/activepassive#active-checks);
-   recuperar dados de log através do logfile;
-   enviar mensagens de heartbeat;
-   duração máxima para verificações `vfs.*`;
-   servir como fallback em cenários onde um server ou proxy anterior à versão 7.0 envia verificações sem timeouts.

Este timeout **não** será usado para aquelas verificações de agent que possuem configurações de timeout configuráveis no frontend (em nível global, proxy ou por item).

Padrão: `3`<br>
Intervalo: 1-30

[comment]: # ({/4f69df7d-c0cd090f})

[comment]: # ({2200adc7-50f15389})
##### TLSAccept

As conexões de entrada a serem aceitas.
Usado para verificações passivas.
Vários valores podem ser especificados, separados por vírgula:<br>*unencrypted* - aceita conexões sem criptografia (padrão)<br>*psk* - aceita conexões com TLS e uma chave pré-compartilhada (PSK)<br>*cert* - aceita conexões com TLS e um certificado

Obrigatório: sim, se os parâmetros de certificado TLS ou PSK forem definidos (mesmo para conexão *unencrypted*); caso contrário, não

[comment]: # ({/2200adc7-50f15389})

[comment]: # ({65d07bda-7014d327})
##### TLSCAFile

O nome completo do caminho do arquivo que contém os certificados da(s) CA(s) de nível superior para verificação de certificados de pares, usados para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/65d07bda-7014d327})

[comment]: # ({005f60f1-76da8f86})
##### TLSCertFile

O nome completo do caminho do arquivo que contém o certificado do agente ou a cadeia de certificados, usado para comunicações criptografadas com os componentes do Zabbix.

[comment]: # ({/005f60f1-76da8f86})

[comment]: # ({1386712f-3c67b889})
##### TLSCipherAll

A string de cifra do OpenSSL (TLS 1.2).
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.

Exemplo:

```default
EECDH+aRSA+AES128:RSA+aRSA+AES128:kECDHEPSK+AES128:kPSK+AES128
```

Este parâmetro é suportado a partir do Zabbix 7.0.4.

[comment]: # ({/1386712f-3c67b889})

[comment]: # ({24f973d5-5901c92f})
##### TLSCipherAll13

A string de cifra do OpenSSL (TLS 1.3) para OpenSSL 1.1.1 ou mais recente.
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.

Exemplo:

```default
TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
```

Este parâmetro é suportado desde o Zabbix 7.0.4.

[comment]: # ({/24f973d5-5901c92f})

[comment]: # ({c3f8a3ae-d2168e5a})
##### TLSCipherCert

A string de cifra do OpenSSL (TLS 1.2).
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.

Exemplo:

```default
EECDH+aRSA+AES128:RSA+aRSA+AES128
```

Observe que este parâmetro não pode ser usado junto com `TLSAccept=cert,psk`; para conexão por certificado (`TLSConnect=cert`) use TLSCipherAll.

Este parâmetro é suportado a partir do Zabbix 7.0.4.

[comment]: # ({/c3f8a3ae-d2168e5a})

[comment]: # ({e4eceba6-e601e8df})
##### TLSCipherCert13

A string de cifra do OpenSSL (TLS 1.3) para OpenSSL 1.1.1 ou mais recente.
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.

Observe que este parâmetro não pode ser usado junto com `TLSAccept=cert,psk`; para conexão por certificado (`TLSConnect=cert`) use TLSCipherAll13 em vez disso.

Este parâmetro é suportado desde o Zabbix 7.0.4.

[comment]: # ({/e4eceba6-e601e8df})

[comment]: # ({f5e2f52d-5687834f})
##### TLSCipherPSK

A string de cifra do OpenSSL (TLS 1.2).
Substitui os critérios de seleção do conjunto de cifras padrão para criptografia baseada em PSK.

Exemplo:

```default
kECDHEPSK+AES128:kPSK+AES128
```

Este parâmetro é suportado a partir do Zabbix 7.0.4.

[comment]: # ({/f5e2f52d-5687834f})

[comment]: # ({c13b5d42-bad7e82b})
##### TLSCipherPSK13

A string de cifra do OpenSSL (TLS 1.3) para OpenSSL 1.1.1 ou mais recente.
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.

Exemplo:

```default
TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
```

Este parâmetro é suportado desde o Zabbix 7.0.4.

[comment]: # ({/c13b5d42-bad7e82b})

[comment]: # ({e2ebc18f-48c650d6})
##### TLSConnect

Como o agent deve se conectar ao Zabbix server ou proxy.
Usado para verificações ativas.
Apenas um valor pode ser especificado:<br>*unencrypted* - conectar sem criptografia (padrão)<br>*psk* - conectar usando TLS e uma chave pré-compartilhada (PSK)<br>*cert* - conectar usando TLS e um certificado

Obrigatório: sim, se os parâmetros de certificado TLS ou PSK forem definidos (mesmo para conexão *unencrypted*); caso contrário, não

[comment]: # ({/e2ebc18f-48c650d6})

[comment]: # ({ad4dc889-9039238d})
##### TLSCRLFile

O caminho completo do arquivo contendo certificados revogados.
Este parâmetro é usado para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/ad4dc889-9039238d})

[comment]: # ({c2aa4315-27bba150})
##### TLSKeyFile

O nome completo do caminho do arquivo que contém a chave privada do agente, usada para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/c2aa4315-27bba150})

[comment]: # ({11defa44-e05527e5})
##### TLSPSKFile

O nome completo do caminho do arquivo que contém a chave pré-compartilhada do agente, usada para comunicações criptografadas com o servidor Zabbix.

[comment]: # ({/11defa44-e05527e5})

[comment]: # ({92d3eff0-4365ff43})
##### TLSPSKIdentity

A string de identidade da chave pré-compartilhada, usada para comunicações criptografadas com o servidor Zabbix.

[comment]: # ({/92d3eff0-4365ff43})

[comment]: # ({ae5c568f-8a75a0d0})
##### TLSServerCertIssuer

O emissor do certificado do servidor (proxy) permitido.

[comment]: # ({/ae5c568f-8a75a0d0})

[comment]: # ({fb69617f-f59b720f})
##### TLSServerCertSubject

O assunto do certificado do servidor (proxy) permitido.

[comment]: # ({/fb69617f-f59b720f})

[comment]: # ({8fffe818-29d4cb8b})
##### UnsafeUserParameters

Permitir que todos os caracteres sejam passados como argumentos para parâmetros definidos pelo usuário.
Os seguintes caracteres não são permitidos: \\ ' " \` \* ? \[ \] { } \~ $ ! & ; ( ) < > \| \# @<br>Além disso, caracteres de nova linha não são permitidos.

Padrão: `0`<br>
Valores: 0 - não permitir, 1 - permitir

[comment]: # ({/8fffe818-29d4cb8b})

[comment]: # ({1a5d86ec-d6a6fd16})
##### UserParameter

Um parâmetro definido pelo usuário para monitoramento.
Pode haver vários parâmetros definidos pelo usuário.<br>Formato: UserParameter=<key>,<comando shell><br>Observe que o comando shell não deve retornar uma string vazia ou apenas EOL.
Comandos shell podem ter caminhos relativos, se o parâmetro UserParameterDir for especificado.

Exemplo:

```default
UserParameter=system.test,who|wc -l
UserParameter=check_cpu,./custom_script.sh
```

[comment]: # ({/1a5d86ec-d6a6fd16})

[comment]: # ({0a46abda-7246224d})
##### UserParameterDir

O caminho de pesquisa padrão para comandos UserParameter.
Se usado, o agent mudará seu diretório de trabalho para o especificado aqui antes de executar um comando.
Assim, os comandos UserParameter podem ter um prefixo relativo `./` em vez de um caminho completo.<br>Apenas uma entrada é permitida.

Exemplo:

```default
UserParameterDir=/opt/myscripts
```

[comment]: # ({/0a46abda-7246224d})

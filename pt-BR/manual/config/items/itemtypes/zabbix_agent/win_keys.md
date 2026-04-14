[comment]: # attributes: notoc

[comment]: # ({b4010b02-071dd107})
# 2 Agent Zabbix para Windows

[comment]: # ({/b4010b02-071dd107})

[comment]: # ({64ccc26c-bfb617f2})
### Visão geral

Os items do agent Zabbix para Windows são apresentados em duas listas:

-   [Itens compartilhados](#shared-items) - as chaves de item que são compartilhadas com o agent Zabbix para UNIX;
-   [Itens específicos do Windows](#windows-specific-items) - as chaves de item que são suportadas **apenas** no Windows.

Observe que todas as chaves de item suportadas pelo agent Zabbix no Windows também são suportadas pela nova geração do agent Zabbix 2.
Veja as [chaves de item adicionais](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2) que você pode usar apenas com o agent 2.

Veja também: [Permissões mínimas para itens do Windows](/manual/appendix/items/win_permissions)

[comment]: # ({/64ccc26c-bfb617f2})

[comment]: # ({f0eab6aa-52f3ae09})
### Itens compartilhados

A tabela abaixo lista os itens do agent Zabbix que são suportados no Windows e são compartilhados com o agent Zabbix UNIX:

-   A chave do item é um link para detalhes completos do item do agent Zabbix UNIX
-   Comentários relevantes para o Windows estão incluídos

|Chave do item|Descrição|Grupo de itens|
|--|-------|-|
|[log](/manual/config/items/itemtypes/zabbix_agent#log)|O monitoramento de um arquivo de log. Este item não é suportado para o Log de Eventos do Windows.<br>O parâmetro `persistent_dir` não é suportado no Windows.|[Monitoramento de log](/manual/config/items/itemtypes/log_items)|
|[log.count](/manual/config/items/itemtypes/zabbix_agent#log.count)|A contagem de linhas correspondentes em um arquivo de log monitorado. Este item não é suportado para o Log de Eventos do Windows.<br>O parâmetro `persistent_dir` não é suportado no Windows.|^|
|[logrt](/manual/config/items/itemtypes/zabbix_agent#logrt)|O monitoramento de um arquivo de log que é rotacionado. Este item não é suportado para o Log de Eventos do Windows.<br>O parâmetro `persistent_dir` não é suportado no Windows.|^|
|[logrt.count](/manual/config/items/itemtypes/zabbix_agent#logrt.count)|A contagem de linhas correspondentes em um arquivo de log monitorado que é rotacionado. Este item não é suportado para o Log de Eventos do Windows.<br>O parâmetro `persistent_dir` não é suportado no Windows.|^|
|[modbus.get](/manual/config/items/itemtypes/zabbix_agent#modbus)|Lê dados Modbus.|Modbus|
|[net.dns](/manual/config/items/itemtypes/zabbix_agent#net.dns)|Verifica se o serviço DNS está ativo.<br>Os parâmetros `ip`, `timeout` e `count` são ignorados no Windows, a menos que esteja usando o agent Zabbix 2.|Rede|
|[net.dns.perf](/manual/config/items/itemtypes/zabbix_agent#net.dns.perf)|Verifica o desempenho de um serviço DNS.<br>Os parâmetros `ip`, `timeout` e `count` são ignorados no Windows, a menos que esteja usando o agent Zabbix 2.|^|
|[net.dns.record](/manual/config/items/itemtypes/zabbix_agent#net.dns.record)|Executa uma consulta DNS.<br>Os parâmetros `ip`, `timeout` e `count` são ignorados no Windows, a menos que esteja usando o agent Zabbix 2.|^|
|[net.if.discovery](/manual/config/items/itemtypes/zabbix_agent#net.if.discovery)|A lista de interfaces de rede.<br>Algumas versões do Windows (por exemplo, Server 2008) podem exigir as atualizações mais recentes instaladas para suportar caracteres não ASCII nos nomes das interfaces.|^|
|[net.if.in](/manual/config/items/itemtypes/zabbix_agent#net.if.in)|As estatísticas de tráfego de entrada em uma interface de rede.<br>No Windows, o item obtém valores de contadores de 64 bits, se disponíveis. Os contadores de estatísticas de interface de 64 bits foram introduzidos no Windows Vista e Windows Server 2008. Se os contadores de 64 bits não estiverem disponíveis, o agent usa contadores de 32 bits.<br>Nomes de interface multibyte no Windows são suportados.<br>Você pode obter descrições de interfaces de rede no Windows com os itens net.if.discovery ou net.if.list.|^|
|[net.if.out](/manual/config/items/itemtypes/zabbix_agent#net.if.out)|As estatísticas de tráfego de saída em uma interface de rede.<br>No Windows, o item obtém valores de contadores de 64 bits, se disponíveis. Os contadores de estatísticas de interface de 64 bits foram introduzidos no Windows Vista e Windows Server 2008. Se os contadores de 64 bits não estiverem disponíveis, o agent usa contadores de 32 bits.<br>Nomes de interface multibyte no Windows são suportados.<br>Você pode obter descrições de interfaces de rede no Windows com os itens net.if.discovery ou net.if.list.|^|
|[net.if.total](/manual/config/items/itemtypes/zabbix_agent#net.if.total)|A soma das estatísticas de tráfego de entrada e saída em uma interface de rede.<br>No Windows, o item obtém valores de contadores de 64 bits, se disponíveis. Os contadores de estatísticas de interface de 64 bits foram introduzidos no Windows Vista e Windows Server 2008. Se os contadores de 64 bits não estiverem disponíveis, o agent usa contadores de 32 bits.<br>Você pode obter descrições de interfaces de rede no Windows com os itens net.if.discovery ou net.if.list.|^|
|[net.tcp.listen](/manual/config/items/itemtypes/zabbix_agent#net.tcp.listen)|Verifica se esta porta TCP está no estado LISTEN.|^|
|[net.tcp.port](/manual/config/items/itemtypes/zabbix_agent#net.tcp.port)|Verifica se é possível fazer uma conexão TCP com a porta especificada.|^|
|[net.tcp.service](/manual/config/items/itemtypes/zabbix_agent#net.tcp.service)|Verifica se um serviço está em execução e aceitando conexões TCP.<br>A verificação de LDAP e HTTPS no Windows só é suportada pelo agent Zabbix 2.|^|
|[net.tcp.service.perf](/manual/config/items/itemtypes/zabbix_agent#net.tcp.service.perf)|Verifica o desempenho de um serviço TCP.<br>A verificação de LDAP e HTTPS no Windows só é suportada pelo agent Zabbix 2.|^|
|[net.tcp.socket.count](/manual/config/items/itemtypes/zabbix_agent#net.tcp.socket.count)|Retorna o número de sockets TCP que correspondem aos parâmetros.<br>Este item é suportado no Linux pelo agent Zabbix, mas no Windows é suportado apenas pelo [agent Zabbix 2](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2) no Windows 64 bits.|^|
|[net.udp.service](/manual/config/items/itemtypes/zabbix_agent#net.udp.service)|Verifica se um serviço está em execução e respondendo a solicitações UDP.|^|
|[net.udp.service.perf](/manual/config/items/itemtypes/zabbix_agent#net.udp.service.perf)|Verifica o desempenho de um serviço UDP.|^|
|[net.udp.socket.count](/manual/config/items/itemtypes/zabbix_agent#net.udp.socket.count)|Retorna o número de sockets UDP que correspondem aos parâmetros.<br>Este item é suportado no Linux pelo agent Zabbix, mas no Windows é suportado apenas pelo [agent Zabbix 2](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2) no Windows 64 bits.|^|
|[proc.get](/manual/config/items/itemtypes/zabbix_agent#proc.get)|A lista de processos do SO e seus parâmetros.<br>O parâmetro `cmdline` não é suportado no Windows.|Processos|
|[proc.num](/manual/config/items/itemtypes/zabbix_agent#proc.num)|O número de processos.<br>No Windows, apenas os parâmetros `name` e `user` são suportados.|^|
|[system.cpu.discovery](/manual/config/items/itemtypes/zabbix_agent#system.cpu.discovery)|A lista de CPUs/núcleos de CPU detectados.|Sistema|
|[system.cpu.load](/manual/config/items/itemtypes/zabbix_agent#system.cpu.load)|A carga da CPU.<br>Quando um processo coletor é iniciado no agent Zabbix, os seguintes contadores de desempenho são inicializados e posteriormente usados para este item: `\System\Processor Queue Length`|^|
|[system.cpu.num](/manual/config/items/itemtypes/zabbix_agent#system.cpu.num)|O número de CPUs.|^|
|[system.cpu.util](/manual/config/items/itemtypes/zabbix_agent#system.cpu.util)|A porcentagem de utilização da CPU.<br>O valor é adquirido usando o contador de desempenho *Processor Time*. Observe que, desde o Windows 8, o Gerenciador de Tarefas mostra a utilização da CPU com base no contador de desempenho *Processor Utility*, enquanto nas versões anteriores era o contador *Processor Time* (veja [mais detalhes](/manual/appendix/items/system_cpu_util)).<br>*system* é o único parâmetro `type` suportado no Windows.|^|
|[system.hostname](/manual/config/items/itemtypes/zabbix_agent#system.hostname)|O nome do host do sistema.<br>O valor é adquirido pelas funções GetComputerName() (para **netbios**), GetComputerNameExA() (para **fqdn**) ou gethostname() (para **host**) no Windows.<br>Veja também uma [descrição mais detalhada](/manual/appendix/install/windows_agent#configuring-agent).|^|
|[system.localtime](/manual/config/items/itemtypes/zabbix_agent#system.localtime)|A hora do sistema.|^|
|[system.run](/manual/config/items/itemtypes/zabbix_agent#system.run)|Executa o comando especificado no host.|^|
|[system.sw.arch](/manual/config/items/itemtypes/zabbix_agent#system.sw.arch)|As informações de arquitetura de software.|^|
|[system.sw.os](/manual/config/items/itemtypes/zabbix_agent#system.sw.os)|As informações do sistema operacional.|^|
|[system.sw.os.get](/manual/config/items/itemtypes/zabbix_agent/#system.sw.os.get)|Informações detalhadas sobre o sistema operacional (versão, tipo, nome da distribuição, versão menor e maior, etc).|^|
|[system.swap.size](/manual/config/items/itemtypes/zabbix_agent#system.swap.size)|O tamanho do espaço de swap em bytes ou em porcentagem do total.<br>O parâmetro de tipo `pused` é suportado no Linux pelo agent Zabbix, mas no Windows é suportado apenas pelo [agent Zabbix 2](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2).<br>Observe que esta chave pode relatar tamanho/porcentagem de swap incorretos em plataformas Windows virtualizadas (VMware ESXi, VirtualBox). Neste caso, você pode usar a chave `perf_counter[\700(_Total)\702]` para obter a porcentagem correta de swap.|^|
|[system.uname](/manual/config/items/itemtypes/zabbix_agent#system.uname)|Identificação do sistema.<br>No Windows, o valor para este item é obtido das classes WMI Win32\_OperatingSystem e Win32\_Processor. O nome do SO (incluindo edição) pode ser traduzido para o idioma de exibição do usuário. Em algumas versões do Windows, contém símbolos de marca registrada e espaços extras.|^|
|[system.uptime](/manual/config/items/itemtypes/zabbix_agent#system.uptime)|O tempo de atividade do sistema em segundos.|^|
|[vfs.dir.count](/manual/config/items/itemtypes/zabbix_agent#vfs.dir.count)|A contagem de entradas do diretório.<br>No Windows, links simbólicos de diretório são ignorados e hard links são contados apenas uma vez.|Sistemas de arquivos virtuais|
|[vfs.dir.get](/manual/config/items/itemtypes/zabbix_agent#vfs.dir.get)|A lista de entradas do diretório.<br>No Windows, links simbólicos de diretório são ignorados e hard links são contados apenas uma vez.|^|
|[vfs.dir.size](/manual/config/items/itemtypes/zabbix_agent#vfs.dir.size)|O tamanho do diretório.<br>No Windows, qualquer link simbólico é ignorado e hard links são considerados apenas uma vez.|^|
|[vfs.file.cksum](/manual/config/items/itemtypes/zabbix_agent#vfs.file.cksum)|O checksum do arquivo, calculado pelo algoritmo UNIX cksum.|^|
|[vfs.file.contents](/manual/config/items/itemtypes/zabbix_agent#vfs.file.contents)|Recuperando o conteúdo de um arquivo.|^|
|[vfs.file.exists](/manual/config/items/itemtypes/zabbix_agent#vfs.file.exists)|Verifica se o arquivo existe.<br>No Windows, as aspas duplas devem ser escapadas com barra invertida '\\' e toda a chave do item deve ser colocada entre aspas duplas ao usar o utilitário de linha de comando para chamar zabbix\_get.exe ou agent2.<br>Observe que o item pode se tornar não suportado no Windows se um diretório for pesquisado dentro de um diretório inexistente, por exemplo, `vfs.file.exists[C:\no\dir,dir]` (onde 'no' não existe).|^|
|[vfs.file.get](/manual/config/items/itemtypes/zabbix_agent#vfs.file.get)|Retorna informações sobre um arquivo.<br>Tipos de arquivo suportados no Windows: arquivo regular, diretório, link simbólico|^|
|[vfs.file.md5sum](/manual/config/items/itemtypes/zabbix_agent#vfs.file.md5sum)|O checksum MD5 do arquivo.|^|
|[vfs.file.owner](/manual/config/items/itemtypes/zabbix_agent#vfs.file.owner)|Recupera o proprietário de um arquivo.|^|
|[vfs.file.regexp](/manual/config/items/itemtypes/zabbix_agent#vfs.file.regexp)|Recupera uma string no arquivo.|^|
|[vfs.file.regmatch](/manual/config/items/itemtypes/zabbix_agent#vfs.file.regmatch)|Encontra uma string no arquivo.|^|
|[vfs.file.size](/manual/config/items/itemtypes/zabbix_agent#vfs.file.size)|O tamanho do arquivo.|^|
|[vfs.file.time](/manual/config/items/itemtypes/zabbix_agent#vfs.file.time)|As informações de tempo do arquivo.<br>No Windows XP, `vfs.file.time[file,change]` pode ser igual a `vfs.file.time[file,access]`.|^|
|[vfs.fs.discovery](/manual/config/items/itemtypes/zabbix_agent#vfs.fs.discovery)|A lista de sistemas de arquivos montados com seu tipo e opções de montagem.<br>A macro {#FSLABEL} é suportada no Windows.|^|
|[vfs.fs.get](/manual/config/items/itemtypes/zabbix_agent#vfs.fs.get)|A lista de sistemas de arquivos montados com seu tipo, espaço em disco disponível, estatísticas de inode e opções de montagem.<br>A macro {#FSLABEL} é suportada no Windows.|^|
|[vfs.fs.size](/manual/config/items/itemtypes/zabbix_agent#vfs.fs.size)|O espaço em disco em bytes ou em porcentagem do total.|^|
|[vm.memory.size](/manual/config/items/itemtypes/zabbix_agent#vm.memory.size)|O tamanho da memória em bytes ou em porcentagem do total.|Memória virtual|
|[web.page.get](/manual/config/items/itemtypes/zabbix_agent#web.page.get)|Obtém o conteúdo de uma página web.|Monitoramento web|
|[web.page.perf](/manual/config/items/itemtypes/zabbix_agent#web.page.perf)|O tempo de carregamento de uma página web completa.|^|
|[web.page.regexp](/manual/config/items/itemtypes/zabbix_agent#web.page.regexp)|Encontra uma string na página web.|^|
|[agent.hostmetadata](/manual/config/items/itemtypes/zabbix_agent#agent.hostmetadata)|Os metadados do host do agent.|Zabbix|
|[agent.hostname](/manual/config/items/itemtypes/zabbix_agent#agent.hostname)|O nome do host do agent.|^|
|[agent.ping](/manual/config/items/itemtypes/zabbix_agent#agent.ping)|A verificação de disponibilidade do agent.|^|
|[agent.variant](/manual/config/items/itemtypes/zabbix_agent#agent.variant)|A variante do agent Zabbix (agent Zabbix ou agent Zabbix 2).|^|
|[agent.version](/manual/config/items/itemtypes/zabbix_agent#agent.version)|A versão do agent Zabbix.|^|
|[zabbix.stats](/manual/config/items/itemtypes/zabbix_agent#zabbix.stats)|Retorna um conjunto de métricas internas do server ou proxy Zabbix remotamente.|^| 
|[zabbix.stats](/manual/config/items/itemtypes/zabbix_agent#zabbix.stats.two)|Retorna o número de itens monitorados na fila que estão atrasados no server ou proxy Zabbix remotamente.|^|

[comment]: # ({/f0eab6aa-52f3ae09})

[comment]: # ({e3b1ac1b-2356bb2e})
### Itens específicos do Windows

A tabela fornece detalhes sobre as chaves de item que são suportadas **apenas** pelo agent Zabbix para Windows.

Itens específicos do Windows às vezes são equivalentes aproximados de um item de agent semelhante, por exemplo, `proc_info`, suportado no Windows, corresponde aproximadamente ao item `proc.mem`, não suportado no Windows.

A chave do item é um link para detalhes completos da chave do item.

|Chave do item|Descrição|Grupo de item|
|--|-------|-|
|[eventlog](#eventlog)|Monitoramento do log de eventos do Windows.|Monitoramento de log|
|[eventlog.count](#eventlog.count)|A contagem de linhas no log de eventos do Windows.|^|
|[net.if.list](#net.if.list)|A lista de interfaces de rede (inclui tipo de interface, status, endereço IPv4, descrição).|Rede|
|[perf_counter](#perf.counter)|O valor de qualquer contador de desempenho do Windows.|Contadores de desempenho|
|[perf_counter_en](#perf.counter.en)|O valor de qualquer contador de desempenho do Windows em inglês.|^|
|[perf_instance.discovery](#perf.instance.discovery)|A lista de instâncias de objeto dos contadores de desempenho do Windows.|^|
|[perf_instance_en.discovery](#perf.instance.en.discovery)|A lista de instâncias de objeto dos contadores de desempenho do Windows, descobertas usando os nomes dos objetos em inglês.|^|
|[proc_info](#proc.info)|Várias informações sobre processos específicos.|Processos|
|[registry.data](#registry.data)|Retorna dados para o nome de valor especificado na chave do Registro do Windows.|Registro|
|[registry.get](#registry.get)|A lista de valores ou chaves do Registro do Windows localizados na chave fornecida.|^|
|[service.discovery](#service.discovery)|A lista de serviços do Windows.|Serviços|
|[service.info](#service.info)|Informações sobre um serviço.|^|
|[services](#services)|A listagem de serviços.|^|
|[vm.vmemory.size](#vm.vmemory.size)|O tamanho da memória virtual em bytes ou em porcentagem do total.|Memória virtual|
|[wmi.get](#wmi.get)|Executa uma consulta WMI e retorna o primeiro objeto selecionado.|WMI|
|[wmi.getall](#wmi.getall)|Executa uma consulta WMI e retorna toda a resposta.|^|

[comment]: # ({/e3b1ac1b-2356bb2e})

[comment]: # ({dc120678-3077d649})
### Detalhes da chave do item

Parâmetros sem colchetes angulares são obrigatórios.
Parâmetros marcados com colchetes angulares **<** **>** são opcionais.

[comment]: # ({/dc120678-3077d649})

[comment]: # ({09192000-ea4d4b73})
##### eventlog[name,<regexp>,<severity>,<source>,<eventid>,<maxlines>,<mode>] {#eventlog}

<br>
Monitoramento de log de eventos.<br>
Valor de retorno: *Log*.

Parâmetros:

-   **name** - o nome do canal do log de eventos (*Nome do Log* na interface do Visualizador de Eventos);<br>
-   **regexp** - uma [expressão regular](/manual/regular_expressions#overview) descrevendo o padrão necessário (diferencia maiúsculas de minúsculas);<br>
-   **severity** - uma expressão regular descrevendo a severidade (não diferencia maiúsculas de minúsculas).
Este parâmetro aceita uma expressão regular baseada nos seguintes valores: "Information", "Warning", "Error", "Critical", "Verbose" (executando no Windows Vista ou mais recente).<br>
-   **source** - uma expressão regular descrevendo o identificador da fonte (não diferencia maiúsculas de minúsculas);<br>
-   **eventid** - uma expressão regular descrevendo o(s) identificador(es) do evento (diferencia maiúsculas de minúsculas);<br>
-   **maxlines** - o número máximo de novas linhas por segundo que o agent enviará para o Zabbix server ou proxy.
Este parâmetro sobrescreve o valor de 'MaxLinesPerSecond' em [zabbix\_agentd.conf](/manual/appendix/config/zabbix_agentd_win).<br>
-   **mode** - valores possíveis: *all* (padrão) ou *skip* - ignora o processamento de dados antigos (afeta apenas itens recém-criados).

Comentários:

-   O item deve ser configurado como uma [verificação ativa](/manual/appendix/items/activepassive#active_checks);
-   O agent não consegue enviar eventos do log "Forwarded events";
-   O Windows Eventing 6.0 é suportado;
-   Selecionar um [tipo de informação](/manual/config/items/item#configuration) diferente de Log para este item resultará na perda do timestamp local, bem como das informações de severidade e fonte do log;
-   Veja também informações adicionais sobre [monitoramento de logs](/manual/config/items/itemtypes/log_items).

Exemplos:

```default
eventlog[Application]
eventlog[Microsoft-Windows-Application-Experience/Program-Compatibility-Assistant]
eventlog[Security,,"Failure Audit",,^(529|680)$]
eventlog[System,,"Warning|Error"]
eventlog[System,,,,^1$]
eventlog[Windows PowerShell,,,,,,skip]
eventlog[System,,,,@TWOSHORT] #aqui uma expressão regular personalizada chamada `TWOSHORT` é referenciada (definida como tipo *Result is TRUE*, sendo a expressão em si `^1$|^70$`).
```

[comment]: # ({/09192000-ea4d4b73})

[comment]: # ({de015786-6c3a66c7})
##### eventlog.count[name,<regexp>,<severity>,<source>,<eventid>,<maxproclines>,<mode>] {#eventlog.count}

<br>
A contagem de linhas no log de eventos do Windows.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **name** - o nome do canal do log de eventos (*Nome do Log* na interface do Visualizador de Eventos);<br>
-   **regexp** - uma [expressão regular](/manual/regular_expressions#overview) descrevendo o padrão necessário (diferencia maiúsculas de minúsculas);<br>
-   **severity** - uma expressão regular descrevendo a severidade (não diferencia maiúsculas de minúsculas).
Este parâmetro aceita uma expressão regular baseada nos seguintes valores: "Information", "Warning", "Error", "Critical", "Verbose" (executando no Windows Vista ou mais recente).<br>
-   **source** - uma expressão regular descrevendo o identificador da fonte (não diferencia maiúsculas de minúsculas);<br>
-   **eventid** - uma expressão regular descrevendo o(s) identificador(es) do evento (diferencia maiúsculas de minúsculas);<br>
-   **maxproclines** - o número máximo de novas linhas por segundo que o agent irá analisar (não pode exceder 10000).
O valor padrão é 10*'MaxLinesPerSecond' em [zabbix_agentd.conf](/manual/appendix/config/zabbix_agentd_win).<br>
-   **mode** - valores possíveis: *all* (padrão) ou *skip* - ignora o processamento de dados antigos (afeta apenas os itens recém-criados).

Comentários:

-   O item deve ser configurado como uma [verificação ativa](/manual/appendix/items/activepassive#active_checks);
-   O agent não consegue enviar eventos do log "Forwarded events";
-   O Windows Eventing 6.0 é suportado;
-   Selecionar um [tipo de informação](/manual/config/items/item#configuration) diferente de Log para este item levará à perda do timestamp local, bem como das informações de severidade e fonte do log;
-   Veja também informações adicionais sobre [monitoramento de logs](/manual/config/items/itemtypes/log_items).

Exemplos:

```default
eventlog.count[System,,"Warning|Error"]
eventlog.count[Windows PowerShell,,,,,,skip]
```

[comment]: # ({/de015786-6c3a66c7})

[comment]: # ({6ffc2a7f-2304e84f})
##### net.if.list {#net.if.list}

<br>
A lista de interfaces de rede (inclui tipo de interface, status, endereço IPv4, descrição).<br>
Valor de retorno: *Texto*.

Comentários:

-   Nomes de interface multibyte são suportados;
-   Interfaces desabilitadas não são listadas;
-   Ativar/desativar alguns componentes pode alterar a ordem no nome da interface do Windows;
-   Algumas versões do Windows (por exemplo, Server 2008) podem exigir as últimas atualizações instaladas para suportar caracteres não ASCII nos nomes das interfaces.

[comment]: # ({/6ffc2a7f-2304e84f})

[comment]: # ({e7233190-9a990f49})
##### perf_counter[counter,<interval>] {#perf.counter}

<br>
O valor de qualquer contador de desempenho do Windows.<br>
Valor de retorno: *Integer*, *float*, *string* ou *text* (dependendo da solicitação).

Parâmetros:

-   **counter** - o caminho para o contador;<br>
-   **interval** - os últimos N segundos para armazenar o valor médio.
O `interval` deve estar entre 1 e 900 segundos (inclusive) e o valor padrão é 1.

Comentários:

-   Este item segue caminhos UNC, o que pode ser um [risco de segurança](/manual/best_practices/security/access_control#unc-path-access-on-windows-by-zabbix-agent);
-   `interval` é usado para contadores que requerem mais de uma amostra (como utilização de CPU), portanto, a verificação retorna um valor médio para os últimos "interval" segundos a cada vez;
-   O Performance Monitor pode ser usado para obter a lista de contadores disponíveis.
-   Veja também: [Contadores de desempenho do Windows](/manual/config/items/perfcounters).

[comment]: # ({/e7233190-9a990f49})

[comment]: # ({7b3d5a6d-68dc3c35})
##### perf_counter_en[counter,<interval>] {#perf.counter.en}

<br>
O valor de qualquer contador de desempenho do Windows em inglês.<br>
Valor de retorno: *Integer*, *float*, *string* ou *text* (dependendo da solicitação).

Parâmetros:

-   **counter** - o caminho para o contador em inglês;<br>
-   **interval** - os últimos N segundos para armazenar o valor médio.
O `interval` deve estar entre 1 e 900 segundos (inclusive) e o valor padrão é 1.

Comentários:

-   Este item segue caminhos UNC, o que pode ser um [risco de segurança](/manual/best_practices/security/access_control#unc-path-access-on-windows-by-zabbix-agent);
-   `interval` é usado para contadores que requerem mais de uma amostra (como utilização de CPU), então a verificação retorna um valor médio para os últimos "interval" segundos a cada vez;
-   Este item é suportado apenas no **Windows Server 2008/Vista** e superior;
-   Você pode encontrar a lista de strings em inglês visualizando a seguinte chave de registro: `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Perflib\009`.

[comment]: # ({/7b3d5a6d-68dc3c35})

[comment]: # ({d67435ef-f4ce8a45})
##### perf_instance.discovery[object] {#perf.instance.discovery}

<br>
A lista de instâncias de objetos dos contadores de desempenho do Windows.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery/examples/windows_perf_instances).<br>
Valor de retorno: *objeto JSON*.

Parâmetro:

-   **object** - o nome do objeto (localizado).

[comment]: # ({/d67435ef-f4ce8a45})

[comment]: # ({a3851d02-817f7111})
##### perf_instance_en.discovery[object] {#perf.instance.en.discovery}

<br>
A lista de instâncias de objeto dos contadores de desempenho do Windows, descobertas usando os nomes de objeto em inglês.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery/examples/windows_perf_instances).<br>
Valor de retorno: *objeto JSON*.

Parâmetro:

-   **object** - o nome do objeto (em inglês).

[comment]: # ({/a3851d02-817f7111})

[comment]: # ({a01b5c11-36e50fdd})
##### proc_info[processo,<atributo>,<tipo>] {#proc.info}

<br>
Várias informações sobre processo(s) específico(s).<br>
Valor de retorno: *Float*.

Parâmetros:

-   **processo** - o nome do processo;<br>
-   **atributo** - o atributo do processo solicitado;<br>
-   **tipo** - o tipo de representação (significativo quando mais de um processo com o mesmo nome existe)

Comentários:

-   Os seguintes `atributos` são suportados:<br>*vmsize* (padrão) - tamanho da memória virtual do processo em Kbytes<br>*wkset* - tamanho do conjunto de trabalho do processo (quantidade de memória física usada pelo processo) em Kbytes<br>*pf* - número de page faults<br>*ktime* - tempo de kernel do processo em milissegundos<br>*utime* - tempo de usuário do processo em milissegundos<br>*io\_read\_b* - número de bytes lidos pelo processo durante operações de I/O<br>*io\_read\_op* - número de operações de leitura realizadas pelo processo<br>*io\_write\_b* - número de bytes gravados pelo processo durante operações de I/O<br>*io\_write\_op* - número de operações de gravação realizadas pelo processo<br>*io\_other\_b* - número de bytes transferidos pelo processo durante operações diferentes de leitura e gravação<br>*io\_other\_op* - número de operações de I/O realizadas pelo processo, exceto leitura e gravação<br>*gdiobj* - número de objetos GDI usados pelo processo<br>*userobj* - número de objetos USER usados pelo processo;<br>
-   Os `tipos` válidos são:<br>*avg* (padrão) - valor médio para todos os processos chamados <processo><br>*min* - valor mínimo entre todos os processos chamados <processo><br>*max* - valor máximo entre todos os processos chamados <processo><br>*sum* - soma dos valores para todos os processos chamados <processo>;
-   Em um sistema 64 bits, é necessário um agent Zabbix 64 bits para que este item funcione corretamente.<br>

Exemplos:

```default
proc_info[iexplore.exe,wkset,sum] #recupera a quantidade de memória física usada por todos os processos do Internet Explorer
proc_info[iexplore.exe,pf,avg] #recupera o número médio de page faults para processos do Internet Explorer
```

[comment]: # ({/a01b5c11-36e50fdd})

[comment]: # ({e623b378-ff3c15dc})
##### registry.data[key,<value name>] {#registry.data}

<br>
Retorna os dados para o nome de valor especificado na chave do Registro do Windows.<br>
Valor de retorno: *Integer*, *string* ou *text* (dependendo do tipo de valor)

Parâmetros:

-   **key** - a chave do registro incluindo a chave raiz; abreviações de raiz (por exemplo, HKLM) são permitidas;
-   **value name** - o nome do valor do registro na chave (string vazia "" por padrão).
O valor padrão é retornado se o nome do valor não for fornecido.

Comentários:

-   Abreviações de raiz suportadas:<br>HKCR - HKEY_CLASSES_ROOT<br>HKCC - HKEY_CURRENT_CONFIG<br>HKCU - HKEY_CURRENT_USER<br>HKCULS - HKEY_CURRENT_USER_LOCAL_SETTINGS<br>HKLM - HKEY_LOCAL_MACHINE<br>HKPD - HKEY_PERFORMANCE_DATA<br>HKPN - HKEY_PERFORMANCE_NLSTEXT<br>HKPT - HKEY_PERFORMANCE_TEXT<br>HKU - HKEY_USERS<br>
-   Chaves com espaços devem ser colocadas entre aspas duplas.

Exemplos:

```default
registry.data["HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting"] #retorna os dados do valor padrão desta chave
registry.data["HKLM\SOFTWARE\Microsoft\Windows\Windows Error Reporting","EnableZip"] #retorna os dados do valor chamado "Enable Zip" nesta chave
```

[comment]: # ({/e623b378-ff3c15dc})

[comment]: # ({94f3cb67-e1a87947})
##### registry.get[key,<mode>,<name regexp>] {#registry.get}

<br>
A lista de valores ou chaves do Registro do Windows localizados na chave fornecida.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **key** - a chave do registro incluindo a chave raiz; abreviações de raiz (por exemplo, HKLM) são permitidas (veja os comentários para registry.data\[\] para ver a lista completa de abreviações);<br>
-   **mode** - valores possíveis:<br>*values* (padrão) ou *keys*;<br>
-   **name regexp** - descobre apenas valores com nomes que correspondam à expressão regular (padrão - descobre todos os valores).
Permitido apenas com *values* como `mode`.

Chaves com espaços devem ser colocadas entre aspas duplas.

Exemplos:

```default
registry.get[HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall,values,"^DisplayName|DisplayVersion$"] #retorna os dados dos valores chamados "DisplayName" ou "DisplayValue" nesta chave.
O JSON incluirá detalhes da chave, última subchave, nome do valor, tipo do valor e dados do valor.
registry.get[HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall,values] #retorna os dados de todos os valores nesta chave.
O JSON incluirá detalhes da chave, última subchave, nome do valor, tipo do valor e dados do valor.
registry.get[HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall,keys] #retorna todas as subchaves desta chave.
O JSON incluirá detalhes da chave e da última subchave.
```

[comment]: # ({/94f3cb67-e1a87947})

[comment]: # ({654ba0d4-e7b67f01})
##### service.discovery {#service.discovery}

<br>
A lista de serviços do Windows.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery/examples/windows_services).<br>
Valor de retorno: *objeto JSON*.

[comment]: # ({/654ba0d4-e7b67f01})

[comment]: # ({20b3ba6b-f01b9c46})
##### service.info[service,<param>] {#service.info}

<br>
Informações sobre um serviço.<br>
Valor de retorno: *Integer* - com `param` como *state*, *startup*; *String* - com `param` como *displayname*, *path*, *user*; *Text* - com `param` como *description*<br>Especificamente para *state*: 0 - em execução, 1 - pausado, 2 - inicialização pendente, 3 - pausa pendente, 4 - continuação pendente, 5 - parada pendente, 6 - parado, 7 - desconhecido, 255 - serviço inexistente<br>Especificamente para *startup*: 0 - automático, 1 - automático atrasado, 2 - manual, 3 - desabilitado, 4 - desconhecido, 5 - inicialização automática por trigger, 6 - inicialização automática atrasada por trigger, 7 - inicialização manual por trigger

Parâmetros:

-   **service** - nome real do serviço ou seu nome de exibição conforme visto no MMC Services snap-in;
-   **param** - *state* (padrão), *displayname*, *path*, *user*, *startup* ou *description*.

Comentários:

-   Items como `service.info[service,state]` e `service.info[service]` retornarão a mesma informação;
-   Somente com `param` como *state* este item retorna um valor para serviços inexistentes (255).

Exemplos:

```default
service.info[SNMPTRAP] - estado do serviço SNMPTRAP;
service.info[SNMP Trap] - estado do mesmo serviço, mas com o nome de exibição especificado;
service.info[EventLog,startup] - o tipo de inicialização do serviço EventLog
```

[comment]: # ({/20b3ba6b-f01b9c46})

[comment]: # ({831913ad-2d4eec00})
##### services[<type>,<state>,<exclude>] {#services}

<br>
A listagem de serviços.<br>
Valor de retorno: *0* - se vazio; *Texto* - a lista de serviços separados por nova linha.

Parâmetros:

-   **type** - *all* (padrão), *automatic*, *manual* ou *disabled*;
-   **state** - *all* (padrão), *stopped*, *started*, *start_pending*, *stop_pending*, *running*, *continue_pending*, *pause_pending* ou *paused*;
-   **exclude** - os serviços a serem excluídos do resultado.
Os serviços excluídos devem ser listados entre aspas duplas, separados por vírgula, sem espaços.

Exemplos:

```default
services[,started] #retorna a lista de serviços iniciados;
services[automatic, stopped] #retorna a lista de serviços parados que deveriam estar em execução;
services[automatic, stopped, "service1,service2,service3"] #retorna a lista de serviços parados que deveriam estar em execução, excluindo os serviços chamados "service1", "service2" e "service3"
```

[comment]: # ({/831913ad-2d4eec00})

[comment]: # ({4fa7eefd-ef131dd0})
##### vm.vmemory.size[<type>] {#vm.vmemory.size}

<br>
O tamanho da memória virtual em bytes ou em porcentagem do total.<br>
Valor de retorno: *Integer* - para bytes; *float* - para porcentagem.

Parâmetro:

-   **type** - valores possíveis: *available* (memória virtual disponível), *pavailable* (memória virtual disponível, em porcentagem), *pused* (memória virtual usada, em porcentagem), *total* (memória virtual total, padrão), ou *used* (memória virtual usada)

Comentários:

-   O monitoramento das estatísticas de memória virtual é baseado em:<br>
    -   Memória virtual total no Windows (física total + tamanho do arquivo de paginação);<br>
    -   A quantidade máxima de memória que o agent Zabbix pode comprometer;<br>
    -   O limite atual de memória comprometida para o sistema ou agent Zabbix, o que for menor.

Exemplo:

```default
vm.vmemory.size[pavailable] #retorna a memória virtual disponível, em porcentagem
```

[comment]: # ({/4fa7eefd-ef131dd0})

[comment]: # ({85c93be4-a80553ac})
##### wmi.get[<namespace>,<query>] {#wmi.get}

<br>
Executa uma consulta WMI e retorna o primeiro objeto selecionado.<br>
Valor de retorno: *Integer*, *float*, *string* ou *text* (dependendo da solicitação).

Parâmetros:

-   **namespace** - o namespace WMI;<br>
-   **query** - a consulta WMI retornando um único objeto.

As consultas WMI são realizadas com [WQL](https://en.wikipedia.org/wiki/WQL).

Exemplo:

```default
wmi.get[root\cimv2,select status from Win32_DiskDrive where Name like '%PHYSICALDRIVE0%'] #retorna o status do primeiro disco físico
```

[comment]: # ({/85c93be4-a80553ac})

[comment]: # ({195d3bf7-8c19f9d3})
##### wmi.getall[<namespace>,<query>] {#wmi.getall}

<br>
Executa uma consulta WMI e retorna toda a resposta.
Pode ser usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery/examples/wmi).<br>
Valor de retorno: *objeto JSON*

Parâmetros:

-   **namespace** - o namespace WMI;<br>
-   **query** - a consulta WMI.

Comentários:

-   As consultas WMI são realizadas com [WQL](https://en.wikipedia.org/wiki/WQL).
-   O [pré-processamento](/manual/config/items/item#item_value_preprocessing) JSONPath pode ser usado para apontar para valores mais específicos no JSON retornado.

Exemplo:

```default
wmi.getall[root\cimv2,select * from Win32_DiskDrive where Name like '%PHYSICALDRIVE%'] #retorna informações de status dos discos físicos
```

[comment]: # ({/195d3bf7-8c19f9d3})

[comment]: # ({f1d2bae4-c2b4f623})
### Monitorando serviços do Windows

Este tutorial fornece instruções passo a passo para configurar o monitoramento de serviços do Windows.
Pressupõe-se que o server e o agent do Zabbix estejam configurados e operacionais.

[comment]: # ({/f1d2bae4-c2b4f623})

[comment]: # ({6042ebf9-110cbb70})
##### Passo 1

Obtenha o nome do serviço.

Você pode obter o nome do serviço acessando o snap-in Serviços do MMC e exibindo as propriedades do serviço.
Na guia *Geral* você deve ver um campo chamado "Nome do serviço".
O valor que segue é o nome que você usará ao configurar um item para monitoramento.
Por exemplo, se você quiser monitorar o serviço "workstation", então seu serviço pode ser: **lanmanworkstation**.

[comment]: # ({/6042ebf9-110cbb70})

[comment]: # ({2ac50c12-d5dd9159})
##### Passo 2

[Configure um item](/manual/config/items/item) para monitorar o serviço.

O item `service.info[service,<param>]` recupera informações sobre um serviço específico.
Dependendo da informação que você precisa, especifique a opção `param`, que aceita os seguintes valores: *displayname*, *state*, *path*, *user*, *startup* ou *description*.
O valor padrão é *state* se `param` não for especificado (`service.info[service]`).

O tipo de valor de retorno depende do `param` escolhido: inteiro para *state* e *startup*; string de caracteres para *displayname*, *path* e *user*; texto para *description*.

Exemplo:

-   *Chave:* `service.info[lanmanworkstation]`
-   *Tipo de informação:* Numérico (sem sinal)

O item `service.info[lanmanworkstation]` irá recuperar informações sobre o estado do serviço como um valor numérico.
Para mapear um valor numérico para uma representação de texto no frontend ("0" como "Em execução", "1" como "Pausado", etc.), você pode configurar o [mapeamento de valores](/manual/config/items/mapping#configuration) no host em que o item está configurado.
Para isso, [vincule o template](/manual/config/templates/linking#linking-a-template) *Windows services by Zabbix agent* ou *Windows services by Zabbix agent active* ao host, ou configure no host um novo mapa de valores baseado no mapa de valores *Windows service state* configurado nos templates mencionados.

Observe que ambos os templates mencionados possuem uma regra de descoberta configurada que irá descobrir serviços automaticamente.
Se você não quiser isso, você pode [desabilitar a regra de descoberta](/manual/web_interface/frontend_sections/data_collection/hosts/discovery) no nível do host assim que o template for vinculado ao host.

[comment]: # ({/2ac50c12-d5dd9159})

[comment]: # ({598a82a0-bee949c4})
### Descoberta de serviços do Windows

[A descoberta de baixo nível](/manual/discovery/low_level_discovery) fornece uma maneira de criar automaticamente items, triggers e gráficos para diferentes entidades em um computador.
O Zabbix pode iniciar automaticamente o monitoramento dos serviços do Windows em sua máquina, sem a necessidade de saber o nome exato de um serviço ou criar items para cada serviço manualmente.
Um filtro pode ser usado para gerar items, triggers e gráficos reais apenas para os serviços de interesse.

[comment]: # ({/598a82a0-bee949c4})

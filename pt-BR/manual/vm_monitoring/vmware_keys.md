[comment]: # attributes: notoc

[comment]: # ({962ef293-e03ef403})
# 1 Chaves de item de monitoramento da VMware

[comment]: # ({/962ef293-e03ef403})

[comment]: # ({c9e49cce-0c5b0b79})
### Visão geral

Esta página fornece detalhes sobre as verificações simples que podem ser usadas para monitorar [ambientes VMware](/manual/vm_monitoring).
As métricas são agrupadas pelo destino do monitoramento.

[comment]: # ({/c9e49cce-0c5b0b79})

[comment]: # ({32af35ed-33fb12b3})
### Chaves de item suportadas

As chaves de item são listadas sem parâmetros e informações adicionais. Clique na chave do item para ver os detalhes completos.

|Chave do item|Descrição|Grupo de item|
|--|-------|-|
|[vmware.eventlog](#vmware.eventlog)|O log de eventos do VMware.|Serviço geral|
|[vmware.fullname](#vmware.fullname)|O nome completo do serviço VMware.|^|
|[vmware.version](#vmware.version)|A versão do serviço VMware.|^|
|[vmware.cl.perfcounter](#vmware.cl.perfcounter)|As métricas do contador de desempenho do cluster VMware.|Cluster|
|[vmware.cluster.alarms.get](#vmware.cluster.alarms)|Os dados de alarmes do cluster VMware. |^|
|[vmware.cluster.discovery](#vmware.cluster.discovery)|A descoberta de clusters VMware.|^|
|[vmware.cluster.property](#vmware.cluster.property)|A propriedade do cluster VMware.|^|
|[vmware.cluster.status](#vmware.cluster.status)|O status do cluster VMware.|^|
|[vmware.cluster.tags.get](#vmware.cluster.tags)|O array de tags do cluster VMware.|^|
|[vmware.datastore.alarms.get](#vmware.datastore.alarms)|Os dados de alarmes do datastore VMware.|Datastore|
|[vmware.datastore.discovery](#vmware.datastore.discovery)|A descoberta de datastores VMware.|^|
|[vmware.datastore.hv.list](#vmware.datastore.hv.list)|A lista de hipervisores do datastore.|^|
|[vmware.datastore.perfcounter](#vmware.datastore.perfcounter)|O valor do contador de desempenho do datastore VMware.|^|
|[vmware.datastore.property](#vmware.datastore.property)|A propriedade do datastore VMware.|^|
|[vmware.datastore.read](#vmware.datastore.read)|A quantidade de tempo para uma operação de leitura do datastore.|^|
|[vmware.datastore.size](#vmware.datastore.size)|O espaço do datastore VMware em bytes ou em porcentagem do total.|^|
|[vmware.datastore.tags.get](#vmware.datastore.tags)|O array de tags do datastore VMware.|^|
|[vmware.datastore.write](#vmware.datastore.write)|A quantidade de tempo para uma operação de gravação no datastore.|^|
|[vmware.dc.alarms.get](#vmware.dc.alarms)|Os dados de alarmes do datacenter VMware.|Datacenter|
|[vmware.dc.discovery](#vmware.dc.discovery)|A descoberta de datacenters VMware.|^|
|[vmware.dc.tags.get](#vmware.dc.tags)|O array de tags do datacenter VMware.|^|
|[vmware.dvswitch.discovery](#vmware.dvswitch.discovery)|A descoberta de VMware vSphere Distributed Switches.|vSphere Distributed Switch|
|[vmware.dvswitch.fetchports.get](#vmware.dvswitch.fetchports)|Os dados das portas do VMware vSphere Distributed Switch.|^|
|[vmware.hv.alarms.get](#vmware.hv.alarms)|Os dados de alarmes do hipervisor VMware.|Hipervisor|
|[vmware.hv.cluster.name](#vmware.hv.cluster)|O nome do cluster do hipervisor VMware.|^|
|[vmware.hv.connectionstate](#vmware.hv.connectionstate)|O estado da conexão do hipervisor VMware.|^|
|[vmware.hv.cpu.usage](#vmware.hv.cpu)|O uso do processador do hipervisor VMware (Hz).|^|
|[vmware.hv.cpu.usage.perf](#vmware.hv.cpu.perf)|O uso do processador do hipervisor VMware como porcentagem durante o intervalo.|^|
|[vmware.hv.cpu.utilization](#vmware.hv.cpu.utilization)|O uso do processador do hipervisor VMware como porcentagem durante o intervalo, depende do gerenciamento de energia ou HT.|^|
|[vmware.hv.datacenter.name](#vmware.hv.datacenter)|O nome do datacenter do hipervisor VMware.|^|
|[vmware.hv.datastore.discovery](#vmware.hv.datastore.discovery)|A descoberta de datastores do hipervisor VMware.|^|
|[vmware.hv.datastore.list](#vmware.hv.datastore.list)|A lista de datastores do hipervisor VMware.|^|
|[vmware.hv.datastore.multipath](#vmware.hv.datastore.multipath)|O número de caminhos de datastore disponíveis.|^|
|[vmware.hv.datastore.read](#vmware.hv.datastore.read)|A quantidade média de tempo para uma operação de leitura do datastore.|^|
|[vmware.hv.datastore.size](#vmware.hv.datastore.size)|O espaço do datastore VMware em bytes ou em porcentagem do total.|^|
|[vmware.hv.datastore.write](#vmware.hv.datastore.write)|A quantidade média de tempo para uma operação de gravação no datastore.|^|
|[vmware.hv.discovery](#vmware.hv.discovery)|A descoberta de hipervisores VMware.|^|
|[vmware.hv.diskinfo.get](#vmware.hv.diskinfo)|Os dados de disco do hipervisor VMware.|^|
|[vmware.hv.fullname](#vmware.hv.fullname)|O nome completo do produto, incluindo informações de versão.|^|
|[vmware.hv.hw.cpu.freq](#vmware.hv.hw.cpu.freq)|A frequência do processador do hipervisor VMware.|^|
|[vmware.hv.hw.cpu.model](#vmware.hv.hw.cpu.model)|O modelo do processador do hipervisor VMware.|^|
|[vmware.hv.hw.cpu.num](#vmware.hv.hw.cpu.num)|O número de núcleos de processador no hipervisor VMware.|^|
|[vmware.hv.hw.cpu.threads](#vmware.hv.hw.cpu.threads)|O número de threads de processador no hipervisor VMware.|^|
|[vmware.hv.hw.memory](#vmware.hv.hw.memory)|O tamanho total da memória do hipervisor VMware.|^|
|[vmware.hv.hw.model](#vmware.hv.hw.model)|O modelo do hipervisor VMware.|^|
|[vmware.hv.hw.sensors.get](#vmware.hv.hw.sensors)|O valor dos sensores de hardware do hipervisor VMware.|^|
|[vmware.hv.hw.serialnumber](#vmware.hv.hw.serialnumber)|O número de série do hipervisor VMware.|^|
|[vmware.hv.hw.uuid](#vmware.hv.hw.uuid)|O UUID da BIOS do hipervisor VMware.|^|
|[vmware.hv.hw.vendor](#vmware.hv.hw.vendor)|O nome do fornecedor do hipervisor VMware.|^|
|[vmware.hv.maintenance](#vmware.hv.maintenance)|O status de manutenção do hipervisor VMware.|^|
|[vmware.hv.memory.size.ballooned](#vmware.hv.memory.size.ballooned)|O tamanho da memória ballooned do hipervisor VMware.|^|
|[vmware.hv.memory.used](#vmware.hv.memory.used)|O tamanho da memória usada do hipervisor VMware.|^|
|[vmware.hv.net.if.discovery](#vmware.hv.net.if.discovery)|A descoberta de interfaces de rede do hipervisor VMware.|^|
|[vmware.hv.network.in](#vmware.hv.network.in)|As estatísticas de entrada de rede do hipervisor VMware.|^|
|[vmware.hv.network.linkspeed](#vmware.hv.network.linkspeed)|A velocidade da interface de rede do hipervisor VMware.|^|
|[vmware.hv.network.out](#vmware.hv.network.out)|As estatísticas de saída de rede do hipervisor VMware.|^|
|[vmware.hv.perfcounter](#vmware.hv.perfcounter)|O valor do contador de desempenho do hipervisor VMware.|^|
|[vmware.hv.property](#vmware.hv.property)|A propriedade do hipervisor VMware.|^|
|[vmware.hv.power](#vmware.hv.power)|O uso de energia do hipervisor VMware.|^|
|[vmware.hv.sensor.health.state](#vmware.hv.sensor.health)|O sensor de resumo do estado de integridade do hipervisor VMware.|^|
|[vmware.hv.sensors.get](#vmware.hv.sensors)|Os sensores de estado do fornecedor de hardware do hipervisor VMware.|^|
|[vmware.hv.status](#vmware.hv.status)|O status do hipervisor VMware.|^|
|[vmware.hv.tags.get](#vmware.hv.tags)|O array de tags do hipervisor VMware.|^|
|[vmware.hv.uptime](#vmware.hv.uptime)|O tempo de atividade do hipervisor VMware.|^|
|[vmware.hv.version](#vmware.hv.version)|A versão do hipervisor VMware.|^|
|[vmware.hv.vm.num](#vmware.hv.vm.num)|O número de máquinas virtuais no hipervisor VMware.|^|
|[vmware.rp.cpu.usage](#vmware.rp.cpu)|O uso da CPU em hertz durante o intervalo no VMware Resource Pool.|Resource pool|
|[vmware.rp.memory](#vmware.rp.memory)|As métricas de memória do resource pool VMware.|^|
|[vmware.alarms.get](#vmware.alarms)|Os dados de alarmes do virtual center VMware.|Virtual center|
|[vmware.vm.alarms.get](#vmware.vm.alarms)|Os dados de alarmes da máquina virtual VMware.|Máquina virtual|
|[vmware.vm.attribute](#vmware.vm.attribute)|O valor do atributo personalizado da máquina virtual VMware.|^|
|[vmware.vm.cluster.name](#vmware.vm.cluster.name)|O nome da máquina virtual VMware.|^|
|[vmware.vm.consolidationneeded](#vmware.vm.consolidationneeded)|O disco da máquina virtual VMware requer consolidação.|^|
|[vmware.vm.cpu.latency](#vmware.vm.cpu.latency)|A porcentagem de tempo em que a máquina virtual não pode ser executada porque está competindo pelo acesso à(s) CPU(s) física(s).|^|
|[vmware.vm.cpu.num](#vmware.vm.cpu.num)|O número de processadores na máquina virtual VMware.|^|
|[vmware.vm.cpu.readiness](#vmware.vm.cpu.readiness)|A porcentagem de tempo em que a máquina virtual estava pronta, mas não pôde ser agendada para rodar na CPU física.|^|
|[vmware.vm.cpu.ready](#vmware.vm.cpu.ready)|O tempo em que a máquina virtual estava pronta, mas não pôde ser agendada para rodar na CPU física.|^|
|[vmware.vm.cpu.swapwait](#vmware.vm.cpu.swapwait)|A porcentagem do tempo da CPU gasto esperando pelo swap-in.|^|
|[vmware.vm.cpu.usage](#vmware.vm.cpu.usage)|O uso do processador da máquina virtual VMware (Hz).|^|
|[vmware.vm.cpu.usage.perf](#vmware.vm.cpu.usage.perf)|O uso do processador da máquina virtual VMware como porcentagem durante o intervalo.|^|
|[vmware.vm.datacenter.name](#vmware.vm.datacenter.name)|O nome do datacenter da máquina virtual VMware.|^|
|[vmware.vm.discovery](#vmware.vm.discovery)|A descoberta de máquinas virtuais VMware.|^|
|[vmware.vm.guest.memory.size.swapped](#vmware.vm.guest.memory.size.swapped)|A quantidade de memória física do guest que foi trocada para o espaço de swap.|^|
|[vmware.vm.guest.osuptime](#vmware.vm.guest.osuptime)|O tempo total decorrido desde a última inicialização do sistema operacional.|^|
|[vmware.vm.hv.name](#vmware.vm.hv.name)|O nome do hipervisor da máquina virtual VMware.|^|
|[vmware.vm.memory.size](#vmware.vm.memory.size)|O tamanho total da memória da máquina virtual VMware.|^|
|[vmware.vm.memory.size.ballooned](#vmware.vm.memory.size.ballooned)|O tamanho da memória ballooned da máquina virtual VMware.|^|
|[vmware.vm.memory.size.compressed](#vmware.vm.memory.size.compressed)|O tamanho da memória comprimida da máquina virtual VMware.|^|
|[vmware.vm.memory.size.consumed](#vmware.vm.memory.size.consumed)|A quantidade de memória física do host consumida para backup das páginas de memória física do guest.|^|
|[vmware.vm.memory.size.private](#vmware.vm.memory.size.private)|O tamanho da memória privada da máquina virtual VMware.|^|
|[vmware.vm.memory.size.shared](#vmware.vm.memory.size.shared)|O tamanho da memória compartilhada da máquina virtual VMware.|^|
|[vmware.vm.memory.size.swapped](#vmware.vm.memory.size.swapped)|O tamanho da memória trocada da máquina virtual VMware.|^|
|[vmware.vm.memory.size.usage.guest](#vmware.vm.memory.size.usage.guest)|O uso de memória do guest da máquina virtual VMware.|^|
|[vmware.vm.memory.size.usage.host](#vmware.vm.memory.size.usage.host)|O uso de memória do host da máquina virtual VMware.|^|
|[vmware.vm.memory.usage](#vmware.vm.memory.usage)|A porcentagem de memória física do host que foi consumida.|^|
|[vmware.vm.net.if.discovery](#vmware.vm.net.if.discovery)|A descoberta de interfaces de rede da máquina virtual VMware.|^|
|[vmware.vm.net.if.in](#vmware.vm.net.if.in)|As estatísticas de entrada da interface de rede da máquina virtual VMware.|^|
|[vmware.vm.net.if.out](#vmware.vm.net.if.out)|As estatísticas de saída da interface de rede da máquina virtual VMware.|^|
|[vmware.vm.net.if.usage](#vmware.vm.net.if.usage)|A utilização da rede da máquina virtual VMware durante o intervalo.|^|
|[vmware.vm.perfcounter](#vmware.vm.perfcounter)|O valor do contador de desempenho da máquina virtual VMware.|^|
|[vmware.vm.powerstate](#vmware.vm.powerstate)|O estado de energia da máquina virtual VMware.|^|
|[vmware.vm.property](#vmware.vm.property)|A propriedade da máquina virtual VMware.|^|
|[vmware.vm.snapshot.get](#vmware.vm.snapshot)|O estado do snapshot da máquina virtual VMware.|^|
|[vmware.vm.state](#vmware.vm.state)|O estado da máquina virtual VMware.|^|
|[vmware.vm.storage.committed](#vmware.vm.storage.committed)|O espaço de armazenamento comprometido da máquina virtual VMware.|^|
|[vmware.vm.storage.readoio](#vmware.vm.storage.readoio)|O número médio de solicitações de leitura pendentes para o disco virtual durante o intervalo de coleta.|^|
|[vmware.vm.storage.totalreadlatency](#vmware.vm.storage.totalreadlatency)|O tempo médio que uma leitura do disco virtual leva.|^|
|[vmware.vm.storage.totalwritelatency](#vmware.vm.storage.totalwritelatency)|O tempo médio que uma gravação no disco virtual leva.|^|
|[vmware.vm.storage.uncommitted](#vmware.vm.storage.uncommitted)|O espaço de armazenamento não comprometido da máquina virtual VMware.|^|
|[vmware.vm.storage.unshared](#vmware.vm.storage.unshared)|O espaço de armazenamento não compartilhado da máquina virtual VMware.|^|
|[vmware.vm.storage.writeoio](#vmware.vm.storage.writeoio)|O número médio de solicitações de gravação pendentes para o disco virtual durante o intervalo de coleta.|^|
|[vmware.vm.tags.get](#vmware.vm.tags)|O array de tags da máquina virtual VMware.|^|
|[vmware.vm.tools](#vmware.vm.tools)|O estado ou versão das ferramentas do guest da máquina virtual VMware.|^|
|[vmware.vm.uptime](#vmware.vm.uptime)|O tempo de atividade da máquina virtual VMware.|^|
|[vmware.vm.vfs.dev.discovery](#vmware.vm.vfs.dev.discovery)|A descoberta de dispositivos de disco da máquina virtual VMware.|^|
|[vmware.vm.vfs.dev.read](#vmware.vm.vfs.dev.read)|As estatísticas de leitura do dispositivo de disco da máquina virtual VMware.|^|
|[vmware.vm.vfs.dev.write](#vmware.vm.vfs.dev.write)|As estatísticas de gravação do dispositivo de disco da máquina virtual VMware.|^|
|[vmware.vm.vfs.fs.discovery](#vmware.vm.vfs.fs.discovery)|A descoberta de sistemas de arquivos da máquina virtual VMware.|^|
|[vmware.vm.vfs.fs.size](#vmware.vm.vfs.fs.size)|As estatísticas do sistema de arquivos da máquina virtual VMware.|^|

[comment]: # ({/32af35ed-33fb12b3})

[comment]: # ({b1bc108a-0781738e})
### Detalhes da chave do item

Parâmetros sem colchetes angulares são obrigatórios. Parâmetros marcados com colchetes angulares **<** **>** são opcionais.

[comment]: # ({/b1bc108a-0781738e})

[comment]: # ({87ddf0b7-eb1a8260})
##### vmware.eventlog[url,<mode>,<severity>] {#vmware.eventlog}

<br>
O log de eventos do VMware.<br>
Valor de retorno: *Log*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **mode** - *all* (padrão) ou *skip* - ignora o processamento de dados antigos;
-   **severity** - filtra por severidade: *error*, *warning*, *info* ou *user*. Este parâmetro deve ser colocado entre aspas se mais de uma severidade for especificada em uma lista separada por vírgulas (por exemplo, `"error,warning,info,user"`). Desabilitado por padrão.

Comentários:

-   Deve haver apenas uma chave de item `vmware.eventlog` por URL;
-   Veja também [exemplo de filtragem](/manual/config/items/preprocessing/examples#filtering_vmware_event_log_records) de registros de log de eventos do VMware;
-   Este item retorna informações do usuário desde o Zabbix 7.0.1.

[comment]: # ({/87ddf0b7-eb1a8260})

[comment]: # ({629bc687-47230c57})
##### vmware.fullname[url] {#vmware.fullname}

<br>
O nome completo do serviço VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware.

[comment]: # ({/629bc687-47230c57})

[comment]: # ({dc0ba19f-40d29880})
##### vmware.version[url] {#vmware.version}

<br>
A versão do serviço VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware.

[comment]: # ({/dc0ba19f-40d29880})

[comment]: # ({f082effa-4a552773})
##### vmware.cl.perfcounter[url,id,path,<instance>] {#vmware.cl.perfcounter}

<br>
As métricas do contador de desempenho do cluster VMware.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **id** - o ID do cluster VMware. `id` pode ser recebido de `vmware.cluster.discovery[]` como {#CLUSTER.ID}.
-   **path** - o caminho do contador de desempenho^**[1](vmware_keys#footnotes)**^;
-   **instance** - a instância do contador de desempenho.

[comment]: # ({/f082effa-4a552773})

[comment]: # ({130b0206-6cd1a24f})
##### vmware.cluster.alarms.get[url,id] {#vmware.cluster.alarms}

<br>
Os dados de alarmes do cluster VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware..alarms.get).

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **id** - o ID do cluster VMware.

[comment]: # ({/130b0206-6cd1a24f})

[comment]: # ({aea52990-4b9278e5})
##### vmware.cluster.discovery[url] {#vmware.cluster.discovery}

<br>
A descoberta de clusters VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/discovery_fields).

Parâmetros:

-   **url** - a URL do serviço VMware.

[comment]: # ({/aea52990-4b9278e5})

[comment]: # ({ac941582-690fc990})
##### vmware.cluster.property[url,id,prop] {#vmware.cluster.property}

<br>
A propriedade do cluster VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **id** - o ID do cluster VMware;
-   **prop** - o caminho da propriedade.

[comment]: # ({/ac941582-690fc990})

[comment]: # ({e1e8fb62-1c5e3b36})
##### vmware.cluster.status[url,name] {#vmware.cluster.status}

<br>
O status do cluster VMware.<br>
Valor de retorno: *0* - cinza; *1* - verde; *2* - amarelo; *3* - vermelho.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **name** - o nome do cluster VMware.

[comment]: # ({/e1e8fb62-1c5e3b36})

[comment]: # ({11fcf972-5ae94c76})
##### vmware.cluster.tags.get[url,id] {#vmware.cluster.tags}

<br>
O array de tags do cluster VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware..tags.get).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **id** - o ID do cluster VMware.

Este item funciona com o vSphere 6.5 e mais recente.

[comment]: # ({/11fcf972-5ae94c76})

[comment]: # ({321c0c62-01134fff})
##### vmware.datastore.alarms.get[url,uuid] {#vmware.datastore.alarms}

<br>
Os dados de alarmes do datastore VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware..alarms.get).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do datastore VMware.

[comment]: # ({/321c0c62-01134fff})

[comment]: # ({52d29069-aab32d77})
##### vmware.datastore.discovery[url,<filter_uuid>] {#vmware.datastore.discovery}

<br>
A descoberta de datastores VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/discovery_fields).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **filter_uuid** - um único identificador exclusivo de HV ou VM (padrão: vazio). Se especificado, apenas os datastores vinculados serão descobertos.

[comment]: # ({/52d29069-aab32d77})

[comment]: # ({2bd0f1c8-db3f867b})
##### vmware.datastore.hv.list[url,datastore] {#vmware.datastore.hv.list}

<br>
A lista de hypervisors do datastore.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **datastore** - o UUID ou nome do datastore.

Exemplo de saída:

    esx7-01-host.zabbix.sandbox
    esx7-02-host.zabbix.sandbox

[comment]: # ({/2bd0f1c8-db3f867b})

[comment]: # ({632bacc6-c35f9d68})
##### vmware.datastore.perfcounter[url,uuid,path,<instance>] {#vmware.datastore.perfcounter}

<br>
O valor do contador de desempenho do datastore VMware.<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do datastore VMware;
-   **path** - o caminho do contador de desempenho^**[1](vmware_keys#footnotes)**^;
-   **instance** - a instância do contador de desempenho. Use uma instância vazia para valores agregados (padrão). `instance` pode ser obtido de `vmware.datastore.discovery[]` como parte do array {#DATASTORE.EXTENT}.

[comment]: # ({/632bacc6-c35f9d68})

[comment]: # ({f82a95b3-84faeba8})
##### vmware.datastore.property[url,uuid,prop] {#vmware.datastore.property}

<br>
A propriedade do datastore VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do datastore VMware;
-   **prop** - o caminho da propriedade.

[comment]: # ({/f82a95b3-84faeba8})

[comment]: # ({1cab106a-57bff0f5})
##### vmware.datastore.read[url,datastore,<mode>] {#vmware.datastore.read}

<br>
A quantidade de tempo para uma operação de leitura do datastore (milissegundos).<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **datastore** - o UUID ou nome do datastore;
-   **mode** - *latency* (valor médio, padrão) ou *maxlatency* (valor máximo).

[comment]: # ({/1cab106a-57bff0f5})

[comment]: # ({db738e1c-10d128fa})
##### vmware.datastore.size[url,datastore,<mode>] {#vmware.datastore.size}

<br>
O espaço do datastore VMware em bytes ou em porcentagem do total.<br>
Valor de retorno: *Integer* - para bytes; *Float* - para porcentagem.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **datastore** - o UUID ou nome do datastore;
-   **mode** - valores possíveis: *total* (padrão), *free*, *pfree* (porcentagem livre), *uncommitted*.

[comment]: # ({/db738e1c-10d128fa})

[comment]: # ({18c56cf7-55fcd167})
##### vmware.datastore.tags.get[url,uuid] {#vmware.datastore.tags}

<br>
O array de tags do datastore do VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware..tags.get).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do datastore VMware.

Este item funciona com o vSphere 6.5 e mais recentes.

[comment]: # ({/18c56cf7-55fcd167})

[comment]: # ({dac991c7-2afa2261})
##### vmware.datastore.write[url,datastore,<mode>] {#vmware.datastore.write}

<br>
A quantidade de tempo para uma operação de gravação no datastore (milissegundos).<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **datastore** - o UUID ou nome do datastore;
-   **mode** - *latency* (valor médio, padrão) ou *maxlatency* (valor máximo).

[comment]: # ({/dac991c7-2afa2261})

[comment]: # ({fb840f26-d2405f1e})
##### vmware.dc.alarms.get[url,id] {#vmware.dc.alarms}

<br>
Os dados de alarmes do datacenter VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware..alarms.get).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **id** - o ID do datacenter VMware.

[comment]: # ({/fb840f26-d2405f1e})

[comment]: # ({cfe9ae44-eb9cd94d})
##### vmware.dc.discovery[url] {#vmware.dc.discovery}

<br>
A descoberta de datacenters VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/discovery_fields).

Parâmetros:

-   **url** - a URL do serviço VMware.

[comment]: # ({/cfe9ae44-eb9cd94d})

[comment]: # ({f43c6569-b2b4cdd1})
##### vmware.dc.tags.get[url,id] {#vmware.dc.tags}

<br>
O array de tags do datacenter VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware..tags.get).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **id** - o ID do datacenter VMware.

Este item funciona com o vSphere 6.5 e mais recente.

[comment]: # ({/f43c6569-b2b4cdd1})

[comment]: # ({69c24d0d-e8cdca74})
##### vmware.dvswitch.discovery[url] {#vmware.dvswitch.discovery}

<br>
A descoberta de VMware vSphere Distributed Switches.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/discovery_fields).

Parâmetros:

-   **url** - a URL do serviço VMware.

[comment]: # ({/69c24d0d-e8cdca74})

[comment]: # ({9bed698e-61815421})
##### vmware.dvswitch.fetchports.get[url,uuid,<filter>,<mode>] {#vmware.dvswitch.fetchports}

<br>
Os dados das portas do VMware vSphere Distributed Switch.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware.dvswitch.fetchports.get).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do VMware DVSwitch.
-   **filter** - uma única string com critérios separados por vírgula para selecionar portas;
-   **mode** - *state* (todo o XML sem nós XML "config", padrão) ou *full*.

O parâmetro **filter** suporta os [critérios](https://developer.broadcom.com/xapis/vsphere-web-services-api/latest/vim.dvs.PortCriteria.html) disponíveis no objeto de dados VMware DistributedVirtualSwitchPortCriteria.

Exemplo:

    vmware.dvswitch.fetchports.get[{$VMWARE.URL},{$VMWARE.DVS.UUID},"connected:true,active:true,uplinkPort:false,nsxPort:false,inside:true,host:host-1012",state]

[comment]: # ({/9bed698e-61815421})

[comment]: # ({5a34a67a-b1788443})
##### vmware.hv.alarms.get[url,uuid] {#vmware.hv.alarms}

<br>
Os dados dos alarmes do hipervisor VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware..alarms.get).

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hipervisor VMware.

[comment]: # ({/5a34a67a-b1788443})

[comment]: # ({155c0eae-44ab2a58})
##### vmware.hv.cluster.name[url,uuid] {#vmware.hv.cluster}

<br>
O nome do cluster do hipervisor VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador exclusivo global do hipervisor VMware.

[comment]: # ({/155c0eae-44ab2a58})

[comment]: # ({b947645d-fc3c8b05})
##### vmware.hv.connectionstate[url,uuid] {#vmware.hv.connectionstate}

<br>
O estado de conexão do hipervisor VMware.<br>
Valor de retorno: *String*: *connected*, *disconnected* ou *notResponding*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hipervisor VMware.

[comment]: # ({/b947645d-fc3c8b05})

[comment]: # ({d59e5b76-79a9b9a9})
##### vmware.hv.cpu.usage[url,uuid] {#vmware.hv.cpu}

<br>
O uso do processador do hypervisor VMware (Hz).<br>
Valor de retorno: *Inteiro*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/d59e5b76-79a9b9a9})

[comment]: # ({3a33766e-ed709c0b})
##### vmware.hv.cpu.usage.perf[url,uuid] {#vmware.hv.cpu.perf}

<br>
O uso do processador do hypervisor VMware como uma porcentagem durante o intervalo.<br>
Valor de retorno: *Float*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/3a33766e-ed709c0b})

[comment]: # ({6475f154-09ef4007})
##### vmware.hv.cpu.utilization[url,uuid] {#vmware.hv.cpu.utilization}

<br>
O uso do processador do hypervisor VMware como uma porcentagem durante o intervalo, depende do gerenciamento de energia ou HT.<br>
Valor de retorno: *Float*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador exclusivo global do hypervisor VMware.

[comment]: # ({/6475f154-09ef4007})

[comment]: # ({1562d6e1-c0cc4f7c})
##### vmware.hv.datacenter.name[url,uuid] {#vmware.hv.datacenter}

<br>
O nome do datacenter do hypervisor VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador exclusivo global do hypervisor VMware.

[comment]: # ({/1562d6e1-c0cc4f7c})

[comment]: # ({692c0714-41c29bb3})
##### vmware.hv.datastore.discovery[url,uuid] {#vmware.hv.datastore.discovery}

<br>
A descoberta de datastores do hipervisor VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/discovery_fields).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador exclusivo global do hipervisor VMware.

[comment]: # ({/692c0714-41c29bb3})

[comment]: # ({6817c996-021b27bb})
##### vmware.hv.datastore.list[url,uuid] {#vmware.hv.datastore.list}

<br>
A lista de datastores do hypervisor VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

Exemplo de saída:

    SSD-RAID1-VAULT1
    SSD-RAID1-VAULT2
    SSD-RAID10

[comment]: # ({/6817c996-021b27bb})

[comment]: # ({294bff3b-f091b3ef})
##### vmware.hv.datastore.multipath[url,uuid,<datastore>,<partitionid>] {#vmware.hv.datastore.multipath}

<br>
O número de caminhos disponíveis para o datastore.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware;
-   **datastore** - o UUID ou nome do datastore;
-   **partitionid** - o ID interno do dispositivo físico de `vmware.hv.datastore.discovery`.

[comment]: # ({/294bff3b-f091b3ef})

[comment]: # ({630ecc2d-d04716c2})
##### vmware.hv.datastore.read[url,uuid,datastore,<mode>] {#vmware.hv.datastore.read}

<br>
A quantidade média de tempo para uma operação de leitura do datastore (milissegundos).<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware;
-   **datastore** - o UUID ou nome do datastore;
-   **mode** - *latency* (padrão).

[comment]: # ({/630ecc2d-d04716c2})

[comment]: # ({ac3100c3-df2f59cb})
##### vmware.hv.datastore.size[url,uuid,datastore,<mode>] {#vmware.hv.datastore.size}

<br>
O espaço do datastore VMware em bytes ou em porcentagem do total.<br>
Valor de retorno: *Integer* - para bytes; *Float* - para porcentagem.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hipervisor VMware;
-   **datastore** - o UUID ou nome do datastore;
-   **mode** - valores possíveis: *total* (padrão), *free*, *pfree* (porcentagem livre), *uncommitted*.

[comment]: # ({/ac3100c3-df2f59cb})

[comment]: # ({a0671ac2-dc35b4be})
##### vmware.hv.datastore.write[url,uuid,datastore,<mode>] {#vmware.hv.datastore.write}

<br>
O tempo médio de uma operação de gravação no datastore (milissegundos).<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware;
-   **datastore** - o UUID ou nome do datastore;
-   **mode** - *latency* (padrão).

[comment]: # ({/a0671ac2-dc35b4be})

[comment]: # ({6412aa8f-4e89c2a4})
##### vmware.hv.discovery[url] {#vmware.hv.discovery}

<br>
A descoberta de hipervisores VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/discovery_fields).

Parâmetros:

-   **url** - a URL do serviço VMware.

[comment]: # ({/6412aa8f-4e89c2a4})

[comment]: # ({3f14528a-3ac4b78f})
##### vmware.hv.diskinfo.get[url,uuid] {#vmware.hv.diskinfo}

<br>
Os dados do disco do hypervisor VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware.hv.diskinfo.get).

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/3f14528a-3ac4b78f})

[comment]: # ({8d70b791-28eaca68})
##### vmware.hv.fullname[url,uuid] {#vmware.hv.fullname}

<br>
O nome completo do produto, incluindo informações de versão.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/8d70b791-28eaca68})

[comment]: # ({4ef60a8d-feec5b12})
##### vmware.hv.hw.cpu.freq[url,uuid] {#vmware.hv.hw.cpu.freq}

<br>
A frequência do processador do hipervisor VMware (Hz).<br>
Valor de retorno: *Inteiro*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador exclusivo global do hipervisor VMware.

[comment]: # ({/4ef60a8d-feec5b12})

[comment]: # ({f27d9eaa-32246e63})
##### vmware.hv.hw.cpu.model[url,uuid] {#vmware.hv.hw.cpu.model}

<br>
O modelo do processador do hypervisor VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/f27d9eaa-32246e63})

[comment]: # ({2c5312fe-c7e2a1a4})
##### vmware.hv.hw.cpu.num[url,uuid] {#vmware.hv.hw.cpu.num}

<br>
O número de núcleos de processador no hypervisor VMware.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/2c5312fe-c7e2a1a4})

[comment]: # ({7b6f9aa3-2be1b516})
##### vmware.hv.hw.cpu.threads[url,uuid] {#vmware.hv.hw.cpu.threads}

<br>
O número de threads do processador no hypervisor VMware.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/7b6f9aa3-2be1b516})

[comment]: # ({483171f8-7ff303a5})
##### vmware.hv.hw.memory[url,uuid] {#vmware.hv.hw.memory}

<br>
O tamanho total da memória do hypervisor VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/483171f8-7ff303a5})

[comment]: # ({66752463-797d6787})
##### vmware.hv.hw.model[url,uuid] {#vmware.hv.hw.model}

<br>
O modelo do hypervisor VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/66752463-797d6787})

[comment]: # ({edb032bc-c5e37a6f})
##### vmware.hv.hw.sensors.get[url,uuid] {#vmware.hv.hw.sensors}

<br>
O valor dos sensores de hardware do hypervisor VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware.hv.hw.sensors.get).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/edb032bc-c5e37a6f})

[comment]: # ({ed4aff03-3f95ebc4})
##### vmware.hv.hw.serialnumber[url,uuid] {#vmware.hv.hw.serialnumber}

<br>
O número de série do hypervisor VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

Este item funciona com a API vSphere 6.7 e mais recente.

[comment]: # ({/ed4aff03-3f95ebc4})

[comment]: # ({d23e30dd-0e52ef18})
##### vmware.hv.hw.uuid[url,uuid] {#vmware.hv.hw.uuid}

<br>
O UUID da BIOS do hypervisor VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

Este item funciona com a API vSphere 6.7 e mais recente.

[comment]: # ({/d23e30dd-0e52ef18})

[comment]: # ({70ec69ef-07339f93})
##### vmware.hv.hw.vendor[url,uuid] {#vmware.hv.hw.vendor}

<br>
O nome do fornecedor do hipervisor VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hipervisor VMware.

Este item funciona com a API vSphere 6.7 e mais recentes.

[comment]: # ({/70ec69ef-07339f93})

[comment]: # ({6616720a-69b3cb3d})
##### vmware.hv.maintenance[url,uuid] {#vmware.hv.maintenance}

<br>
O status de manutenção do hypervisor VMware.<br>
Valor de retorno: *0* - não está em manutenção; *1* - está em manutenção.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/6616720a-69b3cb3d})

[comment]: # ({11d12b22-9da13c63})
##### vmware.hv.memory.size.ballooned[url,uuid] {#vmware.hv.memory.size.ballooned}

<br>
Tamanho da memória inflada do hypervisor VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/11d12b22-9da13c63})

[comment]: # ({78c91188-3bc8aa58})
##### vmware.hv.memory.used[url,uuid] {#vmware.hv.memory.used}

<br>
O tamanho da memória usada pelo hypervisor VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/78c91188-3bc8aa58})

[comment]: # ({4dd0cfc7-9976b898})
##### vmware.hv.net.if.discovery[url,uuid] {#vmware.hv.net.if.discovery}

<br>
A descoberta das interfaces de rede do hipervisor VMware.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hipervisor VMware.

[comment]: # ({/4dd0cfc7-9976b898})

[comment]: # ({98f321c8-3059d853})
##### vmware.hv.network.in[url,uuid,<mode>] {#vmware.hv.network.in}

<br>
As estatísticas de entrada da rede do hypervisor VMware (bytes por segundo).<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware;
-   **mode** - *bps* (padrão), *packets*, *dropped*, *errors*, *broadcast*.

[comment]: # ({/98f321c8-3059d853})

[comment]: # ({b4d1d682-3f2fd410})
##### vmware.hv.network.linkspeed[url,uuid,ifname] {#vmware.hv.network.linkspeed}

<br>
A velocidade da interface de rede do hypervisor VMware.<br>
Valor de retorno: *Inteiro*. Retorna *0* se a interface de rede estiver inativa, caso contrário, retorna o valor da velocidade da interface.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware;
-   **ifname** - o nome da interface.

[comment]: # ({/b4d1d682-3f2fd410})

[comment]: # ({5d540cfc-01422615})
##### vmware.hv.network.out[url,uuid,<mode>] {#vmware.hv.network.out}

<br>
As estatísticas de saída de rede do hypervisor VMware (bytes por segundo).<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware;
-   **mode** - *bps* (padrão), *packets*, *dropped*, *errors*, *broadcast*.

[comment]: # ({/5d540cfc-01422615})

[comment]: # ({95bee9fa-11cc123c})
##### vmware.hv.perfcounter[url,uuid,path,<instance>] {#vmware.hv.perfcounter}

<br>
O valor do contador de desempenho do hypervisor VMware.<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware;
-   **path** - o caminho do contador de desempenho ^**[1](vmware_keys#footnotes)**^;
-   **instance** - a instância do contador de desempenho. Use uma instância vazia para valores agregados (padrão).

[comment]: # ({/95bee9fa-11cc123c})

[comment]: # ({74aeef79-782fdde9})
##### vmware.hv.property[url,uuid,prop] {#vmware.hv.property}

<br>
A propriedade do hipervisor VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hipervisor VMware;
-   **prop** - o caminho da propriedade.

[comment]: # ({/74aeef79-782fdde9})

[comment]: # ({b94eccea-2f71e268})
##### vmware.hv.power[url,uuid,<max>] {#vmware.hv.power}

<br>
O uso de energia do hypervisor VMware (W).<br>
Valor de retorno: *Inteiro*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador exclusivo global do hypervisor VMware;
-   **max** - o uso máximo de energia permitido.

[comment]: # ({/b94eccea-2f71e268})

[comment]: # ({c40fd845-d238babe})
##### vmware.hv.sensor.health.state[url,uuid] {#vmware.hv.sensor.health}

<br>
O sensor de estado de integridade do hypervisor VMware.<br>
Valor de retorno: *Integer*: *0* - cinza; *1* - verde; *2* - amarelo; *3* - vermelho.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

Observe que o item pode não funcionar no VMware vSphere 6.5 e mais recente, porque a VMware descontinuou o sensor *VMware Rollup Health State*.

[comment]: # ({/c40fd845-d238babe})

[comment]: # ({dcdadbe4-ece550c4})
##### vmware.hv.sensors.get[url,uuid] {#vmware.hv.sensors}

<br>
Os sensores de estado do fornecedor de HW do hypervisor VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware.hv.sensors.get).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/dcdadbe4-ece550c4})

[comment]: # ({88ae2029-2fc73e5d})
##### vmware.hv.status[url,uuid] {#vmware.hv.status}

<br>
O status do hypervisor VMware.<br>
Valor de retorno: *Integer*: *0* - cinza; *1* - verde; *2* - amarelo; *3* - vermelho.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

Este item usa a propriedade de status geral do sistema host.

[comment]: # ({/88ae2029-2fc73e5d})

[comment]: # ({1339cb51-435e43e6})
##### vmware.hv.tags.get[url,uuid] {#vmware.hv.tags}

<br>
O array de tags do hypervisor VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware..tags.get).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

Este item funciona com o vSphere 6.5 e mais recente.

[comment]: # ({/1339cb51-435e43e6})

[comment]: # ({5df73a16-c86fa750})
##### vmware.hv.uptime[url,uuid] {#vmware.hv.uptime}

<br>
O tempo de atividade do hypervisor VMware (segundos).<br>
Valor de retorno: *Inteiro*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

Este item usa a propriedade de status geral do sistema host.

[comment]: # ({/5df73a16-c86fa750})

[comment]: # ({4bbec7a9-043965f6})
##### vmware.hv.version[url,uuid] {#vmware.hv.version}

<br>
A versão do hypervisor VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/4bbec7a9-043965f6})

[comment]: # ({5a25c3fe-23a77394})
##### vmware.hv.vm.num[url,uuid] {#vmware.hv.vm.num}

<br>
O número de máquinas virtuais no hypervisor VMware.<br>
Valor de retorno: *Inteiro*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo do hypervisor VMware.

[comment]: # ({/5a25c3fe-23a77394})

[comment]: # ({798fc386-30b903c3})
##### vmware.rp.cpu.usage[url,rpid] {#vmware.rp.cpu}

<br>
O uso da CPU em hertz durante o intervalo no VMware Resource Pool.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **rpid** - o ID do resource pool do VMware.

[comment]: # ({/798fc386-30b903c3})

[comment]: # ({7173bd06-f519c2b7})
##### vmware.rp.memory[url,rpid,<mode>] {#vmware.rp.memory}

<br>
As métricas de memória do pool de recursos VMware.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **rpid** - o ID do pool de recursos VMware;
-   **mode** - valores possíveis:<br>*consumed* (padrão) - a quantidade de memória física do host consumida para backup das páginas de memória física do guest<br> *ballooned* - a quantidade de memória física do guest recuperada da máquina virtual pelo driver balloon no guest<br>*overhead* - a memória física do host consumida pelas estruturas de dados do ESXi para executar as máquinas virtuais

[comment]: # ({/7173bd06-f519c2b7})

[comment]: # ({201aeb52-5081f28a})
##### vmware.alarms.get[url] {#vmware.alarms}

<br>
Os dados de alarmes do VMware virtual center.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware..alarms.get).

Parâmetros:

-   **url** - a URL do serviço VMware.

[comment]: # ({/201aeb52-5081f28a})

[comment]: # ({dc84579f-1e57aebd})
##### vmware.vm.alarms.get[url,uuid] {#vmware.vm.alarms}

<br>
Os dados de alarmes da máquina virtual VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware..alarms.get).

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/dc84579f-1e57aebd})

[comment]: # ({4c9b5314-72b6205f})
##### vmware.vm.attribute[url,uuid,name] {#vmware.vm.attribute}

<br>
O valor do atributo personalizado da máquina virtual VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador exclusivo global da máquina virtual VMware;
-   **name** - o nome do atributo personalizado.

[comment]: # ({/4c9b5314-72b6205f})

[comment]: # ({122cd89b-a03e0f2b})
##### vmware.vm.cluster.name[url,uuid] {#vmware.vm.cluster.name}

<br>
O nome da máquina virtual VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/122cd89b-a03e0f2b})

[comment]: # ({a247f767-7ed0802f})
##### vmware.vm.consolidationneeded[url,uuid] {#vmware.vm.consolidationneeded}

<br>
O disco da máquina virtual VMware requer consolidação.<br>
Valor de retorno: *String*: *true* - a consolidação é necessária; *false* - a consolidação não é necessária.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/a247f767-7ed0802f})

[comment]: # ({f41c5db0-f2d2b4c1})
##### vmware.vm.cpu.latency[url,uuid] {#vmware.vm.cpu.latency}

<br>
A porcentagem de tempo que a máquina virtual não pode ser executada porque está competindo pelo acesso à(s) CPU(s) física(s).<br>
Valor de retorno: *Float*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/f41c5db0-f2d2b4c1})

[comment]: # ({13506340-be1cf7ea})
##### vmware.vm.cpu.num[url,uuid] {#vmware.vm.cpu.num}

<br>
O número de processadores na máquina virtual VMware.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/13506340-be1cf7ea})

[comment]: # ({e2990fd9-28479715})
##### vmware.vm.cpu.readiness[url,uuid,<instance>] {#vmware.vm.cpu.readiness}

<br>
A porcentagem do tempo em que a máquina virtual estava pronta, mas não conseguiu ser agendada para execução na CPU física.<br>
Valor de retorno: *Float*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **instance** - a instância da CPU.

[comment]: # ({/e2990fd9-28479715})

[comment]: # ({50dfc8a5-099c1d95})
##### vmware.vm.cpu.ready[url,uuid] {#vmware.vm.cpu.ready}

<br>
O tempo (em milissegundos) que a máquina virtual estava pronta, mas não conseguiu ser agendada para rodar na CPU física. O tempo de CPU ready depende do número de máquinas virtuais no host e de suas cargas de CPU (%).<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/50dfc8a5-099c1d95})

[comment]: # ({15b8b257-7ca65c9e})
##### vmware.vm.cpu.swapwait[url,uuid,<instance>] {#vmware.vm.cpu.swapwait}

<br>
A porcentagem do tempo da CPU gasto esperando pelo swap-in.<br>
Valor de retorno: *Float*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **instance** - a instância da CPU.

[comment]: # ({/15b8b257-7ca65c9e})

[comment]: # ({ceacf0d3-7b77e5b1})
##### vmware.vm.cpu.usage[url,uuid] {#vmware.vm.cpu.usage}

<br>
O uso do processador da máquina virtual VMware (Hz).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/ceacf0d3-7b77e5b1})

[comment]: # ({680db888-918ae7ad})
##### vmware.vm.cpu.usage.perf[url,uuid] {#vmware.vm.cpu.usage.perf}

<br>
O uso do processador da máquina virtual VMware como uma porcentagem durante o intervalo.<br>
Valor de retorno: *Float*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/680db888-918ae7ad})

[comment]: # ({c44bbea8-17da5a98})
##### vmware.vm.datacenter.name[url,uuid] {#vmware.vm.datacenter.name}

<br>
O nome do datacenter da máquina virtual VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/c44bbea8-17da5a98})

[comment]: # ({37432ffa-c7a48a1f})
##### vmware.vm.discovery[url] {#vmware.vm.discovery}

<br>
A descoberta de máquinas virtuais VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/discovery_fields).

Parâmetros:

-   **url** - a URL do serviço VMware.

[comment]: # ({/37432ffa-c7a48a1f})

[comment]: # ({90baaadb-396f4e2c})
##### vmware.vm.guest.memory.size.swapped[url,uuid] {#vmware.vm.guest.memory.size.swapped}

<br>
A quantidade de memória física do guest que foi trocada para o espaço de swap (KB).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/90baaadb-396f4e2c})

[comment]: # ({f696c432-3979320e})
##### vmware.vm.guest.osuptime[url,uuid] {#vmware.vm.guest.osuptime}

<br>
O tempo total decorrido desde a última inicialização do sistema operacional (em segundos).<br>
Valor de retorno: *Inteiro*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/f696c432-3979320e})

[comment]: # ({3472eb66-09ed96fc})
##### vmware.vm.hv.name[url,uuid] {#vmware.vm.hv.name}

<br>
O nome do hypervisor da máquina virtual VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/3472eb66-09ed96fc})

[comment]: # ({2c9e4439-a0b0280a})
##### vmware.vm.memory.size[url,uuid] {#vmware.vm.memory.size}

<br>
O tamanho total da memória da máquina virtual VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/2c9e4439-a0b0280a})

[comment]: # ({3fc5cb28-2cb0d24e})
##### vmware.vm.memory.size.ballooned[url,uuid] {#vmware.vm.memory.size.ballooned}

<br>
O tamanho da memória inflada da máquina virtual VMware (bytes).<br>
Valor de retorno: *Inteiro*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/3fc5cb28-2cb0d24e})

[comment]: # ({db25a1ac-137bfeaf})
##### vmware.vm.memory.size.compressed[url,uuid] {#vmware.vm.memory.size.compressed}

<br>
O tamanho da memória compactada da máquina virtual VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador exclusivo global da máquina virtual VMware.

[comment]: # ({/db25a1ac-137bfeaf})

[comment]: # ({15985880-fa8e1197})
##### vmware.vm.memory.size.consumed[url,uuid] {#vmware.vm.memory.size.consumed}

<br>
A quantidade de memória física do host consumida para backup das páginas de memória física do guest (KB).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/15985880-fa8e1197})

[comment]: # ({698735c4-2b9baf4b})
##### vmware.vm.memory.size.private[url,uuid] {#vmware.vm.memory.size.private}

<br>
O tamanho da memória privada da máquina virtual VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/698735c4-2b9baf4b})

[comment]: # ({02664105-b68ac975})
##### vmware.vm.memory.size.shared[url,uuid] {#vmware.vm.memory.size.shared}

<br>
O tamanho da memória compartilhada da máquina virtual VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador exclusivo global da máquina virtual VMware.

[comment]: # ({/02664105-b68ac975})

[comment]: # ({3e4ee124-7e959166})
##### vmware.vm.memory.size.swapped[url,uuid] {#vmware.vm.memory.size.swapped}

<br>
O tamanho da memória trocada da máquina virtual VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/3e4ee124-7e959166})

[comment]: # ({f1d2f2e5-47cf74ab})
##### vmware.vm.memory.size.usage.guest[url,uuid] {#vmware.vm.memory.size.usage.guest}

<br>
O uso de memória do guest da máquina virtual VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/f1d2f2e5-47cf74ab})

[comment]: # ({6d0d0723-65627368})
##### vmware.vm.memory.size.usage.host[url,uuid] {#vmware.vm.memory.size.usage.host}

<br>
O uso de memória do host da máquina virtual VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/6d0d0723-65627368})

[comment]: # ({7cdb57e3-a612183b})
##### vmware.vm.memory.usage[url,uuid] {#vmware.vm.memory.usage}

<br>
A porcentagem da memória física do host que foi consumida.<br>
Valor de retorno: *Float*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/7cdb57e3-a612183b})

[comment]: # ({9eed9a97-530a28ca})
##### vmware.vm.net.if.discovery[url,uuid] {#vmware.vm.net.if.discovery}

<br>
A descoberta de interfaces de rede de máquinas virtuais VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/discovery_fields).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/9eed9a97-530a28ca})

[comment]: # ({90cac04a-8a5fbed5})
##### vmware.vm.net.if.in[url,uuid,instance,<mode>] {#vmware.vm.net.if.in}

<br>
As estatísticas de entrada da interface de rede da máquina virtual VMware (bytes/pacotes por segundo).<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **instance** - a instância da interface de rede;
-   **mode** - *bps* (padrão) ou *pps* - bytes ou pacotes por segundo.

[comment]: # ({/90cac04a-8a5fbed5})

[comment]: # ({34365e20-71f52f11})
##### vmware.vm.net.if.out[url,uuid,instance,<mode>] {#vmware.vm.net.if.out}

<br>
As estatísticas de saída da interface de rede da máquina virtual VMware (bytes/pacotes por segundo).<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **instance** - a instância da interface de rede;
-   **mode** - *bps* (padrão) ou *pps* - bytes ou pacotes por segundo.

[comment]: # ({/34365e20-71f52f11})

[comment]: # ({042253e1-4f89074d})
##### vmware.vm.net.if.usage[url,uuid,<instance>] {#vmware.vm.net.if.usage}

<br>
A utilização da rede da máquina virtual VMware (taxas de transmissão e recepção combinadas) durante o intervalo (KBps).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **instance** - a instância da interface de rede.

[comment]: # ({/042253e1-4f89074d})

[comment]: # ({0c002175-398c5f14})
##### vmware.vm.perfcounter[url,uuid,path,<instance>] {#vmware.vm.perfcounter}

<br>
O valor do contador de desempenho da máquina virtual VMware.<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **path** - o caminho do contador de desempenho ^**[1](vmware_keys#footnotes)**^;
-   **instance** - a instância do contador de desempenho. Use uma instância vazia para valores agregados (padrão).

[comment]: # ({/0c002175-398c5f14})

[comment]: # ({1d2ef5d0-f57fc56b})
##### vmware.vm.powerstate[url,uuid] {#vmware.vm.powerstate}

<br>
O estado de energia da máquina virtual VMware.<br>
Valor de retorno: *0* - poweredOff; *1* - poweredOn; *2* - suspended.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/1d2ef5d0-f57fc56b})

[comment]: # ({d67d1b26-787961d6})
##### vmware.vm.property[url,uuid,prop] {#vmware.vm.property}

<br>
A propriedade da máquina virtual VMware.<br>
Valor de retorno: *String*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **prop** - o caminho da propriedade, que é o nome de uma propriedade do objeto VM conforme definido no [VMware SDK](https://vdc-repo.vmware.com/vmwb-repository/dcr-public/1ef6c336-7bef-477d-b9bb-caa1767d7e30/82521f49-9d9a-42b7-b19b-9e6cd9b30db1/vim.VirtualMachine.html).
  
Exemplos:

    vmware.vm.property[{$VMWARE.URL},{$VMWARE.VM.UUID},overallStatus]
    vmware.vm.property[{$VMWARE.URL},{$VMWARE.VM.UUID},runtime.powerState]

[comment]: # ({/d67d1b26-787961d6})

[comment]: # ({79066566-05b78c4d})
##### vmware.vm.snapshot.get[url,uuid] {#vmware.vm.snapshot}

<br>
O estado do snapshot da máquina virtual VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware.vm.snapshot.get).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/79066566-05b78c4d})

[comment]: # ({97a8fd2c-ddd3559d})
##### vmware.vm.state[url,uuid] {#vmware.vm.state}

<br>
O estado da máquina virtual VMware.<br>
Valor de retorno: *String*: *notRunning*, *resetting*, *running*, *shuttingDown*, *standby* ou *unknown*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/97a8fd2c-ddd3559d})

[comment]: # ({40a1fdf2-f4e64b1e})
##### vmware.vm.storage.committed[url,uuid] {#vmware.vm.storage.committed}

<br>
O espaço de armazenamento comprometido da máquina virtual VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/40a1fdf2-f4e64b1e})

[comment]: # ({503236c3-768832c2})
##### vmware.vm.storage.readoio[url,uuid,instance] {#vmware.vm.storage.readoio}

<br>
O número médio de solicitações de leitura pendentes para o disco virtual durante o intervalo de coleta.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **instance** - a instância do dispositivo de disco.

[comment]: # ({/503236c3-768832c2})

[comment]: # ({c63e2893-ebfcaecb})
##### vmware.vm.storage.totalreadlatency[url,uuid,instance] {#vmware.vm.storage.totalreadlatency}

<br>
O tempo médio que uma leitura do disco virtual leva (milissegundos).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **instance** - a instância do dispositivo de disco.

[comment]: # ({/c63e2893-ebfcaecb})

[comment]: # ({45e36d0d-b336d96d})
##### vmware.vm.storage.totalwritelatency[url,uuid,instance] {#vmware.vm.storage.totalwritelatency}

<br>
O tempo médio que uma gravação no disco virtual leva (milissegundos).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **instance** - a instância do dispositivo de disco.

[comment]: # ({/45e36d0d-b336d96d})

[comment]: # ({16b5dfb4-3a56bfe0})
##### vmware.vm.storage.uncommitted[url,uuid] {#vmware.vm.storage.uncommitted}

<br>
O espaço de armazenamento não comprometido da máquina virtual VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador exclusivo global da máquina virtual VMware.

[comment]: # ({/16b5dfb4-3a56bfe0})

[comment]: # ({f8d470c9-f62e9476})
##### vmware.vm.storage.unshared[url,uuid] {#vmware.vm.storage.unshared}

<br>
O espaço de armazenamento não compartilhado da máquina virtual VMware (bytes).<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/f8d470c9-f62e9476})

[comment]: # ({c65c7344-de2cfd80})
##### vmware.vm.storage.writeoio[url,uuid,instance] {#vmware.vm.storage.writeoio}

<br>
O número médio de solicitações de gravação pendentes no disco virtual durante o intervalo de coleta.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **instance** - a instância do dispositivo de disco.

[comment]: # ({/c65c7344-de2cfd80})

[comment]: # ({565c1905-ce5cdae6})
##### vmware.vm.tags.get[url,uuid] {#vmware.vm.tags}

<br>
O array de tags da máquina virtual VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/vmware_json#vmware..tags.get).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

Este item funciona com o vSphere 6.5 e mais recente.

[comment]: # ({/565c1905-ce5cdae6})

[comment]: # ({c75b474c-8b6eaeb3})
##### vmware.vm.tools[url,uuid,<mode>] {#vmware.vm.tools}

<br>
O estado das ferramentas do guest da máquina virtual VMware.<br>
Valor de retorno: *String*. <br>
No modo *status*: *guestToolsExecutingScripts* - VMware Tools está iniciando; *guestToolsNotRunning* - VMware Tools não está em execução; *guestToolsRunning* - VMware Tools está em execução.<br>
No modo *version*: versão.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **mode** - *version*, *status* (padrão).

[comment]: # ({/c75b474c-8b6eaeb3})

[comment]: # ({7b073018-4fa0c20c})
##### vmware.vm.uptime[url,uuid] {#vmware.vm.uptime}

<br>
O tempo de atividade da máquina virtual VMware (segundos).<br>
Valor de retorno: *Inteiro*.

Parâmetros:

-   **url** - o URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/7b073018-4fa0c20c})

[comment]: # ({9e42d1a9-bbfa14b4})
##### vmware.vm.vfs.dev.discovery[url,uuid] {#vmware.vm.vfs.dev.discovery}

<br>
A descoberta de dispositivos de disco de máquina virtual VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/discovery_fields).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware.

[comment]: # ({/9e42d1a9-bbfa14b4})

[comment]: # ({bcd2ecc1-62251acd})
##### vmware.vm.vfs.dev.read[url,uuid,instance,<mode>] {#vmware.vm.vfs.dev.read}

<br>
As estatísticas de leitura do dispositivo de disco da máquina virtual VMware (bytes/operações por segundo).<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **instance** - a instância do dispositivo de disco;
-   **mode** - *bps* (padrão) ou *ops* - bytes ou operações por segundo.

[comment]: # ({/bcd2ecc1-62251acd})

[comment]: # ({f5a61834-c3dd3850})
##### vmware.vm.vfs.dev.write[url,uuid,instance,<mode>] {#vmware.vm.vfs.dev.write}

<br>
As estatísticas de gravação do dispositivo de disco da máquina virtual VMware (bytes/operações por segundo).<br>
Valor de retorno: *Integer* ^**[2](vmware_keys#footnotes)**^.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **instance** - a instância do dispositivo de disco;
-   **mode** - *bps* (padrão) ou *ops* - bytes ou operações por segundo.

[comment]: # ({/f5a61834-c3dd3850})

[comment]: # ({fae7c662-4a444974})
##### vmware.vm.vfs.fs.discovery[url,uuid] {#vmware.vm.vfs.fs.discovery}

<br>
A descoberta dos sistemas de arquivos da máquina virtual VMware.<br>
Valor de retorno: [objeto JSON](/manual/vm_monitoring/discovery_fields).

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador exclusivo global da máquina virtual VMware.

O VMware Tools deve estar instalado na máquina virtual convidada para que este item funcione.

[comment]: # ({/fae7c662-4a444974})

[comment]: # ({48db04f6-e379bb53})
##### vmware.vm.vfs.fs.size[url,uuid,fsname,<mode>] {#vmware.vm.vfs.fs.size}

<br>
As estatísticas do sistema de arquivos da máquina virtual VMware (bytes/porcentagens).<br>
Valor de retorno: *Integer* - para bytes; *Float* - para porcentagem.

Parâmetros:

-   **url** - a URL do serviço VMware;
-   **uuid** - o identificador global exclusivo da máquina virtual VMware;
-   **fsname** - o nome do sistema de arquivos;
-   **mode** - *total*, *free*, *used*, *pfree* ou *pused*.

O VMware Tools deve estar instalado na máquina virtual convidada para que este item funcione.

[comment]: # ({/48db04f6-e379bb53})

[comment]: # ({287876c7-d3b26934})
##### Notas de rodapé

^**1**^ Veja [Criando nomes personalizados de contadores de desempenho para VMware](/manual/appendix/items/perf_counters).

^**2**^ O valor desses items é obtido dos contadores de desempenho do VMware e o parâmetro VMwarePerfFrequency [parâmetro](/manual/appendix/config/zabbix_server#vmwareperffrequency) é usado para atualizar seus dados no cache do Zabbix VMware:

-   vmware.cl.perfcounter
-   vmware.hv.datastore.read
-   vmware.hv.datastore.write
-   vmware.hv.network.in
-   vmware.hv.network.out
-   vmware.hv.perfcounter
-   vmware.vm.cpu.ready
-   vmware.vm.net.if.in
-   vmware.vm.net.if.out
-   vmware.vm.perfcounter
-   vmware.vm.vfs.dev.read
-   vmware.vm.vfs.dev.write

[comment]: # ({/287876c7-d3b26934})

[comment]: # ({0b282d59-0b282d59})
#### Mais informações

Consulte [Virtual machine monitoring](/manual/vm_monitoring) para obter informações detalhadas
informações detalhadas sobre como configurar o Zabbix para monitorar ambientes VMware.

[comment]: # ({/0b282d59-0b282d59})

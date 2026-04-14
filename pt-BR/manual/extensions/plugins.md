[comment]: # ({61c28a0f-ea7b20e9})
# 2 Plugins

[comment]: # ({/61c28a0f-ea7b20e9})

[comment]: # ({1712cfc4-84502826})
#### Visão geral

Plugins estendem as capacidades de monitoramento do Zabbix agent 2.
Escritos na linguagem de programação Go, eles fornecem uma alternativa aos [módulos carregáveis](/manual/extensions/loadablemodules) (escritos em C) e [outros métodos](/manual/extensions) para estender a funcionalidade do Zabbix.

Esses recursos são específicos do agent 2 e seus plugins:

-   Intervalos agendados e flexíveis para verificações passivas e ativas
-   Gerenciamento de fila de tarefas em relação ao agendamento e concorrência de tarefas
-   Timeouts no nível do plugin
-   Verificação de compatibilidade do Zabbix agent 2 e seus plugins na inicialização

Todas as métricas suportadas pelo Zabbix agent 2 são coletadas por plugins.
Esta página descreve os princípios de configuração de plugins do ponto de vista do usuário e lista tanto os plugins internos quanto os carregáveis fornecidos pelo Zabbix.

::: notetip
Desde o Zabbix 6.0, os plugins não precisam mais ser incorporados ao agent 2.
Você pode adicioná-los como plugins carregáveis, simplificando assim a criação de plugins para novas métricas.
Para instruções sobre como criar seus próprios plugins, consulte o [Centro de desenvolvedores](/devel/plugins) e o [Plugin de exemplo para o Zabbix agent 2](https://git.zabbix.com/projects/AP/repos/example/browse?at=refs%2Fheads%2Frelease%2F7.0).
:::

[comment]: # ({/1712cfc4-84502826})

[comment]: # ({88a3b772-ff9223df})
#### Configurando plugins

Esta seção fornece princípios comuns de configuração de plugins e melhores práticas.

Todos os plugins são configurados usando o parâmetro *Plugins.\**, que pode fazer parte do [arquivo de configuração](/manual/appendix/config/zabbix_agent2) do Zabbix agent 2 ou do [arquivo de configuração](/manual/appendix/config/zabbix_agent2_plugins) próprio do plugin.
Se um plugin usar um arquivo de configuração separado, o caminho para esse arquivo deve ser especificado no parâmetro Include do arquivo de configuração do Zabbix agent 2.

Um parâmetro típico de plugin tem a seguinte estrutura:

*Plugins.<PluginName>.<Parameter>=<Value>*

Além disso, existem dois grupos específicos de parâmetros:

-   *Plugins.<PluginName>.Default.<Parameter>=<Value>* usado para definir [valores padrão de parâmetros](#default-values).

-   *Plugins.<PluginName>.<SessionName>.<Parameter>=<Value>* usado para definir conjuntos separados de parâmetros para diferentes alvos de monitoramento por meio de [sessões nomeadas](#named-sessions).

Todos os nomes de parâmetros devem obedecer aos seguintes requisitos:

-   recomenda-se capitalizar os nomes dos seus plugins
-   o parâmetro deve ser capitalizado
-   caracteres especiais não são permitidos
-   o aninhamento não é limitado por um nível máximo
-   o número de parâmetros não é limitado

Por exemplo, para executar [cheques ativos](/manual/concepts/agent2#passive-and-active-checks) que não possuem *Scheduling* [intervalo de atualização](/manual/config/items/item/custom_intervals#scheduling-intervals) imediatamente após o reinício do agent apenas para o plugin Uptime, defina `Plugins.Uptime.System.ForceActiveChecksOnStart=1` no [arquivo de configuração](/manual/appendix/config/zabbix_agent2).
Da mesma forma, para definir um limite personalizado para [cheques concorrentes](/manual/concepts/agent2#check-concurrency) para o plugin CPU, defina o `Plugins.CPU.System.Capacity=N` no [arquivo de configuração](/manual/appendix/config/zabbix_agent2).

[comment]: # ({/88a3b772-ff9223df})

[comment]: # ({635672d3-bebf9145})
##### Valores padrão

Você pode definir valores padrão para os parâmetros relacionados à conexão (URI, nome de usuário, senha, etc.) no arquivo de configuração no formato:

```default
Plugins.<PluginName>.Default.<Parameter>=<Value>
```

Por exemplo, `Plugins.Mysql.Default.Username=zabbix`, `Plugins.MongoDB.Default.Uri=tcp://127.0.0.1:27017`, etc.

Se um valor para esse parâmetro não for fornecido em uma chave de item ou nos parâmetros da [sessão nomeada](#named-sessions), o plugin usará o valor padrão.
Se um parâmetro padrão também não estiver definido, os valores padrão codificados serão usados.

::: noteclassic
Se uma chave de item não tiver nenhum parâmetro, o agent Zabbix 2 tentará coletar a métrica usando os valores definidos na seção de parâmetros padrão.
:::

[comment]: # ({/635672d3-bebf9145})

[comment]: # ({f852afbb-36aaae86})
##### Sessões nomeadas

Sessões nomeadas representam um nível adicional de parâmetros de plugin e podem ser usadas para especificar conjuntos separados de parâmetros de autenticação para cada uma das instâncias monitoradas.
Cada parâmetro de sessão nomeada deve ter a seguinte estrutura:

```default
Plugins.<PluginName>.Sessions.<SessionName>.<Parameter>=<Value>
```

Um nome de sessão pode ser usado como um parâmetro de chave de item connString em vez de especificar um URI, nome de usuário e/ou senha separadamente.

Nas chaves de item, o primeiro parâmetro pode ser um connString ou um URI.
Se o primeiro parâmetro da chave não corresponder a nenhum nome de sessão, ele será tratado como um URI.
Observe que passar credenciais de URI incorporadas na chave do item não é suportado, use parâmetros de sessão nomeada em vez disso.

A lista de [parâmetros de sessão nomeada](/manual/appendix/config/zabbix_agent2_plugins) disponíveis depende do plugin.

É possível substituir os parâmetros da sessão especificando novos valores nos parâmetros da chave do item (veja o [exemplo](#example-2)).

Se um parâmetro não for definido para a sessão nomeada, o Zabbix agent 2 usará o valor definido no [parâmetro padrão do plugin](#default-values).

[comment]: # ({/f852afbb-36aaae86})

[comment]: # ({c8e9c01a-62cf279d})
##### Prioridade dos parâmetros

Os plugins do Zabbix agent 2 procuram pelos valores dos parâmetros relacionados à conexão na seguinte ordem:

![](../../../assets/en/diagrams/agent2_parameters.png)

1. O primeiro parâmetro da chave do item é comparado aos nomes das sessões.
Se nenhuma correspondência for encontrada, ele será tratado como um valor real; neste caso, a etapa 3 será ignorada.
Se uma correspondência for encontrada, o valor do parâmetro (geralmente, um URI) deve ser definido na sessão nomeada.
2. Outros parâmetros serão obtidos da chave do item, se definidos.
3. Se um parâmetro da chave do item (por exemplo, senha) estiver vazio, o plugin procurará o parâmetro correspondente na sessão nomeada.
4. Se o parâmetro da sessão também não for especificado, será usado o valor definido no [parâmetro padrão](#default-values) correspondente.
5. Se tudo mais falhar, o plugin usará o valor padrão codificado.

[comment]: # ({/c8e9c01a-62cf279d})

[comment]: # ({8524d036-038eec44})
##### Exemplo 1

Monitoramento de duas instâncias “MySQL1” e “MySQL2”.

Parâmetros de configuração:

```bash
Plugins.Mysql.Sessions.MySQL1.Uri=tcp://127.0.0.1:3306
Plugins.Mysql.Sessions.MySQL1.User=mysql1_user
Plugins.Mysql.Sessions.MySQL1.Password=unique_password
Plugins.Mysql.Sessions.MySQL2.Uri=tcp://192.0.2.0:3306
Plugins.Mysql.Sessions.MySQL2.User=mysql2_user
Plugins.Mysql.Sessions.MySQL2.Password=different_password
```

Como resultado desta configuração, cada nome de sessão pode ser usado como um connString em uma [chave de item](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2), por exemplo, `mysql.ping[MySQL1]` ou `mysql.ping[MySQL2]`.

[comment]: # ({/8524d036-038eec44})

[comment]: # ({5844aa6f-c0e9a7f9})
##### Exemplo 2

Fornecendo alguns dos parâmetros na chave do item.

Parâmetros de configuração:

```bash
Plugins.PostgreSQL.Sessions.Session1.Uri=tcp://192.0.2.234:5432
Plugins.PostgreSQL.Sessions.Session1.User=old_username
Plugins.PostgreSQL.Sessions.Session1.Password=session_password
```

[Chave do item](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2): `pgsql.ping[session1,new_username,,postgres]`

Como resultado desta configuração, o agent irá se conectar ao PostgreSQL usando os seguintes parâmetros:

- URI do parâmetro de sessão: `192.0.2.234:5432`
- Nome de usuário da chave do item: `new_username`
- Senha do parâmetro de sessão (já que foi omitida na chave do item): `session_password`
- Nome do banco de dados da chave do item: `postgres`

[comment]: # ({/5844aa6f-c0e9a7f9})

[comment]: # ({11bf7760-414321c1})
##### Exemplo 3

Coletando uma métrica usando parâmetros de configuração padrão.

Parâmetros de configuração:

```bash
Plugins.PostgreSQL.Default.Uri=tcp://192.0.2.234:5432
Plugins.PostgreSQL.Default.User=zabbix
Plugins.PostgreSQL.Default.Password=password
```

[Chave do item](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2): `pgsql.ping[,,,postgres]`

Como resultado desta configuração, o agent irá se conectar ao PostgreSQL usando os parâmetros:

- URI padrão: `192.0.2.234:5432`
- Nome de usuário padrão: `zabbix`
- Senha padrão: `password`
- Nome do banco de dados da chave do item: `postgres`

[comment]: # ({/11bf7760-414321c1})

[comment]: # ({1c4413f6-8385f300})
##### Conexões

Alguns plugins suportam a coleta de métricas de várias instâncias simultaneamente.
Tanto instâncias locais quanto remotas podem ser monitoradas.
Conexões TCP e Unix-socket são suportadas.

É recomendável configurar os plugins para manter as conexões com as instâncias em estado aberto.
Os benefícios são a redução da congestão de rede, latência e uso de CPU e memória devido ao menor número de conexões.
A biblioteca cliente cuida disso.

::: notetip
O período de tempo pelo qual as conexões não utilizadas devem permanecer abertas pode ser determinado pelo parâmetro *Plugins.<PluginName>.KeepAlive*.
Exemplo: *Plugins.Memcached.KeepAlive*
:::

[comment]: # ({/1c4413f6-8385f300})

[comment]: # ({68585a2f-ebdf4ed5})
#### Plugins internos

Plugins internos do Zabbix agent 2 estão disponíveis por padrão.
Clique no nome do plugin para acessar o repositório do plugin com informações adicionais.

|Nome do plugin|Descrição|[Chaves de item suportadas](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2)|Comentários|
|--|--|--|----|
|Agent|Métricas do Zabbix agent em uso.|agent.hostname, agent.ping, agent.version|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[Ceph](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/ceph/README.md?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento do Ceph.|ceph.df.details, ceph.osd.stats, ceph.osd.discovery, ceph.osd.dump,<br>ceph.ping, ceph.pool.discovery, ceph.status| |
|[CPU](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/system/cpu?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento da CPU do sistema (número de CPUs/núcleos, CPUs descobertas, percentual de utilização).|system.cpu.discovery, system.cpu.num, system.cpu.util|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[Docker](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/docker?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento de containers Docker.|docker.container\_info, docker.container\_stats, docker.containers, docker.containers.discovery,<br>docker.data\_usage, docker.images, docker.images.discovery, docker.info, docker.ping|Veja também:<br>[Parâmetros de configuração](/manual/appendix/config/zabbix_agent2_plugins/d_plugin)|
|File|Coleta de métricas de arquivos.|vfs.file.cksum, vfs.file.contents, vfs.file.exists, vfs.file.md5sum,<br>vfs.file.regexp, vfs.file.regmatch, vfs.file.size, vfs.file.time|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[Kernel](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/kernel?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento do kernel.|kernel.maxfiles, kernel.maxproc|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[Log](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/log?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento de arquivos de log.|log, log.count, logrt, logrt.count|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.<br><br>Veja também:<br>Parâmetros de configuração do plugin ([Unix](/manual/appendix/config/zabbix_agent2)/[Windows](/manual/appendix/config/zabbix_agent2_win))|
|[Memcached](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/memcached/README.md?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento do servidor Memcached.|memcached.ping, memcached.stats| |
|[Modbus](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/modbus/README.md?at=refs%2Fheads%2Frelease%2F7.0)|Leitura de dados Modbus.|modbus.get|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[MQTT](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/mqtt/README.md?at=refs%2Fheads%2Frelease%2F7.0)|Recebe valores publicados de tópicos MQTT.|mqtt.get|Para configurar uma conexão criptografada com o broker MQTT, especifique os parâmetros TLS no arquivo de configuração do agent como uma [sessão nomeada](#named_sessions) ou parâmetros [padrão](#default-values). Atualmente, os parâmetros TLS não podem ser passados como parâmetros de chave de item. |
|[MySQL](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/mysql/README.md?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento do MySQL e seus forks.|mysql.custom.query, mysql.db.discovery, mysql.db.size, mysql.get\_status\_variables,<br>mysql.ping, mysql.replication.discovery, mysql.replication.get\_slave\_status, mysql.version|Para configurar uma conexão criptografada com o banco de dados, especifique os parâmetros TLS no arquivo de configuração do agent como uma [sessão nomeada](#named_sessions) ou parâmetros [padrão](#default-values). Atualmente, os parâmetros TLS não podem ser passados como parâmetros de chave de item.|
|[NetIf](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/net/netif?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento de interfaces de rede.|net.if.collisions, net.if.discovery, net.if.in, net.if.out, net.if.total|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[Oracle](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/oracle/README.md?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento do Oracle Database.|oracle.diskgroups.stats, oracle.diskgroups.discovery, oracle.archive.info, oracle.archive.discovery,<br>oracle.cdb.info, oracle.custom.query, oracle.datafiles.stats, oracle.db.discovery,<br>oracle.fra.stats, oracle.instance.info, oracle.pdb.info, oracle.pdb.discovery,<br>oracle.pga.stats, oracle.ping, oracle.proc.stats, oracle.redolog.info,<br>oracle.sga.stats, oracle.sessions.stats, oracle.sys.metrics, oracle.sys.params,<br>oracle.ts.stats, oracle.ts.discovery, oracle.user.info, oracle.version|Instale o [Oracle Instant Client](https://www.oracle.com/database/technologies/instant-client/downloads.html) antes de usar o plugin.|
|[Proc](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/proc?at=refs%2Fheads%2Frelease%2F7.0)|Percentual de utilização de CPU por processo.|proc.cpu.util|A chave suportada possui os mesmos parâmetros da [chave](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[Redis](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/redis/README.md?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento do servidor Redis.|redis.config, redis.info, redis.ping, redis.slowlog.count|Para configurar uma conexão criptografada com o Redis, especifique os parâmetros TLS no arquivo de configuração do agent como uma [sessão nomeada](#named_sessions) ou parâmetros [padrão](#default-values). Os parâmetros TLS não podem ser passados como parâmetros de chave de item. Observe que uma configuração TLS incorreta ou inválida pode impedir o Zabbix agent 2 de iniciar, portanto, verifique os arquivos de certificado, permissões e caminhos antes de habilitar o TLS.|
|[Smart](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/smart?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento S.M.A.R.T.|smart.attribute.discovery, smart.disk.discovery, smart.disk.get|A versão mínima exigida do smartctl é 7.1. <br> Direitos de acesso sudo/root ao smartctl são necessários para o usuário que executa o Zabbix agent 2. O plugin utiliza apenas os seguintes comandos: <br> ``/usr/sbin/smartctl -a *``<br> ``/usr/sbin/smartctl --scan *`` <br> ``/usr/sbin/smartctl -j -V``<br><br>As [chaves](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2) suportadas podem ser usadas com o Zabbix agent 2 apenas em Linux/Windows, tanto como checagem passiva quanto ativa.<br>Veja também:<br>[Parâmetros de configuração](/manual/appendix/config/zabbix_agent2_plugins/smart_plugin)|
|[SW](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/system/sw?at=refs%2Fheads%2Frelease%2F7.0)|Listagem de pacotes instalados.|system.sw.packages, system.sw.packages.get|As chaves suportadas possuem os mesmos parâmetros da [chave](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[Swap](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/system/swap?at=refs%2Fheads%2Frelease%2F7.0)|Tamanho do espaço swap em bytes/porcentagem.|system.swap.size|A chave suportada possui os mesmos parâmetros da [chave](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|SystemRun|Executa o comando especificado.|system.run|A chave suportada possui os mesmos parâmetros da [chave](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.<br><br>Veja também:<br>Parâmetros de configuração do plugin ([Unix](/manual/appendix/config/zabbix_agent2)/[Windows](/manual/appendix/config/zabbix_agent2_win))|
|Systemd|Monitoramento de serviços systemd.|systemd.unit.discovery, systemd.unit.get, systemd.unit.info| |
|[TCP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/net/tcp?at=refs%2Fheads%2Frelease%2F7.0)|Verificação de disponibilidade de conexão TCP.|net.tcp.port|A chave suportada possui os mesmos parâmetros da [chave](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[UDP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/net/udp?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento da disponibilidade e desempenho de serviços UDP.|net.udp.service, net.udp.service.perf|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[Uname](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/system/uname?at=refs%2Fheads%2Frelease%2F7.0)|Recuperação de informações sobre o sistema.|system.hostname, system.sw.arch, system.uname|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[Uptime](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/system/uptime?at=refs%2Fheads%2Frelease%2F7.0)|Coleta de métricas de tempo de atividade do sistema.|system.uptime|A chave suportada possui os mesmos parâmetros da [chave](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[VFSDev](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/vfs/dev?at=refs%2Fheads%2Frelease%2F7.0)|Coleta de métricas VFS.|vfs.dev.discovery, vfs.dev.read, vfs.dev.write|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[WebCertificate](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/web/certificate?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento de certificados TLS/SSL de sites.|web.certificate.get| |
|[WebPage](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/web/page?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento de páginas web.|web.page.get, web.page.perf, web.page.regexp|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[ZabbixAsync](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/zabbix/async?at=refs%2Fheads%2Frelease%2F7.0)|Coleta assíncrona de métricas.|net.tcp.listen, net.udp.listen, sensor, system.boottime, system.cpu.intr, system.cpu.load,<br>system.cpu.switches, system.hw.cpu, system.hw.macaddr, system.localtime, system.sw.os,<br>system.swap.in, system.swap.out, vfs.fs.discovery|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[ZabbixStats](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/zabbix/stats?at=refs%2Fheads%2Frelease%2F7.0)|Métricas internas do Zabbix server/proxy ou número de itens atrasados na fila.|zabbix.stats|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|
|[ZabbixSync](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/zabbix/sync?at=refs%2Fheads%2Frelease%2F7.0)|Coleta síncrona de métricas.|net.dns, net.dns.record, net.tcp.service, net.tcp.service.perf, proc.mem,<br>proc.num, system.hw.chassis, system.hw.devices, system.sw.packages,<br>system.users.num, vfs.dir.count, vfs.dir.size, vfs.fs.get, vfs.fs.inode,<br>vfs.fs.size, vm.memory.size.|As chaves suportadas possuem os mesmos parâmetros das [chaves](/manual/config/items/itemtypes/zabbix_agent) do Zabbix agent.|

[comment]: # ({/68585a2f-ebdf4ed5})

[comment]: # ({e0774591-9ecbdda6})
#### Plugins carregáveis

Os plugins carregáveis do agent 2 do Zabbix não estão disponíveis por padrão e precisam ser instalados separadamente:

-   No Linux, você pode usar [pacotes](https://www.zabbix.com/download?zabbix=7.0&components=agent_2) (por exemplo, instale o Ember+ no Ubuntu com `apt install zabbix-agent2-plugin-ember-plus`) ou [compilar plugins](/manual/installation/install#installing-zabbix-agent-2-loadable-plugins)
-   No Windows, você pode [instalar a partir do MSI](/manual/installation/install_from_packages/win_msi#zabbix-agent-2-loadable-plugins) ou [compilar plugins](/manual/installation/install/building_zabbix_agent_2_on_windows#compiling-zabbix-agent-2-loadable-plugins)

::: noteimportant
Antes de instalar um plugin, verifique o arquivo README do plugin.
Ele pode conter requisitos específicos e instruções de instalação.
:::

Clique no nome do plugin para acessar o repositório do plugin, que contém o arquivo README do plugin com informações adicionais.

|Nome do plugin|Descrição|Chaves de item suportadas|Comentários|
|--|--|--|----|
|[Ember+](https://git.zabbix.com/projects/AP/repos/ember-plus/browse?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento do Ember+.|ember.get|Veja também [Parâmetros de configuração do plugin Ember+](/manual/appendix/config/zabbix_agent2_plugins/ember_plus_plugin#parameters).|
|[MongoDB](https://git.zabbix.com/projects/AP/repos/mongodb/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento de servidores e clusters MongoDB (banco de dados distribuído baseado em documentos).|mongodb.collection.stats, mongodb.collections.discovery, mongodb.collections.usage, mongodb.connpool.stats,<br>mongodb.db.stats, mongodb.db.discovery, mongodb.jumbo\_chunks.count, mongodb.oplog.stats,<br>mongodb.ping, mongodb.rs.config, mongodb.rs.status, mongodb.server.status,<br>mongodb.sh.discovery, mongodb.version|Para configurar conexões criptografadas com o banco de dados, especifique os parâmetros TLS no arquivo de configuração do agent como parâmetros de [sessão nomeada](#named_sessions).<br>Atualmente, os parâmetros TLS não podem ser passados como parâmetros de chave de item.<br><br>Veja também [Parâmetros de configuração do plugin MongoDB](/manual/appendix/config/zabbix_agent2_plugins/mongodb_plugin#parameters).|
|[MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento do banco de dados MSSQL.|mssql.availability.group.get, mssql.custom.query, mssql.db.get, mssql.job.status.get, mssql.last.backup.get, mssql.local.db.get, mssql.mirroring.get, mssql.nonlocal.db.get, mssql.perfcounter.get, mssql.ping, mssql.quorum.get, mssql.quorum.member.get, mssql.replica.get, mssql.version|Para configurar a conexão criptografada com o banco de dados, especifique os parâmetros TLS no arquivo de configuração do agent como parâmetros de [sessão nomeada](#named_sessions) ou [padrão](#default-values). Atualmente, os parâmetros TLS não podem ser passados como parâmetros de chave de item.<br><br>Veja também [Parâmetros de configuração do plugin MSSQL](/manual/appendix/config/zabbix_agent2_plugins/mssql_plugin#parameters).|
|[PostgreSQL](https://git.zabbix.com/projects/AP/repos/postgresql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0)|Monitoramento do PostgreSQL e seus forks.|pgsql.autovacuum.count, pgsql.archive, pgsql.bgwriter, pgsql.cache.hit, pgsql.connections,<br> pgsql.custom.query, pgsql.dbstat, pgsql.dbstat.sum, pgsql.db.age, pgsql.db.bloating\_tables, <br> pgsql.db.discovery, pgsql.db.size, pgsql.locks, pgsql.oldest.xid, pgsql.ping, pgsql.queries, <br> pgsql.replication.count, pgsql.replication.process, pgsql.replication.process.discovery, pgsql.replication.recovery\_role, pgsql.replication.status, <br> pgsql.replication\_lag.b, pgsql.replication\_lag.sec, pgsql.uptime, pgsql.version, pgsql.wal.stat |Para configurar conexões criptografadas com o banco de dados, especifique os parâmetros TLS no arquivo de configuração do agent como parâmetros de [sessão nomeada](#named_sessions) ou [padrão](#default-values).<br>Atualmente, os parâmetros TLS não podem ser passados como parâmetros de chave de item.<br><br>Veja também [Parâmetros de configuração do plugin PostgreSQL](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters).|

::: notetip
Plugins carregáveis, quando lançados com:<br>
-   `-V --version` - imprime a versão do plugin e informações de licença;<br>
-   `-h --help` - imprime informações de ajuda.
:::

[comment]: # ({/e0774591-9ecbdda6})

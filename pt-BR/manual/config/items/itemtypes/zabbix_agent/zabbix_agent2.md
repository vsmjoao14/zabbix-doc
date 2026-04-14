[comment]: # attributes: notoc

[comment]: # ({7a29bf66-871f8735})
# 1 Agente Zabbix 2

[comment]: # ({/7a29bf66-871f8735})

[comment]: # ({db3ceda2-3728d5da})
O agent Zabbix 2 oferece suporte a todas as chaves de item suportadas para o agent Zabbix em [Unix](/manual/config/items/itemtypes/zabbix_agent) e [Windows](/manual/config/items/itemtypes/zabbix_agent/win_keys).
Esta página fornece detalhes sobre as chaves de item adicionais, que você pode usar apenas com o agent Zabbix 2, agrupadas pelo plugin ao qual pertencem.

As chaves de item são listadas sem parâmetros e informações adicionais.
Clique na chave de item para ver todos os detalhes.

|Chave do item|Descrição|Plugin|
|--|-------|-|
|[ceph.df.details](#ceph.df.details)|O uso de dados do cluster e a distribuição entre os pools.|Ceph|
|[ceph.osd.stats](#ceph.osd.stats)|Estatísticas agregadas e por OSD.|^|
|[ceph.osd.discovery](#ceph.osd.discovery)|A lista de OSDs descobertos.|^|
|[ceph.osd.dump](#ceph.osd.dump)|Os limites de uso e status dos OSDs.|^|
|[ceph.ping](#ceph.ping)|Testa se uma conexão com o Ceph pode ser estabelecida.|^|
|[ceph.pool.discovery](#ceph.pool.discovery)|A lista de pools descobertos.|^|
|[ceph.status](#ceph.status)|O status geral do cluster.|^|
|[docker.container_info](#docker.container.info)|Informações de baixo nível sobre um container.|Docker|
|[docker.container_stats](#docker.container.stats)|As estatísticas de uso de recursos do container.|^|
|[docker.containers](#docker.containers)|Retorna a lista de containers.|^|
|[docker.containers.discovery](#docker.containers.discovery)|Retorna a lista de containers. Usado para descoberta de baixo nível.|^|
|[docker.data.usage](#docker.data.usage)|Informações sobre o uso atual de dados.|^|
|[docker.images](#docker.images)|Retorna a lista de imagens.|^|
|[docker.images.discovery](#docker.images.discovery)|Retorna a lista de imagens. Usado para descoberta de baixo nível.|^|
|[docker.info](#docker.info)|As informações do sistema.|^|
|[docker.ping](#docker.ping)|Testa se o daemon Docker está ativo ou não.|^|
|[ember.get](#ember.get)|Retorna o resultado do dispositivo solicitado.|Ember+|
|[memcached.ping](#memcached.ping)|Testa se uma conexão está ativa ou não.|Memcached|
|[memcached.stats](#memcached.stats)|Obtém a saída do comando STATS.|^|
|[mongodb.collection.stats](#mongodb.collection.stats)|Retorna uma variedade de estatísticas de armazenamento para uma determinada coleção.|MongoDB|
|[mongodb.collections.discovery](#mongodb.collections.discovery)|Retorna uma lista de coleções descobertas.|^|
|[mongodb.collections.usage](#mongodb.collections.usage)|Retorna as estatísticas de uso das coleções.|^|
|[mongodb.connpool.stats](#mongodb.connpool.stats)|Retorna informações sobre as conexões de saída abertas da instância atual do banco de dados para outros membros do cluster fragmentado ou conjunto de réplicas.|^|
|[mongodb.db.stats](#mongodb.db.stats)|Retorna as estatísticas que refletem o estado do sistema do banco de dados.|^|
|[mongodb.db.discovery](#mongodb.db.discovery)|Retorna uma lista de bancos de dados descobertos.|^|
|[mongodb.jumbo_chunks.count](#mongodb.jumbo.chunks.count)|Retorna a contagem de jumbo chunks.|^|
|[mongodb.oplog.stats](#mongodb.oplog.stats)|Retorna o status do conjunto de réplicas, usando dados coletados do oplog.|^|
|[mongodb.ping](#mongodb.ping)|Testa se uma conexão está ativa ou não.|^|
|[mongodb.rs.config](#mongodb.rs.config)|Retorna a configuração atual do conjunto de réplicas.|^|
|[mongodb.rs.status](#mongodb.rs.status)|Retorna o status do conjunto de réplicas do ponto de vista do membro onde o método é executado.|^|
|[mongodb.server.status](#mongodb.server.status)|Retorna o estado do banco de dados.|^|
|[mongodb.sh.discovery](#mongodb.sh.discovery)|Retorna a lista de shards descobertos presentes no cluster.|^|
|[mongodb.version](#mongodb.version)|Retorna a versão do servidor de banco de dados.|^|
|[mqtt.get](#mqtt.get)|Assina um tópico ou tópicos específicos (com curingas) do broker fornecido e aguarda publicações.|MQTT|
|[mssql.availability.group.get](#mssql-availability-groups)|Retorna grupos de disponibilidade.|MSSQL|
|[mssql.custom.query](#mssql-custom-query)|Retorna o resultado de uma consulta personalizada.|^|
|[mssql.db.get](#mssql-db)|Retorna todos os bancos de dados MSSQL disponíveis.|^|
|[mssql.job.status.get](#mssql-job-status)|Retorna o status dos jobs.|^|
|[mssql.last.backup.get](#mssql-last-backup)|Retorna o horário do último backup de todos os bancos de dados.|^|
|[mssql.local.db.get](#mssql-local-db)|Retorna bancos de dados que estão participando de um grupo de disponibilidade Always On e réplica (primária ou secundária) e estão localizados no servidor ao qual a conexão foi estabelecida.|^|
|[mssql.mirroring.get](#mssql-mirroring)|Retorna informações de espelhamento.|^|
|[mssql.nonlocal.db.get](#mssql-nonlocal-db)|Retorna bancos de dados que estão participando de um grupo de disponibilidade Always On e réplica (primária ou secundária) localizados em outros servidores (o banco de dados não é local para a instância do SQL Server à qual a conexão foi estabelecida).|^|
|[mssql.perfcounter.get](#mssql-perfcounter)|Retorna os contadores de desempenho.|^|
|[mssql.ping](#mssql-ping)|Testa se uma conexão está ativa ou não.|^|
|[mssql.quorum.get](#mssql-quorum)|Retorna as informações de quórum.|^|
|[mssql.quorum.member.get](#mssql-quorum-member)|Retorna os membros do quórum.|^|
|[mssql.replica.get](#mssql-replica)|Retorna as réplicas.|^|
|[mssql.version](#mssql-version)|Retorna a versão do MSSQL.|^|
|[mysql.custom.query](#mysql.custom.query)|Retorna o resultado de uma consulta personalizada.|MySQL|
|[mysql.db.discovery](#mysql.db.discovery)|Retorna a lista de bancos de dados MySQL.|^|
|[mysql.db.size](#mysql.db.size)|O tamanho do banco de dados em bytes.|^|
|[mysql.get_status_variables](#mysql.get.status.variables)|Valores das variáveis de status global.|^|
|[mysql.ping](#mysql.ping)|Testa se uma conexão está ativa ou não.|^|
|[mysql.replication.discovery](#mysql.replication.discovery)|Retorna a lista de replicações MySQL.|^|
|[mysql.replication.get_slave_status](#mysql.replication.get.slave.status)|O status da replicação.|^|
|[mysql.version](#mysql.version)|A versão do MySQL.|^|
|[net.dns.get](#net.dns.get)|Executa uma consulta DNS e retorna informações detalhadas do registro DNS.|Rede|
|[oracle.diskgroups.stats](#oracle.diskgroups.stats)|Retorna as estatísticas dos grupos de discos Automatic Storage Management (ASM).|Oracle|
|[oracle.diskgroups.discovery](#oracle.diskgroups.discovery)|Retorna a lista de grupos de discos ASM.|^|
|[oracle.archive.info](#oracle.archive.info)|As estatísticas dos logs de arquivamento.|^|
|[oracle.cdb.info](#oracle.cdb.info)|As informações dos Container Databases (CDBs).|^|
|[oracle.custom.query](#oracle.custom.query)|O resultado de uma consulta personalizada.|^|
|[oracle.datafiles.stats](#oracle.datafiles.stats)|Retorna as estatísticas dos arquivos de dados.|^|
|[oracle.db.discovery](#oracle.db.discovery)|Retorna a lista de bancos de dados.|^|
|[oracle.fra.stats](#oracle.fra.stats)|Retorna as estatísticas da Fast Recovery Area (FRA).|^|
|[oracle.instance.info](#oracle.instance.info)|As estatísticas da instância.|^|
|[oracle.pdb.info](#oracle.pdb.info)|As informações dos Pluggable Databases (PDBs).|^|
|[oracle.pdb.discovery](#oracle.pdb.discovery)|Retorna a lista de PDBs.|^|
|[oracle.pga.stats](#oracle.pga.stats)|Retorna as estatísticas da Program Global Area (PGA).|^|
|[oracle.ping](#oracle.ping)|Testa se uma conexão com o Oracle pode ser estabelecida.|^|
|[oracle.proc.stats](#oracle.proc.stats)|Retorna as estatísticas dos processos.|^|
|[oracle.redolog.info](#oracle.redolog.info)|As informações do arquivo de log do arquivo de controle.|^|
|[oracle.sga.stats](#oracle.sga.stats)|Retorna as estatísticas da System Global Area (SGA).|^|
|[oracle.sessions.stats](#oracle.sessions.stats)|Retorna as estatísticas das sessões.|^|
|[oracle.sys.metrics](#oracle.sys.metrics)|Retorna um conjunto de valores de métricas do sistema.|^|
|[oracle.sys.params](#oracle.sys.params)|Retorna um conjunto de valores de parâmetros do sistema.|^|
|[oracle.ts.stats](#oracle.ts.stats)|Retorna as estatísticas dos tablespaces.|^|
|[oracle.ts.discovery](#oracle.ts.discovery)|Retorna uma lista de tablespaces.|^|
|[oracle.user.info](#oracle.user.info)|Retorna informações do usuário Oracle.|^|
|[oracle.version](#oracle.version)|Retorna a versão do servidor de banco de dados.|^|
|[pgsql.autovacuum.count](#pgsql.autovacuum.count)|O número de workers autovacuum.|PostgreSQL|
|[pgsql.archive](#pgsql.archive)|As informações sobre arquivos arquivados.|^|
|[pgsql.bgwriter](#pgsql.bgwriter)|O número combinado de checkpoints para o cluster de banco de dados, dividido por tipo de checkpoint.|^|
|[pgsql.cache.hit](#pgsql.cache.hit)|A taxa de acerto do buffer cache do PostgreSQL.|^|
|[pgsql.connections](#pgsql.connections)|Retorna conexões por tipo.|^|
|[pgsql.custom.query](#pgsql.custom.query)|Retorna o resultado de uma consulta personalizada.|^|
|[pgsql.db.age](#pgsql.db.age)|A idade do FrozenXID mais antigo do banco de dados.|^|
|[pgsql.db.bloating_tables](#pgsql.db.bloating.tables)|O número de tabelas inchadas por banco de dados.|^|
|[pgsql.db.discovery](#pgsql.db.discovery)|A lista de bancos de dados PostgreSQL.|^|
|[pgsql.db.size](#pgsql.db.size)|O tamanho do banco de dados em bytes.|^|
|[pgsql.dbstat](#pgsql.dbstat)|Coleta as estatísticas por banco de dados.|^|
|[pgsql.dbstat.sum](#pgsql.dbstat.sum)|Os dados resumidos para todos os bancos de dados em um cluster.|^|
|[pgsql.locks](#pgsql.locks)|As informações sobre locks concedidos por banco de dados.|^|
|[pgsql.oldest.xid](#pgsql.oldest.xid)|A idade do XID mais antigo.|^|
|[pgsql.ping](#pgsql.ping)|Testa se uma conexão está ativa ou não.|^|
|[pgsql.queries](#pgsql.queries)|Métricas de consulta por tempo de execução.|^|
|[pgsql.replication.count](#pgsql.replication.count)|O número de servidores standby.|^|
|[pgsql.replication.process](#pgsql.replication.process)|O flush lag, write lag e replay lag por cada processo de envio.|^|
|[pgsql.replication.process.discovery](#pgsql.replication.process.discovery)|A descoberta do nome do processo de replicação.|^|
|[pgsql.replication.recovery_role](#pgsql.replication.recovery.role)|O status de recuperação.|^|
|[pgsql.replication.status](#pgsql.replication.status)|O status da replicação.|^|
|[pgsql.replication_lag.b](#pgsql.replication.lag.b)|O atraso de replicação em bytes.|^|
|[pgsql.replication_lag.sec](#pgsql.replication.lag.sec)|O atraso de replicação em segundos.|^|
|[pgsql.uptime](#pgsql.uptime)|O tempo de atividade do PostgreSQL em milissegundos.|^|
|[pgsql.version](#pgsql.version)|Retorna a versão do PostgreSQL.|^|
|[pgsql.wal.stat](#pgsql.wal.stat)|As estatísticas do WAL.|^|
|[redis.config](#redis.config)|Obtém os parâmetros de configuração de uma instância Redis que correspondem ao padrão.|Redis|
|[redis.info](#redis.info)|Obtém a saída do comando INFO.|^|
|[redis.ping](#redis.ping)|Testa se uma conexão está ativa ou não.|^|
|[redis.slowlog.count](#redis.slowlog.count)|O número de entradas de log lento desde que o Redis foi iniciado.|^|
|[smart.attribute.discovery](#smart.attribute.discovery)|Retorna uma lista de atributos de dispositivos S.M.A.R.T.|S.M.A.R.T.|
|[smart.disk.discovery](#smart.disk.discovery)|Retorna uma lista de dispositivos S.M.A.R.T.|^|
|[smart.disk.get](#smart.disk.get)|Retorna todas as propriedades disponíveis dos dispositivos S.M.A.R.T.|^|
|[systemd.unit.get](#systemd.unit.get)|Retorna todas as propriedades de uma unidade systemd.|Systemd|
|[systemd.unit.info](#systemd.unit.info)|Informações da unidade systemd.|^|
|[systemd.unit.discovery](#systemd.unit.discovery)|A lista de unidades systemd e seus detalhes.|^|
|[web.certificate.get](#web.certificate.get)|Valida os certificados e retorna detalhes do certificado.|Certificados Web|

Veja também:

-   [Plugins embutidos](/manual/extensions/plugins#built-in-plugins)
-   [Plugins carregáveis](/manual/extensions/plugins#loadable-plugins)

[comment]: # ({/db3ceda2-3728d5da})

[comment]: # ({dc120678-3077d649})
### Detalhes da chave do item

Parâmetros sem colchetes angulares são obrigatórios.
Parâmetros marcados com colchetes angulares **<** **>** são opcionais.

[comment]: # ({/dc120678-3077d649})

[comment]: # ({c0531c34-e443ac84})
##### ceph.df.details[connString,<user>,<apikey>] {#ceph.df.details}

<br>
O uso de dados do cluster e a distribuição entre pools.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, apikey** - o nome de usuário e a chave de API para conectar ao Ceph.<br>

[comment]: # ({/c0531c34-e443ac84})

[comment]: # ({35504811-8b08b33c})
##### ceph.osd.stats[connString,<user>,<apikey>] {#ceph.osd.stats}

<br>
Estatísticas agregadas e por OSD.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, apikey** - o nome de usuário e a chave de API para conectar ao Ceph.<br>

[comment]: # ({/35504811-8b08b33c})

[comment]: # ({b0e11d48-07bfdcb6})
##### ceph.osd.discovery[connString,<user>,<apikey>] {#ceph.osd.discovery}

<br>
A lista de OSDs descobertos.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, apikey** - o nome de usuário e a chave de API para conectar ao Ceph.<br>

[comment]: # ({/b0e11d48-07bfdcb6})

[comment]: # ({a1fec239-236454b9})
##### ceph.osd.dump[connString,<user>,<apikey>] {#ceph.osd.dump}

<br>
Os limites de uso e status dos OSDs.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, apikey** - o nome de usuário e a chave de API para conectar ao Ceph.<br>

[comment]: # ({/a1fec239-236454b9})

[comment]: # ({07aea781-04750a8f})
##### ceph.ping[connString,<user>,<apikey>] {#ceph.ping}

<br>
Testa se uma conexão com o Ceph pode ser estabelecida.<br>
Valor de retorno: *0* - a conexão está quebrada (se houver qualquer erro apresentado, incluindo problemas de AUTENTICAÇÃO e configuração); *1* - a conexão foi bem-sucedida.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, apikey** - o nome de usuário e a chave de API para conectar ao Ceph.<br>

[comment]: # ({/07aea781-04750a8f})

[comment]: # ({77065742-5930838a})
##### ceph.pool.discovery[connString,<user>,<apikey>] {#ceph.pool.discovery}

<br>
A lista de pools descobertos.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, apikey** - o nome de usuário e a chave de API para conectar ao Ceph.<br>

[comment]: # ({/77065742-5930838a})

[comment]: # ({57e02fe0-d2e29bd4})
##### ceph.status[connString,<user>,<apikey>] {#ceph.status}

<br>
O status geral do cluster.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, apikey** - o nome de usuário e a chave de API para conectar ao Ceph.<br>

[comment]: # ({/57e02fe0-d2e29bd4})

[comment]: # ({0c7c0596-0f9ad2d9})
##### docker.container_info[<ID>,<info>] {#docker.container.info}

<br>
Informações de baixo nível sobre um container.<br>
Valor de retorno: A saída da chamada de API [ContainerInspect](https://docs.docker.com/engine/api/v1.28/#operation/ContainerInspect) serializada como JSON.

Parâmetros:

-   **ID** - o ID ou nome do container;<br>
-   **info** - a quantidade de informações retornadas.
Valores suportados: *short* (padrão) ou *full*.

O usuário do Agent 2 ('zabbix') deve ser adicionado ao [grupo](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) 'docker' para privilégios suficientes.
Caso contrário, a verificação falhará.

[comment]: # ({/0c7c0596-0f9ad2d9})

[comment]: # ({8660cae8-9e9006b3})
##### docker.container_stats[<ID>] {#docker.container.stats}

<br>
As estatísticas de uso de recursos do container.<br>
Valor de retorno: A saída da chamada de API [ContainerStats](https://docs.docker.com/engine/api/v1.28/#operation/ContainerStats) e a porcentagem de uso da CPU serializada como JSON.

Parâmetro:

-   **ID** - o ID ou nome do container.

O usuário do Agent 2 ('zabbix') deve ser adicionado ao [grupo](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) 'docker' para privilégios suficientes.
Caso contrário, a verificação falhará.

[comment]: # ({/8660cae8-9e9006b3})

[comment]: # ({1aa135d2-30610c8f})
##### docker.containers {#docker.containers}

<br>
A lista de containers.<br>
Valor de retorno: A saída da chamada da API [ContainerList](https://docs.docker.com/engine/api/v1.28/#operation/ContainerList) serializada como JSON.

O usuário do Agent 2 ('zabbix') deve ser adicionado ao [grupo](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) 'docker' para privilégios suficientes.
Caso contrário, a verificação falhará.

[comment]: # ({/1aa135d2-30610c8f})

[comment]: # ({08d667eb-39cceff0})
##### docker.containers.discovery[<options>] {#docker.containers.discovery}

<br>
Retorna a lista de containers.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery/).<br>
Valor de retorno: *objeto JSON*.

Parâmetro:

-   **options** - especifica se todos os containers ou apenas os em execução devem ser descobertos.
Valores suportados: *true* - retorna todos os containers; *false* - retorna apenas os containers em execução (padrão).

O usuário do Agent 2 ('zabbix') deve ser adicionado ao [grupo](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) 'docker' para privilégios suficientes.
Caso contrário, a verificação falhará.

[comment]: # ({/08d667eb-39cceff0})

[comment]: # ({0e079948-7a99eb4b})
##### docker.data.usage {#docker.data.usage}

<br>
Informações sobre o uso atual de dados.<br>
Valor de retorno: A saída da chamada de API [SystemDataUsage](https://docs.docker.com/engine/api/v1.28/#operation/SystemDataUsage) serializada como JSON.

O usuário do Agent 2 ('zabbix') deve ser adicionado ao [grupo](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) 'docker' para privilégios suficientes.
Caso contrário, a verificação falhará.

[comment]: # ({/0e079948-7a99eb4b})

[comment]: # ({051ee3d4-6c71011c})
##### docker.images {#docker.images}

<br>
Retorna a lista de imagens.<br>
Valor de retorno: A saída da chamada de API [ImageList](https://docs.docker.com/engine/api/v1.28/#operation/ImageList) serializada como JSON.

O usuário do Agent 2 ('zabbix') deve ser adicionado ao [grupo](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) 'docker' para privilégios suficientes.
Caso contrário, a verificação falhará.

[comment]: # ({/051ee3d4-6c71011c})

[comment]: # ({94a965a7-1c03f201})
##### docker.images.discovery {#docker.images.discovery}

<br>
Retorna a lista de imagens.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery/).<br>
Valor de retorno: *objeto JSON*.

O usuário do Agent 2 ('zabbix') deve ser adicionado ao [grupo](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) 'docker' para privilégios suficientes.
Caso contrário, a verificação falhará.

[comment]: # ({/94a965a7-1c03f201})

[comment]: # ({b067b5fe-d549fed5})
##### docker.info {#docker.info}

<br>
As informações do sistema.<br>
Valor de retorno: A saída da chamada de API [SystemInfo](https://docs.docker.com/engine/api/v1.28/#operation/SystemInfo) serializada como JSON.

O usuário do Agent 2 ('zabbix') deve ser adicionado ao [grupo](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) 'docker' para privilégios suficientes.
Caso contrário, a verificação falhará.

[comment]: # ({/b067b5fe-d549fed5})

[comment]: # ({0c7a4baa-e8a64d82})
##### docker.ping {#docker.ping}

<br>
Testa se o daemon do Docker está ativo ou não.<br>
Valor de retorno: *1* - a conexão está ativa; *0* - a conexão está quebrada.

O usuário do Agent 2 ('zabbix') deve ser adicionado ao [grupo](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) 'docker' para privilégios suficientes.
Caso contrário, a verificação falhará.

[comment]: # ({/0c7a4baa-e8a64d82})

[comment]: # ({c10d6d06-96264c65})
##### ember.get[<uri>,<path>] {#ember.get}

<br>
Retorna o resultado do dispositivo solicitado.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - URI do dispositivo Ember+.
Padrão: 127.0.0.1:9998;<br>
-   **path** - Caminho OID para o dispositivo.
Vazio por padrão, retorna os dados da coleção raiz.<br>

[comment]: # ({/c10d6d06-96264c65})

[comment]: # ({7849bde9-d4eb298e})
##### memcached.ping[connString,<user>,<password>] {#memcached.ping}

<br>
Testa se uma conexão está ativa ou não.<br>
Valor de retorno: *1* - a conexão está ativa; *0* - a conexão está quebrada (se houver qualquer erro apresentado, incluindo AUTH e problemas de configuração).

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do Memcached.<br>

[comment]: # ({/7849bde9-d4eb298e})

[comment]: # ({52d1a7a8-ceb374d4})
##### memcached.stats[connString,<user>,<password>,<type>] {#memcached.stats}

<br>
Obtém a saída do comando STATS.<br>
Valor de retorno: *JSON* - a saída é serializada como JSON.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do Memcached;<br>
-   **type** - tipo de estatística a ser retornada: *items*, *sizes*, *slabs* ou *settings* (vazio por padrão, retorna estatísticas gerais).

[comment]: # ({/52d1a7a8-ceb374d4})

[comment]: # ({96758cfd-ba10c6a3})
##### mongodb.collection.stats[connString,<user>,<password>,<database>,collection] {#mongodb.collection.stats}

<br>
Retorna várias estatísticas de armazenamento para uma determinada coleção.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB;<br>
-   **database** - o nome do banco de dados (padrão: admin);<br>
-   **collection** - o nome da coleção.

[comment]: # ({/96758cfd-ba10c6a3})

[comment]: # ({cd6b8821-d3f908ab})
##### mongodb.collections.discovery[connString,<user>,<password>] {#mongodb.collections.discovery}

<br>
Retorna uma lista de coleções descobertas.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.<br>

[comment]: # ({/cd6b8821-d3f908ab})

[comment]: # ({f403e136-d9af9de6})
##### mongodb.collections.usage[connString,<user>,<password>] {#mongodb.collections.usage}

<br>
Retorna as estatísticas de uso para as coleções.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.<br>

[comment]: # ({/f403e136-d9af9de6})

[comment]: # ({35a0f44c-20da93d0})
##### mongodb.connpool.stats[connString,<user>,<password>] {#mongodb.connpool.stats}

<br>
Retorna informações sobre as conexões de saída abertas da instância de banco de dados atual para outros membros do cluster sharded ou do conjunto de réplicas.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.

[comment]: # ({/35a0f44c-20da93d0})

[comment]: # ({15d8595f-52b800b7})
##### mongodb.db.stats[connString,<user>,<password>,<database>] {#mongodb.db.stats}

<br>
Retorna as estatísticas que refletem o estado do sistema do banco de dados especificado.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB;<br>
-   **database** - o nome do banco de dados (padrão: admin).<br>

[comment]: # ({/15d8595f-52b800b7})

[comment]: # ({3cafe4a6-e12a4df1})
##### mongodb.db.discovery[connString,<user>,<password>] {#mongodb.db.discovery}

<br>
Retorna uma lista de bancos de dados descobertos.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.<br>

[comment]: # ({/3cafe4a6-e12a4df1})

[comment]: # ({9d00bcc9-2d0db89c})
##### mongodb.jumbo_chunks.count[connString,<user>,<password>] {#mongodb.jumbo.chunks.count}

<br>
Retorna a contagem de jumbo chunks.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.<br>

[comment]: # ({/9d00bcc9-2d0db89c})

[comment]: # ({f8da8fd1-5bb28367})
##### mongodb.oplog.stats[connString,<user>,<password>] {#mongodb.oplog.stats}

<br>
Retorna o status do conjunto de réplicas, usando dados coletados do oplog.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.<br>

[comment]: # ({/f8da8fd1-5bb28367})

[comment]: # ({f43ecfdd-57fd60cc})
##### mongodb.ping[connString,<user>,<password>] {#mongodb.ping}

<br>
Testa se uma conexão está ativa ou não.<br>
Valor de retorno: *1* - a conexão está ativa; *0* - a conexão está quebrada (se houver qualquer erro apresentado, incluindo problemas de AUTENTICAÇÃO e configuração).

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.<br>

[comment]: # ({/f43ecfdd-57fd60cc})

[comment]: # ({0f7e3c66-7bd73d75})
##### mongodb.rs.config[connString,<user>,<password>] {#mongodb.rs.config}

<br>
Retorna a configuração atual do conjunto de réplicas.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.<br>

[comment]: # ({/0f7e3c66-7bd73d75})

[comment]: # ({ab923404-fbfe0a2b})
##### mongodb.rs.status[connString,<user>,<password>] {#mongodb.rs.status}

<br>
Retorna o status do replica set do ponto de vista do membro onde o método é executado.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.<br>

[comment]: # ({/ab923404-fbfe0a2b})

[comment]: # ({263d5f42-df1e29bd})
##### mongodb.server.status[connString,<user>,<password>] {#mongodb.server.status}

<br>
Retorna o estado do banco de dados.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.<br>

[comment]: # ({/263d5f42-df1e29bd})

[comment]: # ({1ffbe870-989959f8})
##### mongodb.sh.discovery[connString,<user>,<password>] {#mongodb.sh.discovery}

<br>
Retorna a lista de shards descobertos presentes no cluster.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.<br>

[comment]: # ({/1ffbe870-989959f8})

[comment]: # ({3b5f81c6-28a9c65c})
##### mongodb.version[connString,<user>,<password>] {#mongodb.version}

<br>
Retorna a versão do servidor de banco de dados.<br>
Valor de retorno: *String*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MongoDB.<br>

[comment]: # ({/3b5f81c6-28a9c65c})

[comment]: # ({b367870a-d1bb976a})
##### mqtt.get[<broker url>,topic,<user>,<password>] {#mqtt.get}

<br>
Assina um tópico específico ou tópicos (com curingas) do broker fornecido e aguarda publicações.<br>
Valor de retorno: Dependendo do conteúdo do tópico.
Se curingas forem usados, retorna o conteúdo do tópico como JSON.

Parâmetros:

-   **broker url** - a URL do broker MQTT no formato `protocol://host:port` sem parâmetros de consulta (protocolos suportados: `tcp`, `ssl`, `ws`).
Se nenhum valor for especificado, o agent usará `tcp://localhost:1883`.
Se um protocolo ou porta forem omitidos, o protocolo padrão (`tcp`) ou porta (`1883`) serão usados; <br>
-   **topic** - o tópico MQTT (obrigatório).
Curingas (+,\#) são suportados;<br>
-   **user, password** - as credenciais de autenticação (se necessário).<br>

Comentários:

-   O item deve ser configurado como uma [verificação ativa](/manual/appendix/items/activepassive#active_checks) (tipo de item 'Zabbix agent (active)');
-   Certificados de criptografia TLS podem ser usados salvando-os em um local padrão (por exemplo, diretório `/etc/ssl/certs/` para Ubuntu).
Para TLS, use o esquema `tls://`.

[comment]: # ({/b367870a-d1bb976a})

[comment]: # ({c758a482-6c398c8e})
##### mssql.availability.group.get[URI,<user>,<password>] {#mssql-availability-groups}

<br>
Retorna grupos de disponibilidade.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **URI** - URI do servidor MSSQL (o único esquema suportado é `sqlserver://`).
Credenciais embutidas serão ignoradas.
Desde o Zabbix 7.0.6, é possível especificar um nome de instância como parte da URI, ou seja: `sqlserver://localhost/InstanceName` (sem porta).
Se a porta for especificada, o nome da instância será ignorado;<br>
-   **user, password** - nome de usuário, senha para enviar ao servidor MSSQL protegido.<br>

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/c758a482-6c398c8e})

[comment]: # ({cff7cb15-cd610587})
##### mssql.custom.query[URI,<user>,<password>,queryName,<args...>] {#mssql-custom-query}

<br>
Retorna o resultado de uma consulta personalizada.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **URI** - URI do servidor MSSQL (o único esquema suportado é `sqlserver://`).
Credenciais embutidas serão ignoradas.
Desde o Zabbix 7.0.6, é possível especificar um nome de instância como parte da URI, ou seja: `sqlserver://localhost/InstanceName` (sem porta).
Se a porta for especificada, o nome da instância será ignorado;<br>
-   **user, password** - nome de usuário, senha para enviar ao servidor MSSQL protegido;<br>
-   **queryName** - nome de uma consulta personalizada configurada em `Plugins.MSSQL.CustomQueriesDir` sem a extensão .sql;<br>
-   **args** - um ou vários argumentos separados por vírgula para passar para a consulta.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/cff7cb15-cd610587})

[comment]: # ({1ac6c50b-2ccaed02})
##### mssql.db.get {#mssql-db}

<br>
Retorna todos os bancos de dados MSSQL disponíveis.<br>
Valor de retorno: *objeto JSON*.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/1ac6c50b-2ccaed02})

[comment]: # ({6d8517ce-9a01c58d})
##### mssql.job.status.get {#mssql-job-status}

<br>
Retorna o status dos jobs.<br>
Valor de retorno: *objeto JSON*.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/6d8517ce-9a01c58d})

[comment]: # ({2a52aabe-82f6b4a7})
##### mssql.last.backup.get {#mssql-last-backup}

<br>
Retorna o horário do último backup de todos os bancos de dados.<br>
Valor de retorno: *objeto JSON*.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/2a52aabe-82f6b4a7})

[comment]: # ({95787e7d-e113d3b4})
##### mssql.local.db.get {#mssql-local-db}

<br>
Retorna bancos de dados que estão participando de um grupo de disponibilidade Always On e réplica (primária ou secundária) e estão localizados no servidor ao qual a conexão foi estabelecida.<br>
Valor de retorno: *objeto JSON*.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/95787e7d-e113d3b4})

[comment]: # ({8f113698-fe193722})
##### mssql.mirroring.get {#mssql-mirroring}

<br>
Retorna informações de espelhamento.<br>
Valor de retorno: *objeto JSON*.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/8f113698-fe193722})

[comment]: # ({4bc2a11b-0473c1ed})
##### mssql.nonlocal.db.get {#mssql-nonlocal-db}

<br>
Retorna bancos de dados que estão participando de um grupo de disponibilidade Always On e réplica (primária ou secundária) localizada em outros servidores (o banco de dados não é local para a instância do SQL Server à qual a conexão foi estabelecida).<br>
Valor de retorno: *objeto JSON*.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/4bc2a11b-0473c1ed})

[comment]: # ({36081164-57c1330b})
##### mssql.perfcounter.get {#mssql-perfcounter}

<br>
Retorna os contadores de desempenho.<br>
Valor de retorno: *objeto JSON*.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/36081164-57c1330b})

[comment]: # ({14087a0e-b73763b6})
##### mssql.ping {#mssql-ping}

<br>
Ping no banco de dados.
Teste se a conexão está corretamente configurada.<br>
Valor de retorno: *1* - ativo, *0* - inativo.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/14087a0e-b73763b6})

[comment]: # ({068c42ed-6dcbc5f2})
##### mssql.quorum.get {#mssql-quorum}

<br>
Retorna as informações do quorum.<br>
Valor de retorno: *objeto JSON*.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/068c42ed-6dcbc5f2})

[comment]: # ({1dda2a9d-deb94054})
##### mssql.quorum.member.get {#mssql-quorum-member}

<br>
Retorna os membros do quorum.<br>
Valor de retorno: *objeto JSON*.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/1dda2a9d-deb94054})

[comment]: # ({1c63fdb0-33120c2e})
##### mssql.replica.get {#mssql-replica}

<br>
Retorna as réplicas.<br>
Valor de retorno: *objeto JSON*.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/1c63fdb0-33120c2e})

[comment]: # ({6a4b3ea9-c4cbbde9})
##### mssql.version {#mssql-version}

<br>
Retorna a versão do MSSQL.<br>
Valor de retorno: *String*.

Para mais informações, consulte o readme do [plugin MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0).

[comment]: # ({/6a4b3ea9-c4cbbde9})

[comment]: # ({c5fa9eda-mysql})
##### mysql.custom.query[connString,<user>,<password>,queryName,<args...>] {#mysql.custom.query}

<br>
Retorna o resultado de uma consulta personalizada.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - URI ou nome da sessão;<br>
-   **user, password** - credenciais de login do MySQL;<br>
-   **queryName** - nome de uma consulta personalizada, deve corresponder ao nome do arquivo SQL sem extensão;<br>
-   **args** - um ou vários argumentos separados por vírgula para passar para a consulta.

Para mais informações, consulte o readme do [plugin MySQL](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/mysql/README.md?at=refs%2Fheads%2Frelease%2F7.0), seção *Consultas personalizadas*.

[comment]: # ({/c5fa9eda-mysql})

[comment]: # ({a13b93a2-87221485})
##### mysql.db.discovery[connString,<user>,<password>] {#mysql.db.discovery}

<br>
Retorna a lista de bancos de dados MySQL.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: O resultado da consulta SQL "show databases" no formato JSON LLD.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MySQL.<br>

[comment]: # ({/a13b93a2-87221485})

[comment]: # ({7e0d7805-661ad031})
##### mysql.db.size[connString,<user>,<password>,<database name>] {#mysql.db.size}

<br>
O tamanho do banco de dados em bytes.<br>
Valor de retorno: Resultado da consulta SQL "select coalesce(sum(data_length + index_length),0) as size from information_schema.tables where table_schema=?" para um banco de dados específico em bytes.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MySQL;<br>
-   **database name** - o nome do banco de dados.

[comment]: # ({/7e0d7805-661ad031})

[comment]: # ({a3ee5128-c135cdf1})
##### mysql.get_status_variables[connString,<user>,<password>] {#mysql.get.status.variables}

<br>
Valores das variáveis de status globais.<br>
Valor de retorno: Resultado da consulta SQL "show global status" em formato JSON.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MySQL.<br>

[comment]: # ({/a3ee5128-c135cdf1})

[comment]: # ({a67f6196-353c20ea})
##### mysql.ping[connString,<user>,<password>] {#mysql.ping}

<br>
Testa se uma conexão está ativa ou não.<br>
Valor de retorno: *1* - a conexão está ativa; *0* - a conexão está quebrada (se houver qualquer erro apresentado, incluindo problemas de AUTENTICAÇÃO e configuração).

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MySQL.<br>

[comment]: # ({/a67f6196-353c20ea})

[comment]: # ({c3d8cc27-baf67c1f})
##### mysql.replication.discovery[connString,<user>,<password>] {#mysql.replication.discovery}

<br>
Retorna a lista de replicações do MySQL.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: o resultado da consulta SQL `SHOW SLAVE STATUS` ou `SHOW REPLICA STATUS` no formato JSON LLD.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MySQL.<br>

[comment]: # ({/c3d8cc27-baf67c1f})

[comment]: # ({0573bd0e-90f6ce4d})
##### mysql.replication.get_slave_status[connString,<user>,<password>,<master host>] {#mysql.replication.get.slave.status}

<br>
O status da replicação.<br>
Valor de retorno: resultado da consulta SQL `SHOW SLAVE STATUS` ou `SHOW REPLICA STATUS` em formato JSON.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MySQL;<br>
-   **master host** - o nome do host mestre de replicação.
Se nenhum for encontrado, um erro é retornado.
Se este parâmetro não for especificado, todos os hosts serão retornados.<br>

[comment]: # ({/0573bd0e-90f6ce4d})

[comment]: # ({9a93a3c2-f55a22aa})
##### mysql.version[connString,<user>,<password>] {#mysql.version}

<br>
A versão do MySQL.<br>
Valor de retorno: *String* (com a versão da instância do MySQL).

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **user, password** - as credenciais de login do MySQL.<br>

[comment]: # ({/9a93a3c2-f55a22aa})

[comment]: # ({976757a5-0afa530f})
##### net.dns.get[<ip>,name,<type>,<timeout>,<count>,<protocol>,"<flags>"] {#net.dns.get}

Executa uma consulta DNS e retorna informações detalhadas do registro DNS.<br>
Este item é uma versão estendida do item de agent Zabbix [`net.dns.record`](/manual/config/items/itemtypes/zabbix_agent#net.dns.record) com mais tipos de registros e flags personalizáveis suportadas.<br>
Valores de retorno: *objeto JSON*

Parâmetros:

-   **ip** - o endereço IP do servidor DNS (deixe em branco para o servidor DNS padrão);
-   **name** - o nome DNS a ser consultado;
-   **type** - o tipo de registro a ser consultado (o padrão é *SOA*);
-   **timeout** - o tempo limite para a solicitação em segundos (o padrão é 1 segundo);
-   **count** - o número de tentativas para a solicitação (o padrão é 2);
-   **protocol** - o protocolo usado para executar consultas DNS: *udp* (padrão) ou *tcp*;
-   **flags** - um ou mais argumentos separados por vírgula para passar para uma consulta.

Comentários:

-   Os valores possíveis para `type` são: *A*, *NS*, *MD*, *MF*, *CNAME*, *SOA*, *MB*, *MG*, *MR*, *NULL*, *PTR*, *HINFO*, *MINFO*, *MX*, *TXT*, *RP*, *AFSDB*, *X25*, *ISDN*, *RT*, *NSAPPTR*, *SIG*, *KEY*, *PX*, *GPOS*, *AAAA*, *LOC*, *NXT*, *EID*, *NIMLOC*, *SRV*, *ATMA*, *NAPTR*, *KX*, *CERT*, *DNAME*, *OPT*, *APL*, *DS*, *SSHFP*, *IPSECKEY*, *RRSIG*, *NSEC*, *DNSKEY*, *DHCID*, *NSEC3*, *NSEC3PARAM*, *TLSA*, *SMIMEA*, *HIP*, *NINFO*, *RKEY*, *TALINK*, *CDS*, *CDNSKEY*, *OPENPGPKEY*, *CSYNC*, *ZONEMD*, *SVCB*, *HTTPS*, *SPF*, *UINFO*, *UID*, *GID*, *UNSPEC*, *NID*, *L32*, *L64*, *LP*, *EUI48*, *EUI64*, *URI*, *CAA*, *AVC*, *AMTRELAY*.
Observe que os valores devem estar apenas em maiúsculas; valores em minúsculas ou mistos não são suportados.
-   Para pesquisas de DNS reverso (quando `type` é definido como *PTR*), você pode fornecer o nome DNS tanto no formato invertido quanto no não invertido (veja exemplos abaixo).
Observe que quando o registro PTR é solicitado, o nome DNS é na verdade um endereço IP.
-   Os valores possíveis para `flags` são: *cdflag* ou *nocdflag* (padrão), *rdflag* (padrão) ou *nordflag*, *dnssec* ou *nodnssec* (padrão), *nsid* ou *nonsid* (padrão), *edns0* (padrão) ou *noedns0*, *aaflag* ou *noaaflag* (padrão), *adflag* ou *noadflag* (padrão).
As `flags` *dnssec* e *nsid* não podem ser usadas junto com *noedns0*, pois ambas requerem *edns0*.
Observe que os valores devem estar apenas em minúsculas; valores em maiúsculas ou mistos não são suportados.
-   Nomes de domínio internacionalizados não são suportados, use nomes codificados em IDNA.
-   A saída é um objeto contendo informações do registro DNS com base nos parâmetros fornecidos (veja [mais detalhes](/manual/appendix/items/return_values_net_dns_get)).

Exemplos:

```bash
net.dns.get[192.0.2.0,example.com,DNSKEY,3,3,tcp,"cdflag,rdflag,nsid"]

net.dns.get[,198.51.100.1,PTR,,,,"cdflag,rdflag,nsid"]
net.dns.get[,1.100.51.198.in-addr.arpa,PTR,,,,"cdflag,rdflag,nsid"]

net.dns.get[,2a00:1450:400f:800::200e,PTR,,,,"cdflag,rdflag,nsid"]
net.dns.get[,e.0.0.2.0.0.0.0.0.0.0.0.0.0.0.0.0.0.8.0.f.0.0.4.0.5.4.1.0.0.a.2.ip6.arpa,PTR,,,,"cdflag,rdflag,nsid"]
```

[comment]: # ({/976757a5-0afa530f})

[comment]: # ({6cf4c80f-9773f5ca})
##### oracle.diskgroups.stats[connString,<user>,<password>,<service>,<diskgroup>] {#oracle.diskgroups.stats}

<br>
Retorna as estatísticas dos grupos de disco do Automatic Storage Management (ASM).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportada desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle;<br>
-   **diskgroup** - o nome do grupo de disco ASM a ser consultado.

[comment]: # ({/6cf4c80f-9773f5ca})

[comment]: # ({e9802758-ecd5f683})
##### oracle.diskgroups.discovery[connString,<user>,<password>,<service>] {#oracle.diskgroups.discovery}

<br>
Retorna a lista de grupos de disco ASM.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportada desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta anexar uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.<br>

[comment]: # ({/e9802758-ecd5f683})

[comment]: # ({45b0e15f-dcf5ffe2})
##### oracle.archive.info[connString,<user>,<password>,<service>,<destination>] {#oracle.archive.info}

<br>
As estatísticas dos logs de arquivamento.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas, não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle;<br>
-   **destination** - o nome do destino a ser consultado.

[comment]: # ({/45b0e15f-dcf5ffe2})

[comment]: # ({d30e5d4d-a1afc726})
##### oracle.cdb.info[connString,<user>,<password>,<service>,<database>] {#oracle.cdb.info}

<br>
Informações dos Container Databases (CDBs).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle;<br>
-   **database** - o nome do banco de dados a ser consultado.

[comment]: # ({/d30e5d4d-a1afc726})

[comment]: # ({94c6c9e5-83723c39})
##### oracle.custom.query[connString,<user>,<password>,<service>,queryName,<args...>] {#oracle.custom.query}

<br>
O resultado de uma consulta personalizada.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle;<br>
-   **queryName** - o nome de uma consulta personalizada, deve corresponder ao nome do arquivo SQL sem extensão;<br>
-   **args** - um ou vários argumentos separados por vírgula para passar para a consulta.

Comentários:
-   Os dados retornados são convertidos automaticamente em JSON.
-   Evite retornar JSON diretamente das consultas, pois ele será corrompido quando o plugin tentar convertê-lo novamente em JSON.

[comment]: # ({/94c6c9e5-83723c39})

[comment]: # ({c64bc1a7-ef413040})
##### oracle.datafiles.stats[connString,<user>,<password>,<service>] {#oracle.datafiles.stats}

<br>
Retorna as estatísticas dos arquivos de dados.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportada desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.

[comment]: # ({/c64bc1a7-ef413040})

[comment]: # ({3c0135b5-3aee96da})
##### oracle.db.discovery[connString,<user>,<password>,<service>] {#oracle.db.discovery}

<br>
Retorna a lista de bancos de dados.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese de abertura “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.<br>

[comment]: # ({/3c0135b5-3aee96da})

[comment]: # ({6dcc4642-d1925e26})
##### oracle.fra.stats[connString,<user>,<password>,<service>] {#oracle.fra.stats}

<br>
Retorna as estatísticas da Fast Recovery Area (FRA).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.<br>

[comment]: # ({/6dcc4642-d1925e26})

[comment]: # ({b2827daf-d0b09033})
##### oracle.instance.info[connString,<user>,<password>,<service>] {#oracle.instance.info}

<br>
As estatísticas da instância.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.<br>

[comment]: # ({/b2827daf-d0b09033})

[comment]: # ({884b5b01-e6cb70e2})
##### oracle.pdb.info[connString,<user>,<password>,<service>,<database>] {#oracle.pdb.info}

<br>
Informações sobre Pluggable Databases (PDBs).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço do Oracle;<br>
-   **database** - o nome do banco de dados a ser consultado.

[comment]: # ({/884b5b01-e6cb70e2})

[comment]: # ({1b8bb580-7cabfeb8})
##### oracle.pdb.discovery[connString,<user>,<password>,<service>] {#oracle.pdb.discovery}

<br>
Retorna a lista de PDBs.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.<br>

[comment]: # ({/1b8bb580-7cabfeb8})

[comment]: # ({6a3e3b5e-2ca3eeaf})
##### oracle.pga.stats[connString,<user>,<password>,<service>] {#oracle.pga.stats}

<br>
Retorna as estatísticas da Program Global Area (PGA).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.<br>

[comment]: # ({/6a3e3b5e-2ca3eeaf})

[comment]: # ({3df3b4b9-e13b9288})
##### oracle.ping[connString,<user>,<password>,<service>] {#oracle.ping}

<br>
Testa se uma conexão com o Oracle pode ser estabelecida.<br>
Valor de retorno: *1* - a conexão foi bem-sucedida; *0* - a conexão falhou (se houver qualquer erro apresentado, incluindo problemas de AUTENTICAÇÃO e configuração).

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda são ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (a opção de login não diferencia maiúsculas de minúsculas e não deve conter espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.<br>

Exemplos:

```default
oracle.ping[tcp://127.0.0.1:1521,ZABBIX_MON,zabbix,xe]
oracle.ping[localhost,ZABBIX_MON,zabbix,xe]
oracle.ping[zbx_tns_example,ZABBIX_MON,zabbix,xe]
oracle.ping["(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=localhost)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=xe)))",ZABBIX_MON,zabbix]
```

[comment]: # ({/3df3b4b9-e13b9288})

[comment]: # ({b4c359e7-77cd7d3d})
##### oracle.proc.stats[connString,<user>,<password>,<service>] {#oracle.proc.stats}

<br>
Retorna as estatísticas de processos.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda são ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.<br>

[comment]: # ({/b4c359e7-77cd7d3d})

[comment]: # ({575d6a63-f219cf27})
##### oracle.redolog.info[connString,<user>,<password>,<service>] {#oracle.redolog.info}

<br>
As informações do arquivo de log do arquivo de controle.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.<br>

[comment]: # ({/575d6a63-f219cf27})

[comment]: # ({49bc9bda-2008672b})
##### oracle.sga.stats[connString,<user>,<password>,<service>] {#oracle.sga.stats}

<br>
Retorna as estatísticas da System Global Area (SGA).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportada desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese de abertura “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.<br>

[comment]: # ({/49bc9bda-2008672b})

[comment]: # ({b3e05055-2a343448})
##### oracle.sessions.stats[connString,<user>,<password>,<service>,<lockMaxTime>] {#oracle.sessions.stats}

<br>
Retorna as estatísticas das sessões.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportada desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço do Oracle;<br>
-   **lockMaxTime** - a duração máxima do bloqueio da sessão em segundos para contar a sessão como bloqueada por tempo prolongado.
Padrão: 600 segundos.

[comment]: # ({/b3e05055-2a343448})

[comment]: # ({d98390dd-585ccbd4})
##### oracle.sys.metrics[connString,<user>,<password>,<service>,<duration>] {#oracle.sys.metrics}

<br>
Retorna um conjunto de valores de métricas do sistema.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese de abertura “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas, não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle;<br>
-   **duration** - o intervalo de captura (em segundos) dos valores das métricas do sistema.
Valores possíveis: *60* — duração longa (padrão), *15* — duração curta.

[comment]: # ({/d98390dd-585ccbd4})

[comment]: # ({76cd1c3c-4ad20624})
##### oracle.sys.params[connString,<user>,<password>,<service>] {#oracle.sys.params}

<br>
Retorna um conjunto de valores de parâmetros do sistema.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas, não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.<br>

[comment]: # ({/76cd1c3c-4ad20624})

[comment]: # ({94ccb44e-fd9b5b8e})
##### oracle.ts.stats[connString,<user>,<password>,<service>,<tablespace>,<type>,<conname>] {#oracle.ts.stats}

<br>
Retorna as estatísticas das tablespaces.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle;<br>
-   **tablespace** - nome da tablespace a ser consultada.
Padrão (se deixado em branco e `type` estiver definido):
    - "TEMP" (se `type` estiver definido como "TEMPORARY");
    - "USERS" (se `type` estiver definido como "PERMANENT").
-   **type** - o tipo de tablespace a ser consultada.
Padrão (se `tablespace` estiver definido): "PERMANENT".
-   **conname** - nome do container para o qual a informação é necessária.

Se `tablespace`, `type` ou `conname` forem omitidos, o item retornará as estatísticas das tablespaces para todos os containers correspondentes (incluindo PDBs e CDB).

[comment]: # ({/94ccb44e-fd9b5b8e})

[comment]: # ({0a1e94c5-836285d4})
##### oracle.ts.discovery[connString,<user>,<password>,<service>] {#oracle.ts.discovery}

<br>
Retorna uma lista de tablespaces.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle.

[comment]: # ({/0a1e94c5-836285d4})

[comment]: # ({5e24c448-213a30fa})
##### oracle.user.info[connString,<user>,<password>,<service>,<username>] {#oracle.user.info}

<br>
Retorna informações do usuário Oracle.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas, não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço Oracle;<br>
-   **username** - o nome de usuário para o qual as informações são necessárias.
Nomes de usuário em minúsculas não são suportados.
Padrão: usuário atual.

[comment]: # ({/5e24c448-213a30fa})

[comment]: # ({4dd048a2-6727a9fe})
##### oracle.version[connString,<user>,<password>,<service>] {#oracle.version}

<br>
Retorna a versão do servidor de banco de dados.<br>
Valor de retorno: *String*.

Parâmetros:

-   **connString** - pode ser:<br>
    -   o URI - se nenhuma sessão com o nome fornecido for encontrada e `Plugins.Oracle.ResolveTNS` estiver definido como false.
    Se contiver um esquema (por exemplo, "tcp://"), porta (por exemplo, 1521) ou ambos, a opção ResolveTNS não será considerada e, de qualquer forma, será tratada como URI;<br>
    -   nome da sessão - se tal nome for encontrado no arquivo de configuração do plugin;<br>
    -   chave TNS (suportado desde o Zabbix 7.0.19) - se a opção ResolveTNS estiver definida como true e nenhuma das condições acima se aplicar;<br>
    -   valor TNS (suportado desde o Zabbix 7.0.19) - se começar com o parêntese aberto “(“ (espaços à esquerda são ignorados).
    Neste caso, a opção ResolveTNS não é considerada.<br>
-   **user** - o nome de usuário do Oracle, suporta a adição de uma das opções de login `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm` ou `as sysrac` no formato `user as sysdba` (uma opção de login não diferencia maiúsculas de minúsculas e não deve conter um espaço à direita).
Observe que apenas as opções de login `as sysdba`, `as sysoper` ou `as sysasm` são suportadas antes do Zabbix 7.0.18;<br>
-   **password** - a senha do Oracle;<br>
-   **service** - o nome do serviço do Oracle.

[comment]: # ({/4dd048a2-6727a9fe})

[comment]: # ({22c78674-681f20c2})
##### pgsql.autovacuum.count[uri,<username>,<password>,<database name>] {#pgsql.autovacuum.count}

<br>
O número de workers de autovacuum.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) de postgresql.conf é usado).<br>

[comment]: # ({/22c78674-681f20c2})

[comment]: # ({f76d0a72-d00cb61c})
##### pgsql.archive[uri,<username>,<password>,<database name>] {#pgsql.archive}

<br>
As informações sobre arquivos arquivados.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) de postgresql.conf é usado).<br>

[comment]: # ({/f76d0a72-d00cb61c})

[comment]: # ({ea93c199-00011d59})
##### pgsql.bgwriter[uri,<username>,<password>,<database name>] {#pgsql.bgwriter}

<br>
O número combinado de checkpoints para o cluster de banco de dados, dividido por tipo de checkpoint.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) de postgresql.conf é usado).<br>

[comment]: # ({/ea93c199-00011d59})

[comment]: # ({ae720a2a-00ab276d})
##### pgsql.cache.hit[uri,<username>,<password>,<database name>] {#pgsql.cache.hit}

<br>
A taxa de acerto do buffer cache do PostgreSQL.<br>
Valor de retorno: *Float*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/ae720a2a-00ab276d})

[comment]: # ({03ce9aae-32909ece})
##### pgsql.connections[uri,<username>,<password>,<database name>] {#pgsql.connections}

<br>
Retorna conexões por tipo.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/03ce9aae-32909ece})

[comment]: # ({54ecaf29-21431ffe})
##### pgsql.custom.query[uri,<username>,<password>,queryName,<args...>] {#pgsql.custom.query}

<br>
Retorna o resultado de uma consulta personalizada.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **queryName** - o nome de uma consulta personalizada, deve corresponder ao nome do arquivo SQL sem extensão;<br>
-   **args** - um ou vários argumentos separados por vírgula para passar para a consulta.

[comment]: # ({/54ecaf29-21431ffe})

[comment]: # ({e5193e7e-11f6be08})
##### pgsql.db.age[uri,<username>,<password>,<database name>] {#pgsql.db.age}

<br>
A idade do FrozenXID mais antigo do banco de dados.<br>
Valor de retorno: *Inteiro*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/e5193e7e-11f6be08})

[comment]: # ({6f17b53f-ae9c9740})
##### pgsql.db.bloating_tables[uri,<username>,<password>,<database name>] {#pgsql.db.bloating.tables}

<br>
O número de tabelas inchadas por banco de dados.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/6f17b53f-ae9c9740})

[comment]: # ({0576908c-bead66f0})
##### pgsql.db.discovery[uri,<username>,<password>,<database name>] {#pgsql.db.discovery}

<br>
A lista de bancos de dados do PostgreSQL.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) de postgresql.conf é usado).<br>

[comment]: # ({/0576908c-bead66f0})

[comment]: # ({6bc482ee-a209d73f})
##### pgsql.db.size[uri,<username>,<password>,<database name>] {#pgsql.db.size}

<br>
O tamanho do banco de dados em bytes.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, é usado o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf).<br>

[comment]: # ({/6bc482ee-a209d73f})

[comment]: # ({18f22f41-2a2e3c05})
##### pgsql.dbstat[uri,<username>,<password>,<database name>] {#pgsql.dbstat}

<br>
Coleta as estatísticas por banco de dados.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/18f22f41-2a2e3c05})

[comment]: # ({92c404fa-96f0fa06})
##### pgsql.dbstat.sum[uri,<username>,<password>,<database name>] {#pgsql.dbstat.sum}

<br>
Os dados resumidos para todos os bancos de dados em um cluster.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/92c404fa-96f0fa06})

[comment]: # ({4f4ff5b5-14ca0aec})
##### pgsql.locks[uri,<username>,<password>,<database name>] {#pgsql.locks}

<br>
Informações sobre bloqueios concedidos por banco de dados.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery).<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/4f4ff5b5-14ca0aec})

[comment]: # ({2f79f035-f37282e1})
##### pgsql.oldest.xid[uri,<username>,<password>,<database name>] {#pgsql.oldest.xid}

<br>
A idade do XID mais antigo.<br>
Valor de retorno: *Inteiro*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/2f79f035-f37282e1})

[comment]: # ({76bd675e-a61feaf8})
##### pgsql.ping[uri,<username>,<password>,<database name>] {#pgsql.ping}

<br>
Testa se uma conexão está ativa ou não.<br>
Valor de retorno: *1* - a conexão está ativa; *0* - a conexão está quebrada (se houver qualquer erro apresentado, incluindo problemas de AUTENTICAÇÃO e configuração).

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/76bd675e-a61feaf8})

[comment]: # ({a11a211b-1240f49d})
##### pgsql.queries[uri,<username>,<password>,<database name>,período de tempo] {#pgsql.queries}

<br>
Métricas de consultas por tempo de execução.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado);<br>
-   **período de tempo** - o limite de tempo de execução para a contagem de consultas lentas (deve ser um inteiro positivo).

[comment]: # ({/a11a211b-1240f49d})

[comment]: # ({47358084-7da2d7a1})
##### pgsql.replication.count[uri,<username>,<password>] {#pgsql.replication.count}

<br>
O número de servidores standby.<br>
Valor de retorno: *Inteiro*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL.

[comment]: # ({/47358084-7da2d7a1})

[comment]: # ({10745ed9-46c214a7})
##### pgsql.replication.process[uri,<username>,<password>] {#pgsql.replication.process}

<br>
O atraso de flush, atraso de gravação e atraso de reprodução por cada processo de envio.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL.

[comment]: # ({/10745ed9-46c214a7})

[comment]: # ({0218eeb9-4e97798b})
##### pgsql.replication.process.discovery[uri,<username>,<password>] {#pgsql.replication.process.discovery}

<br>
A descoberta do nome do processo de replicação.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL.

[comment]: # ({/0218eeb9-4e97798b})

[comment]: # ({03869f1d-2db43ebf})
##### pgsql.replication.recovery_role[uri,<username>,<password>] {#pgsql.replication.recovery.role}

<br>
O status de recuperação.<br>
Valor de retorno: *0* - modo master; *1* - a recuperação ainda está em andamento (modo standby).

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL.

[comment]: # ({/03869f1d-2db43ebf})

[comment]: # ({fa4ca4ae-0b42de61})
##### pgsql.replication.status[uri,<username>,<password>] {#pgsql.replication.status}

<br>
O status da replicação.<br>
Valor de retorno: *0* - streaming está inativo; *1* - streaming está ativo; *2* - modo master.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL.

[comment]: # ({/fa4ca4ae-0b42de61})

[comment]: # ({733430cc-dce31b13})
##### pgsql.replication_lag.b[uri,<username>,<password>] {#pgsql.replication.lag.b}

<br>
O atraso de replicação em bytes.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL.

[comment]: # ({/733430cc-dce31b13})

[comment]: # ({39a7c467-911ce6f3})
##### pgsql.replication_lag.sec[uri,<username>,<password>] {#pgsql.replication.lag.sec}

<br>
O atraso de replicação em segundos.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL.

[comment]: # ({/39a7c467-911ce6f3})

[comment]: # ({f073e1ef-a81f90e6})
##### pgsql.uptime[uri,<username>,<password>,<database name>] {#pgsql.uptime}

<br>
O tempo de atividade do PostgreSQL em milissegundos.<br>
Valor de retorno: *Float*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/f073e1ef-a81f90e6})

[comment]: # ({b01a8d76-35ce2a14})
##### pgsql.version[uri,<username>,<password>,<database name>] {#pgsql.version}

<br>
Retorna a versão do PostgreSQL.<br>
Valor de retorno: *String*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/b01a8d76-35ce2a14})

[comment]: # ({865f7648-3a4ac3ad})
##### pgsql.wal.stat[uri,<username>,<password>,<database name>] {#pgsql.wal.stat}

<br>
As estatísticas do WAL.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **uri** - o URI ou nome da sessão;<br>
-   **username, password** - as credenciais do PostgreSQL;<br>
-   **database name** - o nome do banco de dados (se omitido, o valor de [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) do postgresql.conf é usado).<br>

[comment]: # ({/865f7648-3a4ac3ad})

[comment]: # ({0b05f7ca-fb03aca5})
##### redis.config[connString,<password>,<pattern>] {#redis.config}

<br>
Obtém os parâmetros de configuração de uma instância Redis que correspondem ao padrão.<br>
Valor de retorno: *JSON* - se um padrão de estilo glob foi usado; valor único - se um padrão não contiver nenhum caractere curinga.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **password** - a senha do Redis;<br>
-   **pattern** - um padrão de estilo glob (*\** por padrão).

Comentário:

-   Aviso de segurança: `redis.config` executa o comando `CONFIG GET` do Redis e pode retornar parâmetros de configuração sensíveis (por exemplo, `requirepass`, `masterauth`, configurações relacionadas a TLS e outros segredos).
Usar o padrão padrão (`*`) ou padrões amplos pode expor esses segredos a qualquer pessoa com permissão para visualizar valores de item no Zabbix.

[comment]: # ({/0b05f7ca-fb03aca5})

[comment]: # ({2332f252-8c5408f6})
##### redis.info[connString,<password>,<section>] {#redis.info}

<br>
Obtém a saída do comando INFO.<br>
Valor de retorno: *JSON* - a saída é serializada como JSON.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **password** - a senha do Redis;<br>
-   **section** - a [seção](https://redis.io/commands/info) de informações (*default* por padrão).<br>

[comment]: # ({/2332f252-8c5408f6})

[comment]: # ({8a82f58e-7952fb43})
##### redis.ping[connString,<password>] {#redis.ping}

<br>
Testa se uma conexão está ativa ou não.<br>
Valor de retorno: *1* - a conexão está ativa; *0* - a conexão está quebrada (se houver qualquer erro apresentado, incluindo problemas de AUTH e configuração).

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **password** - a senha do Redis.<br>

[comment]: # ({/8a82f58e-7952fb43})

[comment]: # ({68b1ad5c-e6d86f50})
##### redis.slowlog.count[connString,<password>] {#redis.slowlog.count}

<br>
O número de entradas de log lento desde que o Redis foi iniciado.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **connString** - o URI ou nome da sessão;<br>
-   **password** - a senha do Redis.<br>

[comment]: # ({/68b1ad5c-e6d86f50})

[comment]: # ({4b7fbb87-74faa2be})
##### smart.attribute.discovery {#smart.attribute.discovery}

<br>
Retorna uma lista de atributos do dispositivo S.M.A.R.T.<br>
Valor de retorno: *objeto JSON*.

Comentários:

-   As seguintes macros e seus valores são retornados: {\#NAME}, {\#DISKTYPE}, {\#ID}, {\#ATTRNAME}, {\#THRESH};
-   Os tipos de unidade HDD, SSD e NVME são suportados.
As unidades podem estar sozinhas ou combinadas em um RAID.
{\#NAME} terá um complemento em caso de RAID, por exemplo: {"{\#NAME}": "/dev/sda cciss,2"}.

[comment]: # ({/4b7fbb87-74faa2be})

[comment]: # ({5c20bb46-c0ca5d9d})
##### smart.disk.discovery[<type>] {#smart.disk.discovery}

<br>
Retorna uma lista de dispositivos S.M.A.R.T.<br>
Valor de retorno: *objeto JSON*.

Parâmetro:

-   **type** - especifica um valor para verificar os discos.
Valores possíveis: *id*, *name* (padrão).
*id* não é suportado no Windows e retornará um erro se selecionado

Comentários:

-   As seguintes macros e seus valores são retornados: {\#NAME}, {\#DISKTYPE}, {\#MODEL}, {\#SN}, {\#PATH}, {\#ATTRIBUTES}, {\#RAIDTYPE};
-   Os tipos de unidade HDD, SSD e NVME são suportados.
Se uma unidade não pertencer a um RAID, o {\#RAIDTYPE} estará vazio.
{\#NAME} terá um complemento no caso de RAID, por exemplo: {"{\#NAME}": "/dev/sda cciss,2"}.

[comment]: # ({/5c20bb46-c0ca5d9d})

[comment]: # ({8efc1201-85fda450})
##### smart.disk.get[<path>,<raid type>] {#smart.disk.get}

<br>
Retorna todas as propriedades disponíveis dos dispositivos S.M.A.R.T.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **path** - o caminho do disco, a macro {\#PATH} pode ser usada como valor;<br>
-   **raid_type** - o tipo de RAID, a macro {\#RAID} pode ser usada como valor

Comentários:

-   Os tipos de unidade HDD, SSD e NVME são suportados.
As unidades podem ser isoladas ou combinadas em um RAID;<br>
-   Os dados incluem a versão do smartctl e argumentos de chamada, e campos adicionais:<br>*disk\_name* - contém o nome com os complementos necessários para a descoberta de RAID, por exemplo: {"disk\_name": "/dev/sda cciss,2"}<br>*disk\_type* - contém o tipo de disco HDD, SSD ou NVME, por exemplo: {"disk\_type": "ssd"};<br>
-   Se nenhum parâmetro for especificado, o item retornará informações sobre todos os discos.

[comment]: # ({/8efc1201-85fda450})

[comment]: # ({57eccce8-a2e1203a})
##### systemd.unit.get[unit name,<interface>] {#systemd.unit.get}

<br>
Retorna todas as propriedades de uma unidade systemd.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **unit name** - o nome da unidade (você pode querer usar a macro {\#UNIT.NAME} no protótipo de item para descobrir o nome);<br>
-   **interface** - o tipo de interface da unidade, valores possíveis: *Unit* (padrão), *Service*, *Socket*, *Device*, *Mount*, *Automount*, *Swap*, *Target*, *Path*.

Comentários:

-   Este item é suportado apenas na plataforma Linux;
-   LoadState, ActiveState e UnitFileState para a interface Unit são retornados como texto e inteiro: `"ActiveState":{"state":1,"text":"active"}`.

[comment]: # ({/57eccce8-a2e1203a})

[comment]: # ({4e7e754c-04d19e13})
##### systemd.unit.info[nome da unidade,<propriedade>,<interface>] {#systemd.unit.info}

<br>
Informação da unidade systemd.<br>
Valor de retorno: *String*.

Parâmetros:

-   **nome da unidade** - o nome da unidade (você pode querer usar a macro {\#UNIT.NAME} no protótipo de item para descobrir o nome);<br>
-   **propriedade** - propriedade da unidade (por exemplo, ActiveState (padrão), LoadState, Description);
-   **interface** - o tipo de interface da unidade (por exemplo, Unit (padrão), Socket, Service).

Comentários:

-   Este item é suportado apenas na plataforma Linux;
-   Este item permite recuperar uma propriedade específica de um tipo específico de interface, conforme descrito na [API dbus](https://www.freedesktop.org/wiki/Software/systemd/dbus/).

Exemplos:

```default
systemd.unit.info["{#UNIT.NAME}"] #coleta informações do estado ativo (active, reloading, inactive, failed, activating, deactivating) das unidades systemd descobertas
systemd.unit.info["{#UNIT.NAME}",LoadState] #coleta informações do estado de carregamento das unidades systemd descobertas
systemd.unit.info[mysqld.service,Id] #recupera o nome técnico do serviço (mysqld.service)
systemd.unit.info[mysqld.service,Description] #recupera a descrição do serviço (MySQL Server)
systemd.unit.info[mysqld.service,ActiveEnterTimestamp] #recupera a última vez que o serviço entrou no estado ativo (1562565036283903)
systemd.unit.info[dbus.socket,NConnections,Socket] #coleta o número de conexões desta unidade de socket
```

[comment]: # ({/4e7e754c-04d19e13})

[comment]: # ({7b51879a-28908462})
##### systemd.unit.discovery[<type>] {#systemd.unit.discovery}

<br>
Lista de unidades systemd e seus detalhes.
Usado para [descoberta de baixo nível](/manual/discovery/low_level_discovery/examples/systemd).<br>
Valor de retorno: *objeto JSON*.

Parâmetro:

-   **type** - valores possíveis: *all*, *automount*, *device*, *mount*, *path*, *service* (padrão), *socket*, *swap*, *target*.

Este item é suportado apenas na plataforma Linux.

[comment]: # ({/7b51879a-28908462})

[comment]: # ({b89cdd94-9a731445})
##### web.certificate.get[hostname,<port>,<address>] {#web.certificate.get}

<br>
Valida os certificados e retorna detalhes do certificado.<br>
Valor de retorno: *objeto JSON*.

Parâmetros:

-   **hostname** - pode ser IP ou DNS.<br>Pode conter o esquema da URL (*https* apenas), caminho (será ignorado) e porta.<br>Se uma porta for fornecida tanto no primeiro quanto no segundo parâmetro, seus valores devem coincidir.<br>Se o endereço (o 3º parâmetro) for especificado, o hostname será usado apenas para SNI e verificação do hostname;<br>
-   **port** - o número da porta (o padrão é 443 para HTTPS);<br>
-   **address** - pode ser IP ou DNS.
Se especificado, será usado para conexão, e o hostname (o 1º parâmetro) será usado para SNI e verificação do host.
Caso o 1º parâmetro seja um IP e o 3º parâmetro seja DNS, o 1º parâmetro será usado para conexão, e o 3º parâmetro será usado para SNI e verificação do host.

Comentários:

-   Este item se torna não suportado se o destino especificado na configuração do host não existir, estiver indisponível ou se o handshake TLS falhar com qualquer erro, exceto um certificado inválido;<br>
-   Atualmente, a extensão X.509 AIA (Authority Information Access), CRLs e OCSP (incluindo OCSP stapling) e Certificate Transparency não são suportados;
-   Campos de resposta JSON:
    -   *x509*: contém os detalhes do certificado X.509.
        -   *version*: a versão X.509 (por exemplo, ``3``).
        -   *serial_number*: o número de série do certificado.
        -   *signature_algorithm*: o algoritmo usado para assinar o certificado (por exemplo, ``SHA256-RSA``).
        -   *issuer*: o emissor do certificado.
        -   *not_before*: a data de início da validade do certificado.
        -   *not_after*: a data de expiração do certificado.
        -   *subject*: o sujeito do certificado.
        -   *public_key_algorithm*: o algoritmo usado para a chave pública (por exemplo, ``RSA``).
        -   *alternative_names*: nomes alternativos do sujeito (se presentes), caso contrário ``null``.
    -   result: contém o resultado da validação.
        -   *value*: o status da validação (veja os valores possíveis abaixo).
        -   *message*: mensagem detalhada da validação (por exemplo, ``"certificate verified successfully"``).
    -   *sha1_fingerprint*: a impressão digital SHA-1 do certificado.
    -   *sha256_fingerprint*: a impressão digital SHA-256 do certificado.
-   O campo ``$.result.value`` indica o resultado da validação do certificado.
Valores possíveis incluem:
    -   *valid* – o certificado é válido e confiável.
    -   *valid-but-self-signed* – o certificado é válido, mas autoassinado, ou seja, seu sujeito corresponde ao seu emissor.
    -   *invalid* – o certificado é inválido devido a um problema como expiração, hostname incorreto ou uma autoridade de assinatura desconhecida.

Exemplo:

```bash
web.certificate.get[example.com,443]
```

Resposta JSON:

```json
{
  "x509": {
    "version": 3,
    "serial_number": "0ad893bafa68b0b7fb7a404f06ecaf9a",
    "signature_algorithm": "ECDSA-SHA384",
    "issuer": "CN=DigiCert Global G3 TLS ECC SHA384 2020 CA1,O=DigiCert Inc,C=US",
    "not_before": {
      "value": "Jan 15 00:00:00 2025 GMT",
      "timestamp": 1736899200
    },
    "not_after": {
      "value": "Jan 15 23:59:59 2026 GMT",
      "timestamp": 1768521599
    },
    "subject": "CN=*.example.com,O=Internet Corporation for Assigned Names and Numbers,L=Los Angeles,ST=California,C=US",
    "public_key_algorithm": "ECDSA",
    "alternative_names": [
      "*.example.com",
      "example.com"
    ]
  },
  "result": {
    "value": "valid",
    "message": "certificate verified successfully"
  },
  "sha1_fingerprint": "310db7af4b2bc9040c8344701aca08d0c69381e3",
  "sha256_fingerprint": "455943cf819425761d1f950263ebf54755d8d684c25535943976f488bc79d23b"
}
```

[comment]: # ({/b89cdd94-9a731445})














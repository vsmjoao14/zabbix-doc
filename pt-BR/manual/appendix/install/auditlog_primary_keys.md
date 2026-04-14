[comment]: # ({c4cea8a3-5b27abf6})
# 4 Preparando a tabela auditlog para particionamento

[comment]: # ({/c4cea8a3-5b27abf6})

[comment]: # ({f697fbbd-9f4e8194})
#### Visão geral

Alguns bancos de dados (por exemplo, MySQL) exigem que a coluna de particionamento faça parte da restrição exclusiva da tabela.
Portanto, para particionar a tabela `auditlog` por tempo, a chave primária deve ser alterada de `auditid` para uma chave composta `auditid` + `clock`.

Esta seção fornece instruções para alterar a chave primária da tabela `auditlog`.

[comment]: # ({/f697fbbd-9f4e8194})

[comment]: # ({496f4662-399f6b3f})
::: noteimportant
As instruções fornecidas nesta página são destinadas a usuários avançados.
Observe que essas instruções podem precisar ser ajustadas para sua configuração específica.
Alterar a chave primária também pode ser incompatível com patches de atualização futuros, portanto, pode ser necessário lidar manualmente com futuras atualizações.
<br><br>
Alterar a chave primária pode ser uma operação que consome muitos recursos e leva muito tempo, dependendo do tamanho da tabela `auditlog`.
Recomenda-se parar o Zabbix server e alternar o Zabbix frontend para o [modo de manutenção](/manual/web_interface/maintenance_mode) durante o tempo da alteração.
No entanto, se absolutamente necessário, existe uma maneira de alterar a chave primária sem tempo de inatividade (veja abaixo).
:::

[comment]: # ({/496f4662-399f6b3f})

[comment]: # ({388a49dd-762f2fc8})
Particionar a tabela `auditlog` pode melhorar, por exemplo, a limpeza em instalações grandes.
Embora o [housekeeping](/manual/web_interface/frontend_sections/administration/housekeeping) do Zabbix atualmente não possa tirar proveito de tabelas particionadas (exceto para TimescaleDB), você pode desabilitar o housekeeping do Zabbix e excluir partições usando scripts.

Desde o Zabbix 7.0, a tabela `auditlog` para TimescaleDB foi convertida em uma hypertable, o que permite que o housekeeper exclua dados por chunks.
Para atualizar a tabela `auditlog` existente para uma hypertable, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/388a49dd-762f2fc8})

[comment]: # ({073b5bd5-271b9416})
#### MySQL

[comment]: # ({/073b5bd5-271b9416})

[comment]: # ({4c0f4fb7-e752da32})
##### Notas importantes sobre a reconstrução de índices

O MySQL reconstrói automaticamente os índices para a chave primária durante a operação `ALTER TABLE`.
No entanto, é altamente recomendável também reconstruir manualmente os índices com a instrução `OPTIMIZE TABLE` para garantir o desempenho ideal do banco de dados.

A reconstrução de índices pode exigir temporariamente tanto espaço em disco adicional quanto a própria tabela utiliza.
Para obter o tamanho atual dos dados e dos índices, você pode executar as seguintes instruções:

```sql
ANALYZE TABLE auditlog;
SHOW TABLE STATUS LIKE 'auditlog';
```

Se o espaço disponível em disco for uma preocupação, siga as instruções de [Alterando a chave primária sem tempo de inatividade](#altering-primary-key-without-downtime).
Outras opções também estão disponíveis:

-   Aumentar o parâmetro do MySQL [`sort_buffer_size`](https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html) pode ajudar a reduzir o uso de espaço em disco ao reconstruir índices manualmente.
    No entanto, modificar esta variável pode impactar o uso geral de memória do banco de dados.
-   Considere liberar espaço excluindo dados potencialmente desnecessários.
-   Considere diminuir o parâmetro *Período de armazenamento de dados* do [housekeeper](/manual/web_interface/frontend_sections/administration/housekeeping#overview) antes de executar o housekeeper.

[comment]: # ({/4c0f4fb7-e752da32})

[comment]: # ({e102e75a-e0cfde87})
##### Alterando a chave primária com downtime

1\. Remova a chave primária atual da tabela `auditlog` e adicione a nova chave primária.

```sql
ALTER TABLE auditlog DROP PRIMARY KEY, ADD PRIMARY KEY (auditid, clock);
```

2\. Reconstrua os índices (opcional, mas altamente recomendado, veja [Notas importantes sobre a reconstrução de índices](#important-notes-on-rebuilding-indexes)).

```sql
OPTIMIZE TABLE auditlog;
```

[comment]: # ({/e102e75a-e0cfde87})

[comment]: # ({0bc984a8-9fb9cdb0})
##### Alterando a chave primária sem tempo de inatividade

O método manual de alteração da chave primária é descrito aqui.
Como alternativa, você pode usar o [pt-online-schema-change](https://docs.percona.com/percona-toolkit/pt-online-schema-change.html) toolkit da Percona.
Esta ferramenta executa as seguintes ações automaticamente, além de minimizar o espaço utilizado para alterar a tabela `auditlog`.

1\. Crie uma nova tabela com a nova chave primária e crie os índices.

```sql
CREATE TABLE `auditlog_new` (
  `auditid`            varchar(25)                               NOT NULL,
  `userid`             bigint unsigned                           NULL,
  `username`           varchar(100)    DEFAULT ''                NOT NULL,
  `clock`              integer         DEFAULT '0'               NOT NULL,
  `ip`                 varchar(39)     DEFAULT ''                NOT NULL,
  `action`             integer         DEFAULT '0'               NOT NULL,
  `resourcetype`       integer         DEFAULT '0'               NOT NULL,
  `resourceid`         bigint unsigned                           NULL,
  `resource_cuid`      varchar(25)                               NULL,
  `resourcename`       varchar(255)    DEFAULT ''                NOT NULL,
  `recordsetid`        varchar(25)                               NOT NULL,
  `details`            longtext                                  NOT NULL,
  PRIMARY KEY (auditid,clock)
) ENGINE=InnoDB;
CREATE INDEX `auditlog_1` ON `auditlog_new` (`userid`,`clock`);
CREATE INDEX `auditlog_2` ON `auditlog_new` (`clock`);
CREATE INDEX `auditlog_3` ON `auditlog_new` (`resourcetype`,`resourceid`);
```

2\. Troque as tabelas.

```sql
RENAME TABLE auditlog TO auditlog_old, auditlog_new TO auditlog;
```

3\. Copie os dados da tabela antiga para a nova tabela.

```sql
INSERT INTO auditlog SELECT * FROM auditlog_old;
```

Isso pode ser feito em partes (várias instruções `INSERT INTO` com cláusulas `WHERE clock` conforme necessário) para evitar uso excessivo de recursos.

4\. Exclua a tabela antiga.

```sql
DROP TABLE auditlog_old;
```

[comment]: # ({/0bc984a8-9fb9cdb0})

[comment]: # ({dc8ac96e-381b1eee})
#### PostgreSQL

[comment]: # ({/dc8ac96e-381b1eee})

[comment]: # ({397137db-30f863e9})
##### Notas importantes sobre a reconstrução de índices

O PostgreSQL reconstrói automaticamente os índices para a chave primária durante a operação `ALTER TABLE`.
No entanto, é altamente recomendável também reconstruir manualmente os índices com a instrução `REINDEX TABLE CONCURRENTLY` para garantir o desempenho ideal do banco de dados.

A reconstrução de índices pode exigir temporariamente até três vezes o espaço em disco atualmente usado pelos índices.
Para obter o tamanho atual dos índices, você pode executar a seguinte consulta:

```sql
SELECT pg_size_pretty(pg_indexes_size('auditlog'));
```

Se o espaço em disco disponível for uma preocupação, siga as instruções de [Alterando a chave primária sem tempo de inatividade](#altering-primary-key-without-downtime-1).
Outras opções também estão disponíveis:

-   Aumentar o parâmetro do PostgreSQL [`maintenance_work_mem`](https://www.postgresql.org/docs/current/runtime-config-resource.html#GUC-MAINTENANCE-WORK-MEM) pode ajudar a reduzir o uso de espaço em disco ao reconstruir manualmente os índices.
    No entanto, modificar esta variável pode impactar o uso geral de memória do banco de dados.
-   Se você tiver outro disco ou tablespace com mais espaço disponível, pode considerar alterar o local de armazenamento temporário para a reconstrução do índice.
    Você pode definir o parâmetro do PostgreSQL [`temp_tablespaces`](https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-TEMP-TABLESPACES) para especificar um tablespace diferente para objetos temporários.
-   Considere liberar espaço excluindo dados potencialmente desnecessários.
-   Considere diminuir o parâmetro *Período de armazenamento de dados* [housekeeper](/manual/web_interface/frontend_sections/administration/housekeeping#overview) antes de executar o housekeeper.

[comment]: # ({/397137db-30f863e9})

[comment]: # ({b08f85b7-915b5f5f})
##### Alterando a chave primária com tempo de inatividade

1\. Remova a chave primária atual da tabela `auditlog` e adicione a nova chave primária.

```sql
ALTER TABLE auditlog DROP CONSTRAINT auditlog_pkey;
ALTER TABLE auditlog ADD PRIMARY KEY (auditid,clock);
```

2\. Reconstrua os índices (opcional, mas altamente recomendado, veja [Notas importantes sobre a reconstrução de índices](#important-notes-on-rebuilding-indexes-1)).

```sql
REINDEX TABLE CONCURRENTLY auditlog;
```

[comment]: # ({/b08f85b7-915b5f5f})

[comment]: # ({adcb7248-998c6861})
##### Alterando a chave primária sem tempo de inatividade

O método manual de alteração da chave primária é descrito aqui.
Como alternativa, a extensão `pg_repack` pode ser considerada para criar uma nova tabela, copiar os dados e trocar as tabelas.

1\. Crie uma nova tabela com a nova chave primária e crie os índices.

```sql
CREATE TABLE auditlog_new (
  auditid              varchar(25)                               NOT NULL,
  userid               bigint                                    NULL,
  username             varchar(100)    DEFAULT ''                NOT NULL,
  clock                integer         DEFAULT '0'               NOT NULL,
  ip                   varchar(39)     DEFAULT ''                NOT NULL,
  action               integer         DEFAULT '0'               NOT NULL,
  resourcetype         integer         DEFAULT '0'               NOT NULL,
  resourceid           bigint                                    NULL,
  resource_cuid        varchar(25)                               NULL,
  resourcename         varchar(255)    DEFAULT ''                NOT NULL,
  recordsetid          varchar(25)                               NOT NULL,
  details              text            DEFAULT ''                NOT NULL,
  PRIMARY KEY (auditid,clock)
);
CREATE INDEX auditlog_new_1 ON auditlog_new (userid,clock);
CREATE INDEX auditlog_new_2 ON auditlog_new (clock);
CREATE INDEX auditlog_new_3 ON auditlog_new (resourcetype,resourceid);
```

2\. Troque as tabelas.

```sql
ALTER TABLE auditlog RENAME TO auditlog_old;
ALTER TABLE auditlog_new RENAME TO auditlog;
```

3\. Copie os dados da tabela antiga para a nova tabela.

```sql
INSERT INTO auditlog SELECT * FROM auditlog_old;
```

Isso pode ser feito em partes (várias instruções `INSERT INTO` com cláusulas `WHERE clock` conforme necessário) para evitar uso excessivo de recursos.

4\. Exclua a tabela antiga.

```sql
DROP TABLE auditlog_old;
```

[comment]: # ({/adcb7248-998c6861})

[comment]: # ({2a8e17b6-2132d968})
#### Oracle

[comment]: # ({/2a8e17b6-2132d968})

[comment]: # ({6342e7f9-f5959ede})
##### Notas importantes sobre a reconstrução de índices

O Oracle reconstrói automaticamente os índices para a chave primária durante a operação `ALTER TABLE`.
No entanto, é altamente recomendável também reconstruir manualmente os índices com as instruções `ALTER INDEX <index> REBUILD PARALLEL` para garantir o desempenho ideal do banco de dados.

A reconstrução de índices pode exigir temporariamente um espaço significativo em disco.

Se o espaço disponível em disco for uma preocupação, siga as instruções em [Alterando a chave primária sem tempo de inatividade](#altering-primary-key-without-downtime-2).
Outras opções também estão disponíveis:

-   Aumentar o parâmetro Oracle [`SORT_AREA_SIZE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/SORT_AREA_SIZE.html) pode ajudar a reduzir o uso de espaço em disco ao reconstruir índices manualmente.
    No entanto, modificar essa variável impactará o uso geral de memória do banco de dados.
-   Você pode definir o grau de paralelismo usando a cláusula PARALLEL, por exemplo: `ALTER INDEX auditlog_1 REBUILD PARALLEL 4`
-   Considere liberar espaço excluindo dados potencialmente desnecessários.
-   Considere diminuir o parâmetro *Período de armazenamento de dados* [housekeeper](/manual/web_interface/frontend_sections/administration/housekeeping#overview) antes de executar o housekeeper.

[comment]: # ({/6342e7f9-f5959ede})

[comment]: # ({c4f768d3-221f8287})
##### Alterando a chave primária com downtime

1\. Recupere o nome da restrição.

```sql
SELECT CONSTRAINT_NAME FROM all_constraints WHERE TABLE_NAME = 'AUDITLOG' AND CONSTRAINT_TYPE = 'P';
```

2\. Remova a chave primária atual da tabela `auditlog` e adicione a nova chave primária.

```sql
ALTER TABLE auditlog DROP CONSTRAINT <constraint_name>;
ALTER TABLE auditlog ADD CONSTRAINT auditlog_pk PRIMARY KEY (auditid, clock);
```

3\. Reconstrua os índices (opcional, mas altamente recomendado, veja [Notas importantes sobre reconstrução de índices](#important-notes-on-rebuilding-indexes-2)).

3.1\. Obtenha os nomes dos índices.

```sql
SELECT index_name FROM user_indexes WHERE table_name='AUDITLOG';
```

3.2\. Reconstrua cada índice.

```sql
ALTER INDEX auditlog_pk REBUILD PARALLEL;
ALTER INDEX auditlog_1 REBUILD PARALLEL;
ALTER INDEX auditlog_2 REBUILD PARALLEL;
ALTER INDEX auditlog_3 REBUILD PARALLEL;
```

[comment]: # ({/c4f768d3-221f8287})

[comment]: # ({65243f1c-af258bb0})
##### Alterando a chave primária sem tempo de inatividade

1\. Crie uma nova tabela com a nova chave primária e crie índices.

```sql
CREATE TABLE auditlog_new (
  auditid              nvarchar2(25)                             ,
  userid               number(20)                                NULL,
  username             nvarchar2(100)  DEFAULT ''                ,
  clock                number(10)      DEFAULT '0'               NOT NULL,
  ip                   nvarchar2(39)   DEFAULT ''                ,
  action               number(10)      DEFAULT '0'               NOT NULL,
  resourcetype         number(10)      DEFAULT '0'               NOT NULL,
  resourceid           number(20)                                NULL,
  resource_cuid        nvarchar2(25)                             ,
  resourcename         nvarchar2(255)  DEFAULT ''                ,
  recordsetid          nvarchar2(25)                             ,
  details              nclob           DEFAULT ''                ,
  PRIMARY KEY (auditid,clock)
);
CREATE INDEX auditlog_new_1 ON auditlog_new (userid,clock);
CREATE INDEX auditlog_new_2 ON auditlog_new (clock);
CREATE INDEX auditlog_new_3 ON auditlog_new (resourcetype,resourceid);
```

2\. Troque as tabelas.

```sql
ALTER TABLE auditlog RENAME TO auditlog_old;
ALTER TABLE auditlog_new RENAME TO auditlog;
```

3\. Copie os dados da tabela antiga para a nova tabela.

```sql
INSERT INTO auditlog SELECT * FROM auditlog_old;
```

Isso pode ser feito em partes (várias instruções `INSERT INTO` com cláusulas `WHERE clock` conforme necessário) para evitar o uso excessivo de recursos.

4\. Exclua a tabela antiga.

```sql
DROP TABLE auditlog_old;
```

[comment]: # ({/65243f1c-af258bb0})

[comment]: # ({33200567-31083cb3})
#### Veja também

-   [Atualização do banco de dados para chaves primárias](/manual/appendix/install/db_primary_keys)

[comment]: # ({/33200567-31083cb3})

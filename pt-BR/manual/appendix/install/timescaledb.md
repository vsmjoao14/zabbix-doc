[comment]: # ({7ba28cfb-98c082ce})
# 6 Configuração do TimescaleDB

[comment]: # ({/7ba28cfb-98c082ce})

[comment]: # ({36fb6804-acb21280})
#### Visão geral

O Zabbix suporta o TimescaleDB, uma solução de banco de dados baseada em PostgreSQL que particiona automaticamente os dados em blocos baseados em tempo para oferecer melhor desempenho em larga escala.

::: notewarning
Atualmente, o TimescaleDB não é suportado pelo proxy Zabbix.
:::

As instruções nesta página podem ser usadas para os seguintes cenários:

-   Criar um banco de dados TimescaleDB ou migrar de tabelas PostgreSQL existentes para TimescaleDB (consulte [Configuração](#configuration)).
-   Atualizar um esquema de banco de dados TimescaleDB existente ao atualizar o Zabbix (consulte [Atualizando o esquema do TimescaleDB](#upgrading-timescaledb-schema)).

[comment]: # ({/36fb6804-acb21280})

[comment]: # ({369874fc-f731725c})
#### Configuração

**Pré-requisitos**: Extensão TimescaleDB de uma [versão suportada](/manual/installation/requirements#third-party-external-surrounding-software) instalada no servidor de banco de dados.
Para instruções de instalação, consulte a [documentação do TimescaleDB](https://docs.tigerdata.com/self-hosted/latest/install/).

::: notewarning
Antes de instalar o TimescaleDB, instale uma versão suportada do PostgreSQL a partir do repositório [oficial do PostgreSQL](https://www.postgresql.org/download/).
:::

Habilite a extensão TimescaleDB para o banco de dados específico executando:

```bash
echo "CREATE EXTENSION IF NOT EXISTS timescaledb CASCADE;" | sudo -u postgres psql zabbix
```

A execução deste comando requer privilégios de administrador do banco de dados.

::: noteclassic
Se você usar um schema de banco de dados diferente de 'public', será necessário adicionar uma cláusula SCHEMA ao comando acima.
Exemplo:<br>
`echo "CREATE EXTENSION IF NOT EXISTS timescaledb SCHEMA yourschema CASCADE;" | sudo -u postgres psql zabbix`
:::

Em seguida, execute o script `postgresql/timescaledb/schema.sql`.
Para novas instalações, o script deve ser executado após o banco de dados PostgreSQL regular ter sido criado com o schema/dados iniciais (consulte [criação do banco de dados](/manual/appendix/install/db_scripts)).

```bash
cat /usr/share/zabbix-sql-scripts/postgresql/timescaledb/schema.sql | sudo -u zabbix psql zabbix
```

::: noteimportant
Por favor, ignore as mensagens de aviso informando que as melhores práticas não estão sendo seguidas ao executar o script `schema.sql` em versões do TimescaleDB 2.9.0 ou superiores.
Independentemente deste aviso, a configuração será concluída com sucesso.
:::

A migração dos dados existentes de histórico, tendências e log de auditoria pode levar muito tempo.
O Zabbix server e o frontend devem estar desligados durante o período de migração.

O script `schema.sql` define os seguintes parâmetros de limpeza:

-   Substituir período de histórico do item
-   Substituir período de tendência do item

Para usar a limpeza particionada para histórico e tendências, ambas as opções devem ser ativadas.
Também é possível ativar a substituição individualmente, apenas para histórico ou apenas para tendências.

O script `postgresql/timescaledb/schema.sql` define dois parâmetros adicionais:

-   Habilitar compressão
-   Comprimir registros com mais de 7 dias

[comment]: # ({/369874fc-f731725c})

[comment]: # ({5c6ac2c3-60e46db2})
Para remover com sucesso os dados compactados pelo housekeeper, as opções *Substituir o período de histórico do item* e *Substituir o período de tendências do item* devem estar ativadas.
Se a substituição estiver desativada e as tabelas tiverem blocos compactados, o housekeeper não removerá os dados dessas tabelas e avisos sobre configuração incorreta serão exibidos nas seções [*Housekeeping*](/manual/web_interface/frontend_sections/administration/housekeeping) e [*Informações do sistema*](/manual/web_interface/frontend_sections/reports/status_of_zabbix).

[comment]: # ({/5c6ac2c3-60e46db2})

[comment]: # ({56721869-8c3a80a9})
Todos esses parâmetros podem ser alterados em *Administração* > [*Limpeza*](/manual/web_interface/frontend_sections/administration/housekeeping) após a instalação.

::: notetip
Você pode querer executar a ferramenta timescaledb-tune fornecida pelo TimescaleDB para otimizar os parâmetros de configuração do PostgreSQL em seu `postgresql.conf`.
:::

[comment]: # ({/56721869-8c3a80a9})

[comment]: # ({bfdcad2b-60c5c806})
##### Atualizando o schema do TimescaleDB

Ao atualizar o Zabbix para uma versão que contém novos hypertables do TimescaleDB, o Zabbix server não configura automaticamente esses hypertables (por exemplo, ao atualizar do Zabbix 6.4 para o 7.0.3, pois as versões 7.0.0 e 7.0.2 introduziram novos hypertables).

Para configurar novos hypertables do TimescaleDB, siga estas etapas:

1. Inicie o Zabbix server; isso atualizará o banco de dados existente.
2. Verifique no arquivo de log do server se a atualização do banco de dados foi concluída; quando concluída, pare o Zabbix server.
Observe que o server registra um aviso se tentar habilitar a compactação para uma tabela que não é um hypertable.
3. Execute o script `postgresql/timescaledb/schema.sql`; isso configura os novos hypertables do TimescaleDB.
Observe que, desde o Zabbix 7.0.0, a localização e o nome do script foram alterados de `postgresql/timescaledb.sql` para `postgresql/timescaledb/schema.sql`.

::: noteimportant
Ignore as mensagens de aviso informando que as melhores práticas não estão sendo seguidas ao executar o script `schema.sql` no TimescaleDB versão 2.9.0 ou superior.
Independentemente desse aviso, a configuração será concluída com sucesso.
:::

[comment]: # ({/bfdcad2b-60c5c806})

[comment]: # ({dc9d91b5-2012f0a6})
#### Compressão TimescaleDB

A compressão nativa do TimescaleDB é suportada para todas as tabelas do Zabbix que são hypertables do TimescaleDB.
Durante a atualização ou migração para o TimescaleDB, a compressão inicial das tabelas grandes pode levar muito tempo.

Observe que a compressão é suportada sob a licença Timescale Community "timescale" e não é suportada sob a licença Apache 2.0 "apache".
Se o Zabbix detectar que a compressão não é suportada, uma mensagem de aviso será registrada no log do Zabbix server e os usuários não poderão habilitar a compressão no frontend.

::: notetip
Recomenda-se que os usuários se familiarizem com a compressão na [documentação do TimescaleDB](https://docs.tigerdata.com/use-timescale/latest/compression/) antes de usar a compressão.
:::

Observe que existem certas limitações impostas pela compressão, especificamente:

-   Modificações em chunks comprimidos (inserções, exclusões, atualizações) não são permitidas
-   Alterações de esquema para tabelas comprimidas não são permitidas.

As configurações de compressão podem ser alteradas no bloco *Compressão de histórico, tendências e log de auditoria* em *Administração* > *Limpeza* na seção do frontend do Zabbix.

|Parâmetro|Padrão|Comentários|
|--|--|------|
|*Habilitar compressão*|Habilitado|Marcar ou desmarcar a caixa de seleção não ativa/desativa a compressão imediatamente. Como a compressão é tratada pelo Housekeeper, as alterações entrarão em vigor em até 2 vezes o número de horas definido em `HousekeepingFrequency` (definido em [zabbix\_server.conf](/manual/appendix/config/zabbix_server))<br><br>Após desabilitar a compressão, novos chunks que entrarem no período de compressão não serão comprimidos. No entanto, todos os dados previamente comprimidos permanecerão comprimidos. Para descomprimir chunks previamente comprimidos, siga as instruções na [documentação do TimescaleDB](https://docs.tigerdata.com/use-timescale/latest/compression/).<br><br>Ao atualizar de versões mais antigas do Zabbix com suporte ao TimescaleDB, a compressão não será habilitada por padrão.|
|*Comprimir registros mais antigos que*|7d|Este parâmetro não pode ser inferior a 7 dias.<br><br>Devido à imutabilidade dos chunks comprimidos, todos os dados atrasados (por exemplo, dados atrasados por um proxy) que sejam mais antigos que esse valor serão descartados.|

:::note
Para melhor desempenho na atualização de tendências, você pode querer reduzir o "chunk_time_interval" para as tabelas `trends` e `trends_uint` de 30 dias para 7 dias ou menos, dependendo de quantos items usam tendências.
O objetivo desta configuração é aderir às melhores práticas do TimescaleDB e garantir que o tamanho do chunk permaneça dentro dos recursos disponíveis do sistema.
:::

[comment]: # ({/dc9d91b5-2012f0a6})

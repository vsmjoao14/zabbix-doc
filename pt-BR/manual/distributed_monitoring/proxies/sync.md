[comment]: # ({9eea6187-e92d6298})
# 1 Sincronização da configuração de monitoramento

[comment]: # ({/9eea6187-e92d6298})

[comment]: # ({e92356a4-49859c37})
Esta página fornece detalhes da atualização da configuração do monitoramento do Zabbix Proxy, ou seja, como as mudanças realizadas no monitoramento do lado do Zabbix Server são sincronizadas com o Zabbix Proxy.

[comment]: # ({/e92356a4-49859c37})

[comment]: # ({bb4b4fe9-0a1602c8})
### Atualização incremental

A atualização da configuração do proxy é incremental. Durante uma sincronização de configuração, apenas as entidades modificadas são atualizadas (assim, se nenhuma entidade foi modificada, nada será enviado). Essa abordagem permite economizar recursos e definir um intervalo menor (quase instantâneo) para a atualização da configuração do proxy.

As alterações de configuração do proxy são rastreadas usando números de revisão. Apenas as entidades com revisões maiores que a revisão da configuração do proxy são incluídas nos dados de configuração enviados ao proxy.

As entidades para uma sincronização de configuração são as seguintes:

|Entidade|Detalhes|
|--|--------|
|*autoregistration tls data*|Todos os dados TLS de autorregistro.|
|*expressions*|Todas as expressões (expressões regulares, tabelas de expressões).|
|*global configuration*|Configuração global definida na tabela 'config'|
|*host*|Todas as propriedades, interfaces, inventário, items, pré-processamento de items, parâmetros de items, cenários web de um host.|
|*host macros*|Todas as macros definidas em um host e todos os IDs de template vinculados a ele.|
|*proxy discovery rule*|Regras de descoberta e verificações atribuídas a um proxy.|

Isso significa:

-   Se um item for alterado em um **host**, toda a configuração desse host será sincronizada.
-   Se uma **expressão regular** for alterada, todas as expressões regulares serão sincronizadas.

Uma exceção são as macros de host, que também são enviadas se qualquer coisa no host tiver sido alterada.

O comando `-R config_cache_reload` no proxy também iniciará uma atualização incremental.

Observe que uma sincronização completa da configuração ocorrerá ao iniciar/reiniciar um proxy, failover de HA, se o token de sessão tiver sido alterado ou se a atualização da configuração falhar no proxy, por exemplo, se a conexão for interrompida ao receber os dados de configuração.

[comment]: # ({/bb4b4fe9-0a1602c8})

[comment]: # ({7b2e0cba-7636f8f7})
### Parâmetros de Configuração:

O parâmetro **ProxyConfigFrequency** define com qual frequência o Zabbix Proxy deverá sincronizar com o Zabbix Server (por padrão, este valor está definido como 10 segundos).

Observe que ProxyConfigFrequency é:

- Parâmetro do Zabbix Server para os proxies passivos;
- Parâmetro do Zabbix Proxy para proxies ativos.

Em proxies ativos, **ProxyConfigFrequency** é um parâmetro novo, desde o Zabbix 6.4 e precisa ser utilizado no lugar do agora obsoleto **ConfigFrequency**.

::: noteimportantSe ambos os parâmetros ProxyConfigFrequency e ConfigFrequency forem utilizados, o proxy irá registrar um erro no log, e irá encerrar o processo.:::

[comment]: # ({/7b2e0cba-7636f8f7})

[comment]: # ({de7d29ed-0e2ceffb})
#### Cálculo das filas durante a manutenção

::: noteimportant
O proxy Zabbix não tem conhecimento dos períodos de manutenção; veja [Cálculo das filas durante a manutenção](/manual/maintenance#calculation-of-queues-during-maintenance) para detalhes.
:::

[comment]: # ({/de7d29ed-0e2ceffb})

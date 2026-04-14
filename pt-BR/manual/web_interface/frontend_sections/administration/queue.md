[comment]: # ({3a9305ad-b226bc20})
# 7 Fila

[comment]: # ({/3a9305ad-b226bc20})

[comment]: # ({c15ef92e-f936bb89})
#### Visão geral

Na seção *Administração → Fila*, são exibidos os items que estão aguardando para serem atualizados.

Idealmente, ao abrir esta seção, tudo deve estar "verde", o que significa que não há items na fila. Se todos os items forem atualizados sem atraso, não haverá nenhum aguardando. No entanto, devido à falta de desempenho do server, alguns items podem ser atrasados e as informações são exibidas nesta seção. Para mais detalhes, consulte a seção [Fila](/manual/config/items/queue).

::: noteclassic
O Zabbix proxy não tem conhecimento dos períodos de manutenção; consulte [Cálculo de filas durante a manutenção](/manual/maintenance#calculation-of-queues-during-maintenance) para obter detalhes.
:::

::: noteclassic
A fila está disponível apenas se o Zabbix server estiver em execução. Os items não são contabilizados na fila se a interface do item ficar indisponível devido a problemas de conexão ou se o agent não estiver funcionando corretamente.
:::

A seção *Administração → Fila* contém as seguintes páginas:

-   Visão geral da fila — exibe a fila por tipo de item;
-   Visão geral da fila por proxy — exibe a fila por proxy;
-   Detalhes da fila — exibe uma lista de items atrasados.

A lista de páginas disponíveis aparece ao pressionar *Fila* na seção de menu *Administração*. Também é possível alternar entre as páginas usando um menu suspenso de título no canto superior esquerdo.

|   |   |
|---|---|
|![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/queue_menu.png){width="300"}|![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/queue_selector.png)|
|Menu de terceiro nível.|Menu suspenso de título.|

[comment]: # ({/c15ef92e-f936bb89})

[comment]: # ({ccd11c9f-ccd11c9f})
##### Visão geral por tipo de item

Nesta tela é fácil localizar se o problema está relacionado a um ou
vários tipos de itens.

![](../../../../../assets/en/manual/web_interface/queue.png){width="600"}

Cada linha contém um tipo de item. Cada coluna mostra o número de espera
itens - aguardando 5-10 segundos/10-30 segundos/30-60 segundos/1-5
minutos/5-10 minutos ou mais de 10 minutos, respectivamente.

[comment]: # ({/ccd11c9f-ccd11c9f})

[comment]: # ({d13acc32-d13acc32})
##### Visão geral por proxy

Nesta tela é fácil localizar se o problema está relacionado a um dos
os proxies ou o servidor.

![](../../../../../assets/en/manual/web_interface/queue_proxy.png){width="600"}

Cada linha contém um proxy, com o servidor por último na lista. Cada
coluna mostra o número de itens em espera - aguardando 5-10
segundos/10-30 segundos/30-60 segundos/1-5 minutos/5-10 minutos ou mais de 10
minutos respectivamente.

[comment]: # ({/d13acc32-d13acc32})

[comment]: # ({eeb425e4-dcd90684})
##### Lista de items pendentes

Nesta tela, cada item pendente é listado.

![](../../../../../assets/en/manual/web_interface/queue_details.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Verificação agendada*|O horário em que a verificação estava programada é exibido.|
|*Atrasado por*|O tempo de atraso é exibido.|
|*Host*|O host do item é exibido.|
|*Nome*|O nome do item pendente é exibido.|
|*Proxy*|O nome do proxy é exibido, se o host for monitorado por proxy.|

[comment]: # ({/eeb425e4-dcd90684})

[comment]: # ({43937018-1eab4d89})
##### Possíveis mensagens de erro

Você pode se deparar com uma situação em que nenhum dado é exibido e a seguinte mensagem de erro aparece:

![](../../../../../assets/en/manual/web_interface/error_message_1.png){width="600"}

A mensagem de erro neste caso é a seguinte:

    Cannot display item queue. Permission denied

Isso acontece quando os parâmetros de configuração do PHP no arquivo *zabbix.conf.php* - `$ZBX_SERVER` ou ambos `$ZBX_SERVER` e `$ZBX_SERVER_PORT` - apontam para um servidor Zabbix existente que usa um banco de dados diferente.

[comment]: # ({/43937018-1eab4d89})

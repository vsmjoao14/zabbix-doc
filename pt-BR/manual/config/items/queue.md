[comment]: # ({b226bc20-c981b8ac})
# 9 Fila

[comment]: # ({/b226bc20-c981b8ac})

[comment]: # ({e13d8f83-bf7ec8ec})
#### Visão geral

A fila exibe os items que estão aguardando atualização. A fila é apenas uma representação **lógica** dos dados. Não existe uma fila IPC ou qualquer outro mecanismo de fila no Zabbix.

Items monitorados por proxies também são incluídos na fila - eles serão contados como em fila durante o período de atualização dos dados históricos do proxy.

Apenas items com tempos de atualização agendados são exibidos na fila. Isso significa que os seguintes tipos de items são excluídos da fila:

-   items ativos de log, logrt e event log do agent Zabbix
-   items SNMP trap
-   items trapper
-   items de monitoramento web
-   items dependentes

As estatísticas mostradas pela fila são um bom indicador do desempenho do Zabbix server.

A fila é recuperada diretamente do Zabbix server usando o protocolo JSON. A informação está disponível apenas se o Zabbix server estiver em execução.

:::noteimportant
Os items não são contados na fila se a interface do item se tornar indisponível devido a problemas de conexão ou ao agent não estar funcionando corretamente.
:::

[comment]: # ({/e13d8f83-bf7ec8ec})

[comment]: # ({078a9626-f73c67a5})
#### Lendo a fila

Para ler a fila, vá para *Administração > Fila > Visão geral da fila*.

![](../../../../assets/en/manual/config/items/queue.png){width="600"}

A imagem aqui está geralmente "ok", então podemos supor que o server está indo bem.

A fila mostra alguns items esperando até 30 segundos. Seria ótimo saber quais items são esses.

Para fazer isso, selecione *Detalhes da fila* no menu suspenso do título. Agora você pode ver uma lista desses items atrasados.

![](../../../../assets/en/manual/config/items/queue_details.png){width="600"}

Com esses detalhes fornecidos, pode ser possível descobrir por que esses items podem estar atrasados.

Com um ou dois items atrasados, talvez não haja motivo para alarme. Eles podem ser atualizados em um segundo. No entanto, se você vir vários items sendo atrasados por muito tempo, pode haver um problema mais sério.

**Veja também:** Alinhando fusos horários ao usar [intervalos de agendamento](/manual/config/items/item/custom_intervals#aligning-time-zones-for-proxies-and-agent).

![](../../../../assets/en/manual/config/items/queue_b.png){width="600"}

[comment]: # ({/078a9626-f73c67a5})

[comment]: # ({1e93992f-1e93992f})
#### Item da fila

Existe um item especial de uso interno ao Zabbix que responde pela chave
**zabbix\[queue,<from>,<to>\]** e pode ser utilizado para
monitorar a saúde da fila do Zabbix. Ele irá retornar a quantidade de
itens em atraso em um determinado tempo. Para maiores detalhes favor
consultar o manual de [itens
internos](/pt/manual/config/items/itemtypes/internal).

[comment]: # ({/1e93992f-1e93992f})

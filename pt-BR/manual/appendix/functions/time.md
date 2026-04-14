[comment]: # attributes: notoc

[comment]: # ({8b81da6a-493edd72})
# 3 Funções de data e hora

Todas as funções listadas aqui são suportadas em:

-   [Expressões de trigger](/manual/config/triggers/expression)
-   [Itens calculados](/manual/config/items/itemtypes/calculated)
-   [Macros de expressão](/manual/config/macros/expression_macros)

::: noteimportant
As funções de data e hora não podem ser usadas sozinhas na expressão; pelo menos uma função de [outro grupo](/manual/appendix/functions), referenciando o item do host, deve ser incluída na expressão (exceto a função [nodata()](/manual/appendix/functions/history#nodata)). Para informações detalhadas sobre como as funções de data e hora funcionam dentro das expressões, consulte [Tempo de cálculo](/manual/config/triggers#calculation-time).
:::

As funções são listadas sem informações adicionais. Clique na função para ver os detalhes completos.

|Função|Descrição|
|--|--------|
|[date](#date)|A data atual no formato AAAAMMDD.|
|[dayofmonth](#dayofmonth)|O dia do mês no intervalo de 1 a 31.|
|[dayofweek](#dayofweek)|O dia da semana no intervalo de 1 a 7.|
|[now](#now)|O número de segundos desde a Época (00:00:00 UTC, 1 de janeiro de 1970).|
|[time](#time)|A hora atual no formato HHMMSS.|

[comment]: # ({/8b81da6a-493edd72})

[comment]: # ({cc36f73e-fbd1f745})
### Detalhes da função

[comment]: # ({/cc36f73e-fbd1f745})

[comment]: # ({5bd32636-5fe053df})
##### date

A data atual no formato YYYYMMDD.

Exemplo:

    date()<20220101

[comment]: # ({/5bd32636-5fe053df})

[comment]: # ({b41d8b0d-9ba00e3f})
##### dayofmonth

O dia do mês no intervalo de 1 a 31.

Exemplo:

    dayofmonth()=1

[comment]: # ({/b41d8b0d-9ba00e3f})

[comment]: # ({6e794389-d60d267c})
##### dayofweek

O dia da semana no intervalo de 1 a 7 (Seg - 1, Dom - 7).

Exemplo (apenas dias da semana):

    dayofweek()<6

Exemplo (apenas fim de semana):

    dayofweek()>5

[comment]: # ({/6e794389-d60d267c})

[comment]: # ({d6c3ffb1-e049cb14})
##### now

O número de segundos desde a Época (00:00:00 UTC, 1 de janeiro de 1970).

Exemplo:

    now()<1640998800

[comment]: # ({/d6c3ffb1-e049cb14})

[comment]: # ({bd95c60c-6f5f853e})
##### time

A hora atual no formato HHMMSS.

Exemplo (apenas noturno, 00:00-06:00):

    time()<060000

[comment]: # ({/bd95c60c-6f5f853e})

[comment]: # ({ba59dd3a-30214ece})
Veja [todas as funções suportadas](/manual/appendix/functions).

[comment]: # ({/ba59dd3a-30214ece})

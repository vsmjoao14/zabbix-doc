[comment]: # attributes: notoc

[comment]: # ({e82d3ccb-a4f8cca1})
# 5 Funções de tendência

As funções de tendência, ao contrário das [funções de histórico](/manual/appendix/functions/history), usam dados de [tendência](/manual/config/items/history_and_trends#keeping-trends) para cálculos.

Tendências armazenam valores agregados por hora
As funções de tendência usam essas médias horárias e, portanto, são úteis para análise de longo prazo.

Os resultados das funções de tendência são armazenados em cache, portanto, várias chamadas para a mesma função com os mesmos parâmetros buscam informações no banco de dados apenas uma vez.
O cache da função de tendência é controlado pelo parâmetro [TrendFunctionCacheSize](/manual/appendix/config/zabbix_server#trendfunctioncachesize) do server.

Triggers que referenciam **apenas** funções de tendência são avaliados uma vez por menor período de tempo na expressão.
Por exemplo, um trigger como

```default
trendavg(/host/key,1d:now/d) > 1 or trendavg(/host/key2,1w:now/w) > 2
```

será avaliado uma vez por dia.
Se o trigger contiver funções de tendência e histórico (ou [data e hora](/manual/appendix/functions/time) e/ou [nodata()](/manual/appendix/functions/history#nodata)), ele será calculado de acordo com os [princípios usuais](/manual/config/triggers#calculation-time).

Todas as funções listadas aqui são suportadas em:

-   [Expressões de trigger](/manual/config/triggers/expression)
-   [Itens calculados](/manual/config/items/itemtypes/calculated)
-   [Macros de expressão](/manual/config/macros/expression_macros)

As funções são listadas sem informações adicionais.
Clique na função para ver os detalhes completos.

|Função|Descrição|
|--|--------|
|[baselinedev](#baselinedev)|Retorna o número de desvios (pelo algoritmo stddevpop) entre o último período de dados e os mesmos períodos de dados em temporadas anteriores.|
|[baselinewma](#baselinewma)|Calcula a linha de base pela média dos dados do mesmo intervalo de tempo em vários períodos de tempo iguais ('temporadas') usando o algoritmo de média móvel ponderada.|
|[trendavg](#trendavg)|A média dos valores de tendência dentro do período de tempo definido.|
|[trendcount](#trendcount)|O número de valores de histórico recuperados com sucesso usados para calcular o valor de tendência dentro do período de tempo definido.|
|[trendmax](#trendmax)|O máximo nos valores de tendência dentro do período de tempo definido.|
|[trendmin](#trendmin)|O mínimo nos valores de tendência dentro do período de tempo definido.|
|[trendstl](#trendstl)|Retorna a taxa de anomalias durante o período de detecção - um valor decimal entre 0 e 1 que é `((o número de valores de anomalia)/(número total de valores))`.|
|[trendsum](#trendsum)|A soma dos valores de tendência dentro do período de tempo definido.|

[comment]: # ({/e82d3ccb-a4f8cca1})

[comment]: # ({9b47c9ce-2a63633f})
##### Parâmetros comuns

-   `/host/key` é um parâmetro obrigatório comum
-   `período de tempo:deslocamento de tempo` é um segundo parâmetro comum, onde:
    -   **período de tempo** - o período de tempo (mínimo '1h'), definido como \<N>\<unidade de tempo> onde `N` - o número de unidades de tempo, `unidade de tempo` - h (hora), d (dia), w (semana), M (mês) ou y (ano).
    -   **deslocamento de tempo** - o [deslocamento do período de tempo](/manual/config/triggers/expression#time-shift) (veja exemplos de funções)

[comment]: # ({/9b47c9ce-2a63633f})

[comment]: # ({405ac9eb-bbe5ecf2})
### Detalhes da função

Algumas observações gerais sobre os parâmetros da função:

-   Os parâmetros da função são separados por vírgula
-   Parâmetros opcionais da função (ou partes do parâmetro) são indicados por `<` `>`
-   Parâmetros específicos da função são descritos com cada função
-   Os parâmetros `/host/key` e `período de tempo:deslocamento de tempo` nunca devem ser colocados entre aspas

[comment]: # ({/405ac9eb-bbe5ecf2})

[comment]: # ({e17e8d2f-f42e2c92})
##### baselinedev(/host/key,data period:time shift,season unit,num seasons) {#baselinedev}

Retorna o número de desvios (pelo algoritmo stddevpop) entre o último período de dados e os mesmos períodos de dados nas temporadas anteriores.<br>

Parâmetros:

-   Veja [parâmetros comuns](#common-parameters)<br>
-   **data period** - o período de coleta de dados dentro de uma temporada, definido como <N><unidade de tempo> onde:<br>`N` - o número de unidades de tempo<br>`unidade de tempo` - h (hora), d (dia), w (semana), M (mês) ou y (ano), deve ser igual ou menor que a temporada<br>
-   **season unit** - a unidade de calendário que define uma temporada (h, d, w, M, y); não pode ser menor que o período de dados<br>
-   **num seasons** - o número de temporadas a serem avaliadas

Exemplos:

```default
baselinedev(/host/key,1d:now/d,"M",6) #calcula o número de desvios padrão (população) entre o dia anterior e o mesmo dia nos 6 meses anteriores. Se a data não existir em um mês anterior, o último dia do mês será usado (31 de julho será analisado contra 31 de janeiro, 28 de fevereiro,... 30 de junho)
baselinedev(/host/key,1h:now/h,"d",10)  #calcula o número de desvios padrão da população entre a hora anterior e a mesma hora do dia nos 10 dias anteriores
```

[comment]: # ({/e17e8d2f-f42e2c92})

[comment]: # ({508adac0-447a9dac})
##### baselinewma(/host/key,data period:time shift,season unit,num seasons) {#baselinewma}

Calcula a linha de base pela média dos dados do mesmo período de tempo em vários períodos de tempo iguais ('seasons') usando o algoritmo de média móvel ponderada.<br>

Parâmetros:

-   Veja [parâmetros comuns](#common-parameters)<br>
-   **data period** - o período de coleta de dados dentro de uma season, definido como <N><time unit> onde:<br>`N` - o número de unidades de tempo<br>`time unit` - h (hora), d (dia), w (semana), M (mês) ou y (ano), deve ser igual ou menor que a season<br>Time shift - o deslocamento do período de tempo, define o final do período de coleta de dados em seasons (veja exemplos)<br>
-   **season unit** - a unidade de calendário que define uma season (h, d, w, M, y); não pode ser menor que o data period<br>
-   **num seasons** - o número de seasons a serem avaliadas

Exemplos:

```default
baselinewma(/host/key,1h:now/h,"d",3) #calculando a linha de base da mesma hora do dia nos últimos 3 dias completos terminando ontem. Se "now" é segunda-feira 13:30, os dados de 12:00-12:59 de sexta, sábado e domingo serão analisados
baselinewma(/host/key,2h:now/h,"d",3) #calculando a linha de base do mesmo período de duas horas nos últimos 3 dias completos terminando ontem. Se "now" é segunda-feira 13:30, os dados de 11:00-12:59 de sexta, sábado e domingo serão analisados
baselinewma(/host/key,1d:now/d,"M",4) #calculando a linha de base do mesmo dia do mês que 'ontem' nos 4 meses anteriores ao último mês completo. Se a data necessária não existir, o último dia do mês é considerado. Se hoje é 1º de setembro, os dados de 31 de julho, 30 de junho, 31 de maio e 30 de abril serão analisados.
```

[comment]: # ({/508adac0-447a9dac})

[comment]: # ({2e9dd145-50d2db8d})
##### trendavg(/host/key,time period:time shift) {#trendavg}

A média dos valores de tendência dentro do período de tempo definido.

Parâmetros:

-   Veja [parâmetros comuns](#common-parameters)

Exemplos:

```default
trendavg(/host/key,1h:now/h) #a média da hora anterior (por exemplo, 12:00-13:00)
trendavg(/host/key,1h:now/h-1h) #a média de duas horas atrás (11:00-12:00)
trendavg(/host/key,1h:now/h-2h) #a média de três horas atrás (10:00-11:00)
trendavg(/host/key,1M:now/M-1y) #a média do mês anterior há um ano
```

[comment]: # ({/2e9dd145-50d2db8d})

[comment]: # ({533dfdf1-d66e1f00})
##### trendcount(/host/key,time period:time shift) {#trendcount}

O número de valores de histórico recuperados com sucesso usados para calcular o valor de tendência dentro do período de tempo definido.

Parâmetros:

-   Veja [parâmetros comuns](#common-parameters)

Exemplos:

```default
trendcount(/host/key,1h:now/h) #a contagem de valores para a hora anterior (por exemplo, 12:00-13:00)
trendcount(/host/key,1h:now/h-1h) #a contagem de valores para duas horas atrás (11:00-12:00)
trendcount(/host/key,1h:now/h-2h) #a contagem de valores para três horas atrás (10:00-11:00)
trendcount(/host/key,1M:now/M-1y) #a contagem de valores para o mês anterior há um ano
```

[comment]: # ({/533dfdf1-d66e1f00})

[comment]: # ({f0a89e58-43665d11})
##### trendmax(/host/key,time period:time shift) {#trendmax}

O máximo nos valores de tendência dentro do período de tempo definido.

Parâmetros:

-   Veja [parâmetros comuns](#common-parameters)

Exemplos:

```default
trendmax(/host/key,1h:now/h) #o máximo para a hora anterior (por exemplo, 12:00-13:00)
trendmax(/host/key,1h:now/h) - trendmin(/host/key,1h:now/h) → calcula a diferença entre os valores máximo e mínimo (delta de tendência) para a hora anterior (12:00-13:00)
trendmax(/host/key,1h:now/h-1h) #o máximo para duas horas atrás (11:00-12:00)
trendmax(/host/key,1h:now/h-2h) #o máximo para três horas atrás (10:00-11:00)
trendmax(/host/key,1M:now/M-1y) #o máximo para o mês anterior há um ano
```

[comment]: # ({/f0a89e58-43665d11})

[comment]: # ({793872d7-3c0143a2})
##### trendmin(/host/key,time period:time shift) {#trendmin}

O mínimo nos valores de tendência dentro do período de tempo definido.

Parâmetros:

-   Veja [parâmetros comuns](#common-parameters)

Exemplos:

```default
trendmin(/host/key,1h:now/h) #o mínimo para a hora anterior (por exemplo, 12:00-13:00)
trendmax(/host/key,1h:now/h) - trendmin(/host/key,1h:now/h) → calcula a diferença entre os valores máximo e mínimo (delta de tendência) para a hora anterior (12:00-13:00)
trendmin(/host/key,1h:now/h-1h) #o mínimo para duas horas atrás (11:00-12:00)
trendmin(/host/key,1h:now/h-2h) #o mínimo para três horas atrás (10:00-11:00)
trendmin(/host/key,1M:now/M-1y) #o mínimo para o mês anterior há um ano
```

[comment]: # ({/793872d7-3c0143a2})

[comment]: # ({0ebc63ad-aba289ed})
##### trendstl(/host/key,eval period:time shift,detection period,season,<deviations>,<devalg>,<s window>) {#trendstl}

Retorna a taxa de anomalias durante o período de detecção - um valor decimal entre 0 e 1 que é `((o número de valores anômalos)/(número total de valores))`.

Parâmetros:

-   Veja [parâmetros comuns](#common-parameters)<br>
-   **eval period** - o período de tempo que deve ser decomposto (mínimo '1h'), definido como <N><unidade de tempo> onde<br>`N` - o número de unidades de tempo<br>`unidade de tempo` - h (hora), d (dia), w (semana), M (mês) ou y (ano)<br>
-   **detection period** - o período de tempo antes do final do eval period para o qual as anomalias são calculadas (mínimo '1h', não pode ser maior que eval period), definido como <N><unidade de tempo> onde<br>`N` - o número de unidades de tempo<br>`unidade de tempo` - h (hora), d (dia), w (semana)<br>
-   **season** - o menor período de tempo onde um padrão repetitivo ("sazonalidade") é esperado (mínimo '2h', não pode ser maior que eval period, o número de entradas no eval period deve ser maior que duas vezes a frequência resultante (season/h)), definido como <N><unidade de tempo> onde<br>`N` - o número de unidades de tempo<br>`unidade de tempo` - h (hora), d (dia), w (semana)
-   **deviations** - o número de desvios (calculado por devalg) para contar como anomalia (pode ser decimal), (deve ser maior ou igual a 1, padrão é 3)
-   **devalg** (deve ser entre aspas duplas) - o algoritmo de desvio, pode ser *stddevpop*, *stddevsamp* ou *mad* (padrão)
-   **s window** - o intervalo (em lags) da janela loess para extração sazonal (padrão é 10 * número de entradas no eval period + 1)

Exemplos:

```default
trendstl(/host/key,100h:now/h,10h,2h) #analisa as últimas 100 horas de dados de tendência, encontra a taxa de anomalia para as últimas 10 horas desse período, esperando a periodicidade de 2h, os valores da série residual do período de avaliação são considerados anomalias se atingirem o valor de 3 desvios do MAD dessa série residual
trendstl(/host/key,100h:now/h-10h,100h,2h,2.1,"mad") #analisa o período de 100 horas de dados de tendência, até 10 horas atrás, encontra a taxa de anomalia para todo esse período esperando a periodicidade de 2h, os valores da série residual do período de avaliação são considerados anomalias se atingirem o valor de 2,1 desvios do MAD dessa série residual
trendstl(/host/key,100d:now/d-1d,10d,1d,4,,10) #analisa 100 dias de dados de tendência até um dia atrás, encontra a taxa de anomalia para o período dos últimos 10d desse período, esperando a periodicidade de 1d, os valores da série residual do período de avaliação são considerados anomalias se atingirem o valor de 4 desvios do MAD dessa série residual, sobrescrevendo o intervalo padrão da janela loess para extração sazonal de "10 * número de entradas no eval period + 1" com o intervalo de 10 lags
trendstl(/host/key,1M:now/M-1y,1d,2h,,"stddevsamp") #analisa o mês anterior há um ano, encontra a taxa de anomalia do último dia desse período esperando a periodicidade de 2h, os valores da série residual do período de avaliação são considerados anomalias se atingirem o valor de 3 desvios do desvio padrão amostral dessa série residual
```

[comment]: # ({/0ebc63ad-aba289ed})

[comment]: # ({f897c466-1b9f4c40})
##### trendsum(/host/key,time period:time shift) {#trendsum}

A soma dos valores de tendência dentro do período de tempo definido.

Parâmetros:

-   Veja [parâmetros comuns](#common-parameters)

Exemplos:

```default
trendsum(/host/key,1h:now/h) #a soma para a hora anterior (por exemplo, 12:00-13:00)
trendsum(/host/key,1h:now/h-1h) #a soma para duas horas atrás (11:00-12:00)
trendsum(/host/key,1h:now/h-2h) #a soma para três horas atrás (10:00-11:00)
trendsum(/host/key,1M:now/M-1y) #a soma para o mês anterior há um ano
```

[comment]: # ({/f897c466-1b9f4c40})

[comment]: # ({ba59dd3a-9e520569})
Veja [todas as funções suportadas](/manual/appendix/functions).

[comment]: # ({/ba59dd3a-9e520569})


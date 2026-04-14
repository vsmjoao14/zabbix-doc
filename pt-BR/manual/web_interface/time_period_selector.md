[comment]: # ({c408353d-b282f075})
# 13 Seletor de período de tempo

[comment]: # ({/c408353d-b282f075})

[comment]: # ({5601c5c8-880861c5})
#### Visão geral

O seletor de *Período de tempo* permite selecionar períodos frequentemente necessários com um clique do mouse.
Ele pode ser expandido ou recolhido clicando na guia *Período de tempo* no canto superior direito.

![](../../../assets/en/manual/web_interface/time_period_selector.png){width="600"}

Opções como *Hoje*, *Esta semana*, etc., exibem todo o período, incluindo as horas/dias no futuro.
Opções como *Hoje até agora*, *Esta semana até agora*, etc., exibem apenas as horas já passadas.

Uma vez selecionado um período, ele pode ser movido para frente e para trás no tempo clicando nos botões de seta
![](../../../assets/en/manual/config/visualization/arrow_left.png) ![](../../../assets/en/manual/config/visualization/arrow_right.png).
O botão *Reduzir zoom* permite reduzir o zoom do período em 50% em cada direção.

::: noteclassic
Para [gráficos](/manual/config/visualization/graphs) (exceto aqueles com o [período de tempo](/manual/web_interface/frontend_sections/dashboards/widgets/graph/#time-period) *Personalizado*), selecionar o período de tempo exibido também é possível destacando uma área no gráfico com o botão esquerdo do mouse.
Assim que você soltar o botão esquerdo do mouse, o gráfico dará zoom na área destacada.
Reduzir o zoom também é possível clicando duas vezes no gráfico.
:::

Os campos *De/Até* exibem o período selecionado em sintaxe de tempo absoluto (no formato `Y-m-d H:i:s`) ou sintaxe de tempo relativo.
Um período de tempo relativo pode conter uma ou várias operações matemáticas (- ou +), por exemplo, `now-1d` ou `now-1d-2h+5m`.

As seguintes abreviações de tempo relativo são suportadas:

-   `now`
-   `s` (segundos)
-   `m` (minutos)
-   `h` (horas)
-   `d` (dias)
-   `w` (semanas)
-   `M` (meses)
-   `y` (anos)

A precisão é suportada no seletor de *Período de tempo* (por exemplo, `/M` em `now-1d/M`). Detalhes da precisão:

|Precisão|De|Até|
|--|----|----|
|`m`|Y-m-d H:m:00|Y-m-d H:m:59|
|`h`|Y-m-d H:00:00|Y-m-d H:59:59|
|`d`|Y-m-d 00:00:00|Y-m-d 23:59:59|
|`w`|Segunda-feira da semana 00:00:00|Domingo da semana 23:59:59|
|`M`|Primeiro dia do mês 00:00:00|Último dia do mês 23:59:59|
|`y`|1º de janeiro do ano 00:00:00|31 de dezembro do ano 23:59:59|

Também é possível selecionar um período de tempo usando o *Seletor de datas*.
Para abri-lo, clique no ícone de calendário ao lado dos campos *De/Até*.

![](../../../assets/en/manual/config/date_picker.png)

::: noteclassic
Dentro do seletor de datas, você pode navegar entre ano/mês/data usando `Tab`, `Shift+Tab` e as setas do teclado.
Pressionar `Enter` confirma a seleção.
:::

[comment]: # ({/5601c5c8-880861c5})

[comment]: # ({cade90a4-f6a303da})
#### Exemplos

|De|Para|Período selecionado|
|--|--|------|
|`now/d`|`now/d`|00:00 - 23:59 hoje|
|`now/d`|`now/d+1d`|00:00 hoje - 23:59 amanhã|
|`now/w`|`now/w`|Segunda-feira 00:00:00 - Domingo 23:59:59 desta semana|
|`now-1y/w`|`now-1y/w`|A semana de Segunda-feira 00:00:00 - Domingo 23:59:59 há um ano|

::: noteimportant
Usar "now/M+1M" para o parâmetro *Para* pode adicionar 31 dias, o que pode resultar no deslocamento da data em 1-3 dias, dependendo do número de dias no mês. Por exemplo, se usado em janeiro, o resultado pode ser 02 de março em vez de 28 de fevereiro, como esperado. Para evitar esse problema, use "now/M-3d+1M/M", que ajusta corretamente para o comprimento do mês. Da mesma forma, se configurar *De* para retroceder, use "now/M+3d-1M/M".
:::

[comment]: # ({/cade90a4-f6a303da})

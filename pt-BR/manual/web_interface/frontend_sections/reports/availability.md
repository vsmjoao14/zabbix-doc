[comment]: # ({d12677af-d12677af})
# 3 Relatório de disponibilidade

[comment]: # ({/d12677af-d12677af})

[comment]: # ({0f90316c-75fed46f})
#### Visão geral

Em *Relatórios > Relatório de disponibilidade* você pode ver qual proporção de tempo cada trigger esteve em estado de problema/ok.
A porcentagem de tempo para cada estado é exibida.

Assim, é fácil determinar a situação de disponibilidade de vários elementos em seu sistema.

![](../../../../../assets/en/manual/web_interface/availability_host.png){width="600"}

No menu suspenso no canto superior direito, você pode escolher o modo de seleção - se deseja exibir triggers por hosts ou por triggers pertencentes a um template.

![](../../../../../assets/en/manual/web_interface/availability_trigger.png){width="600"}

O nome do trigger é um link para os eventos mais recentes desse trigger.

[comment]: # ({/0f90316c-75fed46f})

[comment]: # ({2b00024e-f7f02710})
#### Usando o filtro

O filtro pode ajudar a reduzir o número de hosts e/ou triggers exibidos.
Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O filtro está localizado abaixo do nome da seção *Relatório de disponibilidade*.
Ele pode ser aberto e recolhido clicando na guia *Filtro* à direita.

[comment]: # ({/2b00024e-f7f02710})

[comment]: # ({fdc35d8a-51ddfece})
##### Filtrando por template de trigger

No modo *Por template de trigger*, os resultados podem ser filtrados por um ou vários parâmetros listados abaixo.

|Parâmetro|Descrição|
|--|--------|
|*Grupo de template*|Filtra hosts por triggers que são herdados de templates pertencentes ao grupo de template selecionado.|
|*Template*|Filtra hosts por triggers que são herdados do template selecionado, incluindo templates aninhados.<br>Se um template aninhado tiver seus próprios triggers, esses triggers não serão exibidos.|
|*Trigger de template*|Filtra hosts pelo trigger selecionado. Outros triggers dos hosts filtrados não serão exibidos.|
|*Grupo de hosts*|Filtra hosts pertencentes ao grupo de hosts selecionado.|

[comment]: # ({/fdc35d8a-51ddfece})

[comment]: # ({bde4a867-22214967})
##### Filtrando por host

No modo *Por host*, os resultados podem ser filtrados por host ou por grupo de hosts.
Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.

[comment]: # ({/bde4a867-22214967})

[comment]: # ({cb773211-0533be8a})
#### Seletor de período de tempo

O [seletor de *Período de tempo*](/manual/web_interface/time_period_selector) permite selecionar períodos frequentemente necessários com um clique do mouse.
O seletor de *Período de tempo* pode ser expandido e recolhido clicando na guia *Período de tempo* ao lado do filtro.

Clicar em *Mostrar* na coluna Gráfico exibe um gráfico de barras onde as informações de disponibilidade são exibidas no formato de barras, cada barra representando uma semana passada do ano atual.

![](../../../../../assets/en/manual/web_interface/availability_bar.png){width="600"}

A parte verde de uma barra representa o tempo OK e a vermelha o tempo de problema.

[comment]: # ({/cb773211-0533be8a})

[comment]: # ({18cd7ff8-effect})
#### Efeito dos períodos de manutenção

A [manutenção](/manual/maintenance) não exclui automaticamente o tempo do relatório de disponibilidade.
Somente a manutenção [configurada](/manual/maintenance#configuration) como *Sem coleta de dados* interrompe a coleta (portanto, nenhum problema é gerado) e, portanto, deixa a porcentagem de disponibilidade inalterada para os triggers afetados.

[comment]: # ({/18cd7ff8-effect})

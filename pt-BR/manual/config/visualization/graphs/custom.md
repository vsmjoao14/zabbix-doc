[comment]: # ({11452be8-11452be8})
# 2 Gráficos personalizados

[comment]: # ({/11452be8-11452be8})

[comment]: # ({c1b0bb92-12dcf0a4})
#### Visão geral

Gráficos personalizados, como o nome sugere, oferecem capacidades de personalização.

Enquanto gráficos simples são bons para visualizar dados de um único item, eles não oferecem capacidades de configuração.

Assim, se você quiser alterar o estilo do gráfico ou a forma como as linhas são exibidas ou comparar vários items, por exemplo, tráfego de entrada e saída em um único gráfico, você precisa de um gráfico personalizado.

Gráficos personalizados são configurados manualmente.

Eles podem ser criados para um host ou vários hosts ou para um único template.

[comment]: # ({/c1b0bb92-12dcf0a4})

[comment]: # ({c770dcb8-96c61306})
#### Configurando gráficos personalizados

Para criar um gráfico personalizado, faça o seguinte:

-   Vá para *Coleta de dados > Hosts (ou Templates)*
-   Clique em *Gráficos* na linha ao lado do host ou template desejado
-   Na tela de Gráficos, clique em *Criar gráfico*
-   Edite os atributos do gráfico

![](../../../../../assets/en/manual/config/visualization/graph2.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Atributos do gráfico:

|Parâmetro|<|Descrição|
|-|----------|----------------------------------------|
|*Nome*|<|Nome único do gráfico.<br>Expressões [macros](/manual/appendix/macros/supported_by_location) são suportadas neste campo, mas apenas com as funções `avg`, `last`, `min` e `max`, com o tempo como parâmetro (por exemplo, `{?avg(/host/key,1h)}`).<br>As macros {HOST.HOST<1-9>} são suportadas para uso dentro desta macro, referenciando o primeiro, segundo, terceiro, etc. host no gráfico, por exemplo `{?avg(/{HOST.HOST2}/key,1h)}`. Observe que referenciar o primeiro host com esta macro é redundante, pois o primeiro host pode ser referenciado implicitamente, por exemplo `{?avg(//key,1h)}`.|
|*Largura*|<|Largura do gráfico em pixels (apenas para visualização e gráficos de pizza/explodidos).|
|*Altura*|<|Altura do gráfico em pixels.|
|*Tipo de gráfico*|<|Tipo de gráfico:<br>**Normal** - gráfico normal, valores exibidos como linhas<br>**Empilhado** - gráfico empilhado, áreas preenchidas exibidas<br>**Pizza** - gráfico de pizza<br>**Explodido** - gráfico de pizza "explodido", porções exibidas como "recortadas" da pizza|
|*Mostrar legenda*|<|Marcar esta caixa exibirá a legenda do gráfico.|
|*Mostrar horário de trabalho*|<|Se selecionado, as horas não trabalhadas serão mostradas com um fundo cinza. Este parâmetro não está disponível para gráficos de pizza e pizza explodida.|
|*Mostrar triggers*|<|Se selecionado, [triggers simples](/manual/web_interface/frontend_sections/dashboards/widgets/graph#displaying-options) serão exibidos como linhas com traços pretos sobre a cor de severidade do trigger. Este parâmetro não está disponível para gráficos de pizza e pizza explodida.|
|*Linha percentil (esquerda)*|<|Exibe o percentil para o eixo Y esquerdo. Se, por exemplo, o percentil de 95% for definido, a linha do percentil estará no nível onde 95 por cento dos valores ficam abaixo. Exibido como uma linha verde brilhante. Disponível apenas para gráficos normais.|
|*Linha percentil (direita)*|<|Exibe o percentil para o eixo Y direito. Se, por exemplo, o percentil de 95% for definido, a linha do percentil estará no nível onde 95 por cento dos valores ficam abaixo. Exibido como uma linha vermelha brilhante. Disponível apenas para gráficos normais.|
|*Valor MÍN do eixo Y*|<|Valor mínimo do eixo Y:<br>**Calculado** - o valor mínimo do eixo Y será calculado automaticamente.<br>**Fixo** - valor mínimo fixo para o eixo Y.<br>**Item** - o último valor do item selecionado será o valor mínimo.<br><br> Este parâmetro não está disponível para gráficos de pizza e pizza explodida.|
|*Valor MÁX do eixo Y*|<|Valor máximo do eixo Y:<br>**Calculado** - o valor máximo do eixo Y será calculado automaticamente.<br>**Fixo** - valor máximo fixo para o eixo Y.<br>**Item** - o último valor do item selecionado será o valor máximo<br><br> Este parâmetro não está disponível para gráficos de pizza e pizza explodida.|
|*Visualização 3D*|<|Habilita o estilo 3D. Apenas para gráficos de pizza e pizza explodida.|
|*Itens*|<|Itens, cujos dados serão exibidos neste gráfico. Clique em *Adicionar* para selecionar os itens. Você também pode selecionar várias opções de exibição (função, estilo de desenho, exibição do eixo esquerdo/direito, cor).|
|<|*Ordem de classificação (0→100)*|Ordem de desenho. 0 será processado primeiro. Pode ser usado para desenhar linhas ou regiões atrás (ou na frente) de outra.<br>Você pode arrastar e soltar os itens usando o ícone no início de uma linha para definir a ordem de classificação ou qual item é exibido na frente do outro.|
|^|*Nome*|O nome do item selecionado é exibido como um link. Clicar no link abre a lista de outros itens disponíveis.|
|^|*Tipo*|Tipo (disponível apenas para gráficos de pizza e pizza explodida):<br>**Simples** - o valor do item é representado proporcionalmente na pizza<br>**Soma do gráfico** - o valor do item representa toda a pizza<br>Observe que a coloração do item "soma do gráfico" só será visível na medida em que não for ocupada por itens "proporcionais".|
|^|*Função*|Selecione quais valores serão exibidos quando mais de um valor existir por pixel vertical do gráfico para um item:<br>**all** - exibe todos os valores possíveis (mínimo, máximo, média) no gráfico. Observe que, para períodos mais curtos, esta configuração não tem efeito; apenas para períodos mais longos, quando a congestão de dados em um pixel vertical do gráfico aumenta, 'all' começa a exibir valores mínimos, máximos e médios. Esta função está disponível apenas para o tipo de gráfico *Normal*. Veja também: Gerando gráficos [a partir de histórico/tendências](/manual/config/visualization/graphs/simple#generating_from_historytrends).<br>**avg** - exibe os valores médios<br>**last** - exibe os valores mais recentes. Esta função está disponível apenas se *Pizza/Pizza explodida* for selecionado como tipo de gráfico.<br>**max** - exibe os valores máximos<br>**min** - exibe os valores mínimos|
|^|*Estilo de desenho*|Selecione o estilo de desenho (disponível apenas para gráficos normais; para gráficos empilhados, a região preenchida é sempre usada) a ser aplicado aos dados do item - *Linha*, *Linha em negrito*, *Região preenchida*, *Ponto*, *Linha tracejada*, *Linha gradiente*.|
|^|*Lado do eixo Y*|Selecione o lado do eixo Y para mostrar os dados do item - *Esquerda*, *Direita*.|
|^|*Cor*|Selecione a cor a ser aplicada aos dados do item.|

[comment]: # ({/c770dcb8-96c61306})

[comment]: # ({20d0972f-f02a35a5})
##### Pré-visualização do gráfico

Na aba *Pré-visualização*, uma pré-visualização do gráfico é exibida para que você possa ver imediatamente o que está criando.

![](../../../../../assets/en/manual/config/visualization/graph_preview.png){width="600"}

Observe que a pré-visualização não mostrará nenhum dado para items de template.

![](../../../../../assets/en/manual/config/visualization/graph_preview2.png){width="600"}

Neste exemplo, preste atenção à linha tracejada em negrito exibindo o nível do trigger e as informações do trigger exibidas na legenda.

::: noteclassic
Não mais do que 3 linhas de trigger podem ser exibidas.
Se houver mais triggers, os triggers com menor severidade terão prioridade para exibição.<br><br>
Se a altura do gráfico for definida como menor que 120 pixels, nenhum trigger será exibido na legenda.
:::

[comment]: # ({/20d0972f-f02a35a5})

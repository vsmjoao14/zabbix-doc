[comment]: # ({bc08db7b-bc08db7b})
# 4 Agregação em gráficos

[comment]: # ({/bc08db7b-bc08db7b})

[comment]: # ({b9ce368d-25d02334})
#### Visão geral

Funções de agregação, disponíveis nos widgets de gráfico e gráfico de pizza do dashboard, permitem exibir um valor agregado para o intervalo escolhido (5 minutos, uma hora, um dia), em vez de todos os valores.

Esta seção fornece mais detalhes sobre as opções de agregação no widget de gráfico.

As opções de agregação são as seguintes:

-   min
-   max
-   avg
-   count
-   sum
-   first (primeiro valor exibido)
-   last (último valor exibido)

O uso mais interessante da agregação de dados é a possibilidade de criar belas comparações lado a lado de dados para algum período:

![](../../../../../assets/en/manual/config/visualization/aggregate_graph.png){width="600"}

Ao passar o mouse sobre um ponto no tempo no gráfico, a data e a hora são exibidas, além dos items e seus valores agregados.
Os items são exibidos entre parênteses, prefixados pela função de agregação utilizada.
Se o widget de gráfico tiver um [*Rótulo do conjunto de dados*](/manual/web_interface/frontend_sections/dashboards/widgets/graph#data-set) configurado,
o rótulo é exibido entre parênteses, prefixado pela função de agregação utilizada.
Observe que esta é a data e hora do ponto no gráfico, não dos valores reais.

[comment]: # ({/b9ce368d-25d02334})

[comment]: # ({a69c9204-546c178d})
#### Configuração

As opções de agregação estão disponíveis nas configurações do conjunto de dados ao configurar um [widget de gráfico](/manual/web_interface/frontend_sections/dashboards/widgets/graph).

![](../../../../../assets/pt/manual/config/visualization/aggregate_graph_options.png)

Você pode escolher a função de agregação e o intervalo de tempo. Como o conjunto de dados pode conter vários items, há também outra opção que permite mostrar os dados agregados para cada item separadamente ou para todos os items do conjunto de dados como um único valor agregado.

[comment]: # ({/a69c9204-546c178d})

[comment]: # ({253ad144-253ad144})
#### Casos de uso

[comment]: # ({/253ad144-253ad144})

[comment]: # ({f8ca6b5b-f8ca6b5b})
##### Contagem média de solicitações para o servidor Nginx

Veja a contagem média de solicitações por segundo por dia para o servidor Nginx:

- adicione o item de contagem de solicitações por segundo ao conjunto de dados
- selecione a função agregada `avg` e especifique o intervalo `1d`
- é exibido um gráfico de barras, onde cada barra representa a média
    número de solicitações por segundo por dia

[comment]: # ({/f8ca6b5b-f8ca6b5b})

[comment]: # ({66374166-66374166})
##### Espaço mínimo semanal em disco entre clusters

Visualize o menor espaço em disco entre os clusters ao longo de uma semana.

- adicione ao conjunto de dados: hosts `cluster*`, chave "Free disk space on
    /dados"
- selecione a função agregada `min` e especifique o intervalo `1w`
- é exibido um gráfico de barras, onde cada barra representa o disco mínimo
    espaço por semana para cada volume /data do cluster

[comment]: # ({/66374166-66374166})

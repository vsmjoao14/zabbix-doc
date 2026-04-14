[comment]: # ({0808b0e0-0808b0e0})
# 1 Gráficos

[comment]: # ({/0808b0e0-0808b0e0})

[comment]: # ({4bfb3c99-f1736522})
#### Visão geral

Os gráficos do host podem ser acessados em *Monitoramento → Hosts* clicando em
Gráficos para o respectivo host.

Qualquer [gráfico personalizado](/manual/config/visualization/graphs/custom) que tenha
sido configurado para o host pode ser exibido, assim como qualquer [gráfico simples](/manual/config/visualization/graphs/simple).

![](../../../../../../assets/en/manual/web_interface/graphs.png){width="600"}

Os gráficos são classificados por:

-   nome do gráfico (gráficos personalizados)
-   nome do item (gráficos simples)

Os gráficos de hosts desabilitados também são acessíveis.

[comment]: # ({/4bfb3c99-f1736522})

[comment]: # ({336bb132-1c009200})
##### Seletor de período de tempo

Observe o seletor de período de tempo acima do gráfico.
Ele permite selecionar períodos frequentemente necessários com um clique do mouse.

Veja também: [*Seletor de período de tempo*](/manual/web_interface/time_period_selector)

[comment]: # ({/336bb132-1c009200})

[comment]: # ({74270ff3-1d7a6bb0})
##### Usando o filtro

Para visualizar um gráfico específico, selecione-o no filtro. O filtro permite
especificar o host, o nome do gráfico e a opção *Mostrar* (todos/gráficos do host/gráficos simples).

![](../../../../../../assets/en/manual/web_interface/graph_filter.png){width="600"}

Se nenhum host for selecionado no filtro, nenhum gráfico será exibido.

[comment]: # ({/74270ff3-1d7a6bb0})

[comment]: # ({79d46e7f-29352749})
##### Usando subfiltro

O subfiltro permite modificar ainda mais o filtro a partir do filtro principal.

Ele contém links clicáveis para acesso rápido a gráficos relacionados. Os gráficos são relacionados por uma entidade comum - nome ou valor da tag. Quando um nome/valor de tag é clicado, ele é destacado com um fundo cinza, e os gráficos são imediatamente filtrados (não é necessário clicar em *Aplicar* no filtro principal).
Clicar em outro nome/valor de tag o adiciona aos resultados filtrados.
Clicar novamente no nome/valor da tag remove o filtro.

Os subfiltros são gerados com base nos dados filtrados, que são limitados a 1000 registros. Se você quiser ver mais registros no subfiltro, é necessário aumentar o valor do parâmetro *Limite para resultados de pesquisa e filtro* (em *Administração* -> *Geral* -> *[GUI](/manual/web_interface/frontend_sections/administration/general#gui)*).

Ao contrário do filtro principal, o subfiltro é atualizado junto com cada solicitação de atualização da tabela
para sempre obter informações atualizadas das opções de filtragem disponíveis e seus números de contagem.

O número de entidades exibidas é limitado a 100 horizontalmente. Se houver mais,
um ícone de reticências é exibido no final; ele não é clicável. Listas verticais
(como tags com seus valores) são limitadas a 20 entradas. Se houver mais,
um ícone de reticências é exibido; ele não é clicável.

Um número ao lado de cada entidade clicável indica o número de gráficos que ela possui nos
resultados do filtro principal.

Assim que uma entidade é selecionada, os números com outras entidades disponíveis são exibidos
com um sinal de mais indicando quantos gráficos podem ser adicionados à seleção atual.

[comment]: # ({/79d46e7f-29352749})

[comment]: # ({84099469-1e6dcc6e})
##### Botões

Os botões do modo de visualização, comuns a todas as seções, estão descritos na página
[Monitoramento](/manual/web_interface/frontend_sections/monitoring#view_mode_buttons).

[comment]: # ({/84099469-1e6dcc6e})

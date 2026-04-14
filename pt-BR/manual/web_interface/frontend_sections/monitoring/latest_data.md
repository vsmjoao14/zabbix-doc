[comment]: # ({72c0722e-1c52788a})
# 3 Últimos dados

[comment]: # ({/72c0722e-1c52788a})

[comment]: # ({d5bede46-a86c547b})
#### Visão geral

A seção *Monitoramento* → *Últimos dados* exibe os valores mais recentes coletados pelos items.

Esta seção contém os seguintes elementos:

-   [Filtro](#using-filter)
-   [Subfiltro](#using-subfilter)
-   Lista de items

::: noteclassic
O subfiltro e a lista de items são exibidos apenas se o filtro estiver definido e houver resultados para exibir.
:::

![](../../../../../assets/en/manual/web_interface/latest_data.png){width="600"}

|Coluna|Descrição|
|--|--------|
|*Host*|Nome do host ao qual o item pertence.<br>Clicar no nome exibe o [menu de contexto do host](/manual/web_interface/menu/host_menu).<br>Se um host estiver em manutenção, um ícone de chave inglesa laranja ![](../../../../../assets/en/manual/web_interface/frontend_sections/configuration/maintenance_wrench_icon.png) será exibido após o nome do host.<br>Se um host estiver desabilitado, o nome do host será exibido em vermelho. Observe que os dados de hosts desabilitados (incluindo gráficos e listas de valores de items) são acessíveis na seção *Últimos dados*.
|*Nome*|Nome do item.<br>Clicar no nome exibe o [menu do item](/manual/web_interface/menu/item_menu).<br>Um ícone de ponto de interrogação ![](../../../../../assets/en/manual/web_interface/item_description_icon.png) é exibido ao lado do nome do item para todos os items que possuem uma descrição. Passe o mouse sobre o ícone para exibir uma dica de ferramenta com a descrição do item.|
|*Última verificação*|Tempo desde a última verificação do item.|
|*Último valor*|Valor mais recente do item.<br>Os valores são exibidos com conversão de unidade e mapeamento de valor aplicados. Passe o mouse sobre o valor para exibir os dados brutos (truncados em 8192 caracteres).<br>Valores binários são exibidos como um marcador (*valor binário*) em vez do valor real.<br>Por padrão, apenas os valores recebidos nas últimas 24 horas são exibidos. Esse limite melhora o tempo de carregamento inicial para grandes páginas de últimos dados; para estendê-lo, atualize o valor do parâmetro *Período máximo de exibição do histórico* em *Administração* → *Geral* → [*GUI*](/manual/web_interface/frontend_sections/administration/general#gui).|
|*Alteração*|Diferença entre o valor anterior e o valor mais recente.<br>Para items com uma frequência de atualização de 1 dia ou mais, o valor da alteração nunca será exibido (com a configuração padrão). Nesse caso, o último valor não será exibido se tiver sido recebido há mais de 24 horas.|
|*Tags*|Tags associadas ao item.<br>As tags na lista de items são clicáveis. Clicar em uma tag a habilita no [subfiltro](#using-subfilter), fazendo com que a lista de items exiba apenas os items que contêm essa tag (e quaisquer outras tags previamente selecionadas no subfiltro). Observe que, uma vez que os items tenham sido filtrados dessa forma, as tags na lista de items não são mais clicáveis. Outras modificações baseadas em tags (por exemplo, para remover tags ou especificar outros filtros) devem ser feitas no subfiltro.|
|*Gráfico/Histórico*|Link para [gráfico simples/histórico](#graphs-and-history) dos valores do item.|
|*Info*|Informações adicionais sobre o item.<br>Se um item tiver erros (por exemplo, se tornou não suportado), um ícone de informação ![](../../../../../assets/en/manual/web_interface/info_icon.png) será exibido. Passe o mouse sobre o ícone para obter detalhes.|

[comment]: # ({/d5bede46-a86c547b})

[comment]: # ({df15deb1-84099469})
##### Botões

Os botões do modo de visualização, comuns a todas as seções, estão descritos na página [Monitoramento](/manual/web_interface/frontend_sections/monitoring#view_mode_buttons).

[comment]: # ({/df15deb1-84099469})

[comment]: # ({e8f13c7c-dd13c026})
##### Ações em massa

Os botões abaixo da lista oferecem ações em massa com um ou vários items selecionados:

-   *Exibir gráfico empilhado* - exibe um [gráfico ad-hoc](/manual/config/visualization/graphs/adhoc) empilhado.
-   *Exibir gráfico* - exibe um [gráfico ad-hoc](/manual/config/visualization/graphs/adhoc) simples.
-   *Executar agora* - executa uma verificação para novos valores de item imediatamente.
    Suportado apenas para verificações **passivas** (veja [mais detalhes](/manual/config/items/check_now)).
    Esta opção está disponível apenas para hosts com acesso de leitura e gravação.
    O acesso a esta opção para hosts com permissões somente leitura depende da opção [função de usuário](/manual/web_interface/frontend_sections/users/user_roles) chamada *Invocar "Executar agora" em hosts somente leitura*.

Para usar essas opções, marque as caixas de seleção antes dos respectivos items e clique no botão desejado.

[comment]: # ({/e8f13c7c-dd13c026})

[comment]: # ({d65021c5-b6e60197})
#### Usando o filtro

Você pode usar o filtro para exibir apenas os items do seu interesse.
Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O ícone do filtro ![](../../../../../assets/en/manual/web_interface/icon_filter_collapsed.png) está localizado acima da lista de items e do subfiltro.
Clique nele para expandir o filtro.

![](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/latest_data_filter.png){width="600"}

O filtro permite restringir a lista de items por grupo de hosts, host, nome do item, tag, estado e outras configurações.
Ao especificar um grupo de hosts pai no filtro, todos os grupos de hosts aninhados são implicitamente selecionados.
Veja *Monitoramento* → *[Problemas](/manual/web_interface/frontend_sections/monitoring/problems#using-filter)* para detalhes sobre filtragem por tags.

A opção de filtro *Mostrar detalhes* permite ampliar as informações exibidas para os items.
Marque-a para exibir detalhes como o intervalo de atualização do item, configurações de histórico e tendências, tipo de item e erros do item (ok/não suportado).

[comment]: # ({/d65021c5-b6e60197})

[comment]: # ({8ceb2dd4-3f002f6d})
##### Salvando filtro

As configurações de filtro favoritas podem ser salvas como abas e, em seguida, acessadas rapidamente clicando na respectiva aba acima do filtro.

Veja mais detalhes sobre [salvar filtros](/manual/web_interface/frontend_sections/monitoring/problems#tabs_for_favorite_filters).

[comment]: # ({/8ceb2dd4-3f002f6d})

[comment]: # ({778ce679-29004743})
#### Usando o subfiltro

O subfiltro permite modificar ainda mais o filtro principal.

Ele contém links clicáveis para acesso rápido aos itens relacionados. Os itens são relacionados por uma entidade comum - host, nome ou valor da tag, estado do item ou status dos dados. Quando uma entidade é clicada, ela é destacada com um fundo cinza e os itens são filtrados imediatamente (não é necessário clicar em *Aplicar* no filtro principal).
Clicar em outra entidade a adiciona aos resultados filtrados.
Clicar novamente na entidade remove o filtro.

![](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/latest_data_subfilter.png){width="600"}

Os subfiltros são gerados com base nos dados filtrados, que são limitados a 1000 registros. Se houver 20 hosts, cada um com 100 itens (totalizando 2000 registros), apenas metade dos hosts será visível no subfiltro. Se você quiser ver mais registros no subfiltro, precisa aumentar o valor do parâmetro *Limite para resultados de pesquisa e filtro* (em *Administração* -> *Geral* -> *[GUI](/manual/web_interface/frontend_sections/administration/general#gui)*).

Ao contrário do filtro principal, o subfiltro é atualizado a cada atualização da tabela para sempre ter informações atualizadas sobre as opções de filtragem disponíveis e seus números de contagem.

Para cada grupo de entidades (hosts, tags, valores de tags, etc.), até 10 linhas de entidades são exibidas.
Se houver mais entidades, essa lista pode ser expandida para exibir no máximo 1000 entradas (o valor de SUBFILTER_VALUES_PER_GROUP em [definições do frontend](/manual/web_interface/definitions)) clicando no ícone de três pontos ![](../../../../../assets/en/manual/web_interface/icon_subfilter_expand.png) no final da lista.
Para *Valores de tags*, a lista pode ser expandida para exibir no máximo 200 nomes de tags com seus respectivos valores.
Observe que, uma vez totalmente expandida, a lista não pode ser recolhida.

Um número ao lado de cada entidade clicável indica o número de itens agrupados nela (com base nos resultados do filtro principal).
Quando uma entidade é clicada, os números das outras entidades disponíveis são exibidos com um sinal de mais, indicando quantos itens podem ser adicionados à seleção atual.
Entidades sem itens não são exibidas, a menos que tenham sido selecionadas anteriormente no subfiltro.

[comment]: # ({/778ce679-29004743})

[comment]: # ({9e892822-75968760})
#### Gráficos e histórico

A coluna *Gráfico/Histórico* na lista de items oferece os seguintes links:

-   **Histórico** - para todos os items textuais, levando a listagens (*Valores/500 últimos valores*) exibindo o histórico dos valores anteriores do item.
-   **Gráfico** - para todos os items numéricos, levando a um [gráfico simples](/manual/config/visualization/graphs/simple).
    Observe que, quando o gráfico é exibido, um menu suspenso no canto superior direito oferece a possibilidade de alternar para *Valores/500 últimos valores* também.

![](../../../../../assets/en/manual/web_interface/latest_values.png){width="600"}

Os valores exibidos nesta lista são brutos, ou seja, nenhum pós-processamento é aplicado.

::: noteclassic
A quantidade total de valores exibidos é definida pelo valor do parâmetro *Limite para resultados de pesquisa e filtro*, definido em *Administração* → *Geral* → [*GUI*](/manual/web_interface/frontend_sections/administration/general#gui).
:::

[comment]: # ({/9e892822-75968760})

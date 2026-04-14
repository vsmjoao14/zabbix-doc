[comment]: # ({ff645e36-0f95e7b7})
# 19 Árvore de navegação do mapa

[comment]: # ({/ff645e36-0f95e7b7})

[comment]: # ({3d06a991-e61997b9})
#### Visão geral

Este widget permite construir uma hierarquia de mapas existentes enquanto também exibe estatísticas de problemas com cada mapa e grupo de mapas incluídos.

Ele se torna ainda mais poderoso se você vincular o widget *Mapa* à árvore de navegação. Nesse caso, clicar no nome de um mapa na árvore de navegação exibe o mapa completo no widget *Mapa*.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/map_to_display.png){width="600"}

As estatísticas com o mapa de nível superior na hierarquia exibem uma soma dos problemas de todos os submapas e seus próprios problemas.

[comment]: # ({/3d06a991-e61997b9})

[comment]: # ({63de83cc-80a3a493})
#### Configuração

Para configurar, selecione *Árvore de navegação de mapas* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/map_tree.png)

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Mostrar mapas indisponíveis*|Marque esta caixa de seleção para exibir mapas para os quais o usuário não tem permissão de leitura.<br>Mapas indisponíveis na árvore de navegação serão exibidos com um ícone acinzentado.<br>Observe que, se esta caixa de seleção estiver marcada, [submapas](/manual/config/visualization/maps/map#adding-elements) disponíveis serão exibidos mesmo que o mapa de nível superior esteja indisponível. Se desmarcada, submapas disponíveis para um mapa pai indisponível não serão exibidos.<br>A contagem de problemas é calculada com base nos mapas disponíveis e nos elementos de mapa disponíveis.|

[comment]: # ({/63de83cc-80a3a493})

[comment]: # ({649381e0-947854a0})
Os elementos da árvore de navegação são exibidos em uma lista. Você pode:

-   arrastar um elemento (incluindo seus elementos filhos) para um novo lugar na lista;
-   expandir ou recolher um elemento para exibir ou ocultar seus elementos filhos;
-   adicionar um elemento filho (com ou sem um mapa vinculado) a um elemento;
-   adicionar vários elementos filhos (com mapas vinculados) a um elemento;
-   editar um elemento;
-   remover um elemento (incluindo seus elementos filhos).

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/map_tree_element.png)

[comment]: # ({/649381e0-947854a0})

[comment]: # ({4e46f8ce-b55502b3})
##### Configuração do elemento

[comment]: # ({/4e46f8ce-b55502b3})

[comment]: # ({ee7bdc7e-bcccd25d})
Para configurar um elemento da árvore de navegação, adicione um novo elemento ou edite um elemento existente.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/map_tree_element_configuration.png)

Os seguintes parâmetros de configuração do elemento da árvore de navegação estão disponíveis:

|   |   |
|--|--------|
|*Nome*|Insira o nome do elemento da árvore de navegação.|
|*Mapa vinculado*|Selecione o mapa para vincular ao elemento da árvore de navegação.<br>Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um mapa, será exibida uma lista suspensa de mapas correspondentes.|
|*Adicionar submapas*|Marque esta caixa de seleção para adicionar os [submapas](/manual/config/visualization/maps/map#adding-elements) do mapa vinculado como elementos filhos ao elemento da árvore de navegação.|

[comment]: # ({/ee7bdc7e-bcccd25d})

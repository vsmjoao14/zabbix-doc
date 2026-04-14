[comment]: # ({df60ffd9-df60ffd9})
# 3 Gráficos

[comment]: # ({/df60ffd9-df60ffd9})

[comment]: # ({a787212a-751b721f})
#### Visão geral

A lista de gráficos personalizados para um template pode ser acessada em *Coleta de dados
→ Templates* clicando em *Gráficos* para o respectivo template.

Uma lista de gráficos existentes é exibida.

![](../../../../../../assets/en/manual/web_interface/template_graphs.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Template*|Template ao qual o gráfico pertence.<br>Desde o Zabbix 7.0.4, clicar no nome do template abre o [formulário de configuração](/manual/config/templates/template#creating_a_template) do template.<br>Esta coluna é exibida apenas se vários templates ou nenhum template estiverem selecionados no filtro.|
|*Nome*|Nome do gráfico personalizado, exibido como um link azul para os detalhes do gráfico.<br>Clicar no link do nome do gráfico abre o [formulário de configuração](/manual/config/visualization/graphs/custom#configuring_custom_graphs) do gráfico.<br>Se o gráfico for herdado de outro template, o nome do template é exibido antes do nome do gráfico como um link cinza. Clicar no link do template abre a lista de gráficos naquele nível de template.|
|*Largura*|A largura do gráfico é exibida.|
|*Altura*|A altura do gráfico é exibida.|
|*Tipo de gráfico*|O tipo de gráfico é exibido - *Normal*, *Empilhado*, *Pizza* ou *Explodido*.|

Para configurar um novo gráfico, clique no botão *Criar gráfico* no canto superior direito.

[comment]: # ({/a787212a-751b721f})

[comment]: # ({5ee2ddb1-5ee2ddb1})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

- *Copiar* - copie os gráficos para outros hosts ou modelos
- *Excluir* - excluir os gráficos

Para usar essas opções, marque as caixas de seleção antes dos respectivos gráficos,
em seguida, clique no botão desejado.

[comment]: # ({/5ee2ddb1-5ee2ddb1})

[comment]: # ({d78ea058-7822c6df})
##### Usando filtro

Você pode filtrar gráficos por grupo de template e template. Para melhor desempenho de pesquisa, os dados são pesquisados com macros não resolvidas.

[comment]: # ({/d78ea058-7822c6df})

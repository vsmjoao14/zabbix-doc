[comment]: # ({df60ffd9-df60ffd9})
# 3 Gráficos

[comment]: # ({/df60ffd9-df60ffd9})

[comment]: # ({5734d7fb-dabdb3b7})
#### Visão geral

A lista de gráficos personalizados para um host pode ser acessada em *Coleta de dados → Hosts* clicando em *Gráficos* para o respectivo host.

Uma lista de gráficos existentes é exibida.

![](../../../../../../assets/en/manual/web_interface/graphs_conf.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Host*|Host do gráfico.<br>Desde o Zabbix 7.0.4, clicar no nome do host abre o [formulário de configuração](/manual/config/hosts/host#configuring_a_host) do host.<br>Esta coluna é exibida apenas se vários hosts ou nenhum host estiverem selecionados no filtro.|
|*Nome*|Nome do gráfico personalizado, exibido como um link azul para os detalhes do gráfico.<br>Clicar no link do nome do gráfico abre o [formulário de configuração](/manual/config/visualization/graphs/custom#configuring_custom_graphs) do gráfico.<br>Se o gráfico do host pertencer a um template, o nome do template será exibido antes do nome do gráfico como um link cinza. Clicar no link do template abre a lista de gráficos no nível do template.<br>Se o gráfico foi criado a partir de um protótipo de gráfico, seu nome é precedido pelo nome da regra de descoberta de baixo nível, em laranja. Clicar no nome da regra de descoberta abrirá a lista de protótipos de gráficos.|
|*Largura*|A largura do gráfico é exibida.|
|*Altura*|A altura do gráfico é exibida.|
|*Tipo de gráfico*|O tipo de gráfico é exibido - *Normal*, *Empilhado*, *Pizza* ou *Explodido*.|
|*Info*|Se o gráfico estiver funcionando corretamente, nenhum ícone será exibido nesta coluna. Em caso de erros, um ícone quadrado com a letra "i" é exibido. Passe o mouse sobre o ícone para ver uma dica de ferramenta com a descrição do erro.|

Para configurar um novo gráfico, clique no botão *Criar gráfico* no canto superior direito.

[comment]: # ({/5734d7fb-dabdb3b7})

[comment]: # ({5ee2ddb1-5ee2ddb1})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

- *Copiar* - copie os gráficos para outros hosts ou modelos
- *Excluir* - excluir os gráficos

Para usar essas opções, marque as caixas de seleção antes dos respectivos gráficos,
em seguida, clique no botão desejado.

[comment]: # ({/5ee2ddb1-5ee2ddb1})

[comment]: # ({b8879f1f-b8879f1f})
##### Usando filtro

Você pode filtrar gráficos por grupo de hosts e host. Para melhor desempenho de pesquisa, os dados são pesquisados com macros não resolvidas.

[comment]: # ({/b8879f1f-b8879f1f})

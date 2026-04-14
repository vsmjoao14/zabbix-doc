[comment]: # ({2b77bced-2b77bced})
# 2 Protótipos de trigger

[comment]: # ({/2b77bced-2b77bced})

[comment]: # ({ca98f612-bcb47212})
#### Visão geral

Nesta seção, os protótipos de trigger configurados de uma regra de descoberta de baixo nível no template são exibidos.

Se o template estiver vinculado ao host, os protótipos de trigger servirão de base para a criação de [triggers](/manual/web_interface/frontend_sections/data_collection/hosts/triggers) reais do host durante a descoberta de baixo nível.

![](../../../../../../../assets/en/manual/web_interface/template_trigger_prototypes.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Severidade*|A severidade do trigger é exibida tanto pelo nome quanto pela cor de fundo da célula.|
|*Nome*|Nome do protótipo de trigger, exibido como um link azul.<br>Clicar no nome abre o [formulário de configuração](/manual/discovery/low_level_discovery/trigger_prototypes) do protótipo de trigger.<br>Se o protótipo de trigger pertencer a um template vinculado, o nome do template será exibido antes do nome do trigger como um link cinza. Clicar no link do template abre a lista de protótipos de trigger no nível do template vinculado.|
|*Expressão*|A expressão do trigger é exibida. A parte template-item da expressão é exibida como um link, levando ao formulário de configuração do item.|
|*Dados operacionais*|O formato dos dados operacionais do trigger é exibido, contendo strings arbitrárias e macros que serão resolvidas dinamicamente em *Monitoramento* → *Problemas*.|
|*Criar habilitado*|Cria o trigger com base neste protótipo como:<br>**Sim** - habilitado<br>**Não** - desabilitado. Você pode alternar entre 'Sim' e 'Não' clicando neles.|
|*Descobrir*|Descobre o trigger com base neste protótipo:<br>**Sim** - descobrir<br>**Não** - não descobrir. Você pode alternar entre 'Sim' e 'Não' clicando neles.|
|*Tags*|As tags do protótipo de trigger são exibidas.|

Para configurar um novo protótipo de trigger, clique no botão *Criar protótipo de trigger* no canto superior direito.

[comment]: # ({/ca98f612-bcb47212})

[comment]: # ({9d1d0458-9d1d0458})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Criar habilitado* - cria esses triggers como *Habilitado*
-   *Criar desabilitado* - cria esses triggers como *Desabilitado*
-   *Atualização em massa* - atualiza em massa esses protótipos de trigger
-   *Excluir* - exclui esses protótipos de trigger

Para usar essas opções, marque as caixas de seleção antes dos respectivos protótipos de trigger e clique no botão desejado.

[comment]: # ({/9d1d0458-9d1d0458})

[comment]: # ({d2561446-d2561446})
# 1 Prototipagem de item

[comment]: # ({/d2561446-d2561446})

[comment]: # ({612d74c3-1aa772a4})
#### Visão geral

Nesta seção, os protótipos de item configurados de uma regra de descoberta de baixo nível no template são exibidos.

Se o template estiver vinculado ao host, os protótipos de item se tornarão a base para a criação de [items](/manual/web_interface/frontend_sections/data_collection/hosts/items) reais do host durante a descoberta de baixo nível.

![](../../../../../../../assets/en/manual/web_interface/template_item_prototypes.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do protótipo de item, exibido como um link azul.<br>Ao clicar no nome, o [formulário de configuração](/manual/discovery/low_level_discovery/item_prototypes) do protótipo de item é aberto.<br>Se o protótipo de item pertencer a um template vinculado, o nome do template será exibido antes do nome do protótipo de item como um link cinza. Ao clicar no link do template, a lista de protótipos de item no nível do template vinculado será aberta.<br>Se o protótipo de item for do tipo "Item dependente", o nome do item mestre será exibido antes do nome do protótipo de item em verde (como no caso dos protótipos de item no [nível do host](/manual/web_interface/frontend_sections/data_collection/hosts/discovery/item_prototypes)).|
|*Chave*|A chave do protótipo de item é exibida.|
|*Intervalo*|A frequência da verificação é exibida.|
|*Histórico*|Quantos dias manter o histórico de dados do item é exibido.|
|*Tendências*|Quantos dias manter o histórico de tendências do item é exibido.|
|*Tipo*|O tipo do protótipo de item é exibido (Zabbix agent, SNMP agent, verificação simples, etc).|
|*Criar habilitado*|Criar o item com base neste protótipo como:<br>**Sim** - habilitado<br>**Não** - desabilitado. Você pode alternar entre 'Sim' e 'Não' clicando neles.|
|*Descobrir*|Descobrir o item com base neste protótipo:<br>**Sim** - descobrir<br>**Não** - não descobrir. Você pode alternar entre 'Sim' e 'Não' clicando neles.|
|*Tags*|As tags do protótipo de item são exibidas.|

Para configurar um novo protótipo de item, clique no botão *Criar protótipo de item* no canto superior direito.

[comment]: # ({/612d74c3-1aa772a4})

[comment]: # ({065ce16f-065ce16f})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Criar habilitado* - cria esses items como *Habilitado*
-   *Criar desabilitado* - cria esses items como *Desabilitado*
-   *Atualização em massa* - atualiza em massa esses protótipos de item
-   *Excluir* - exclui esses protótipos de item

Para usar essas opções, marque as caixas de seleção antes dos respectivos protótipos de item e clique no botão desejado.

[comment]: # ({/065ce16f-065ce16f})

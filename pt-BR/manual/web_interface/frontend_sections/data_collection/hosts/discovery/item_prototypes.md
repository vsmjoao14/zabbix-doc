[comment]: # ({d2561446-d2561446})
# 1 Protótipos de item

[comment]: # ({/d2561446-d2561446})

[comment]: # ({6801c2e5-a6782b59})
#### Visão geral

Nesta seção, os protótipos de item de uma regra de descoberta de baixo nível no host são exibidos.
Os protótipos de item são a base dos [itens](/manual/web_interface/frontend_sections/data_collection/hosts/items) reais do host
que são criados durante a descoberta de baixo nível.

![](../../../../../../../assets/en/manual/web_interface/host_item_prototypes.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do protótipo de item, exibido como um link azul.<br>Clicar no nome abre o [formulário de configuração](/manual/discovery/low_level_discovery/item_prototypes) do protótipo de item.<br>Se o protótipo de item pertence a um template, o nome do template é exibido antes do nome da regra como um link cinza. Clicar no link do template abre a lista de protótipos de item no nível do template.<br>Se o protótipo de item for do tipo "Item dependente", o nome do item mestre é exibido antes do nome do protótipo de item em verde.|
|*Chave*|A chave do protótipo de item é exibida.|
|*Intervalo*|A frequência da verificação é exibida.|
|*Histórico*|Quantos dias manter o histórico de dados do item é exibido.|
|*Tendências*|Quantos dias manter o histórico de tendências do item é exibido.|
|*Tipo*|O tipo do protótipo de item é exibido (Zabbix agent, SNMP agent, verificação simples, etc).|
|*Criar habilitado*|Criar o item com base neste protótipo como:<br>**Sim** - habilitado<br>**Não** - desabilitado. Você pode alternar entre 'Sim' e 'Não' clicando neles.|
|*Descobrir*|Descobrir o item com base neste protótipo:<br>**Sim** - descobrir<br>**Não** - não descobrir. Você pode alternar entre 'Sim' e 'Não' clicando neles.|
|*Tags*|As tags do protótipo de item são exibidas.|

Para configurar um novo protótipo de item, clique no botão *Criar protótipo de item* no canto superior direito.

[comment]: # ({/6801c2e5-a6782b59})

[comment]: # ({065ce16f-065ce16f})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Criar habilitado* - cria esses items como *Habilitado*
-   *Criar desabilitado* - cria esses items como *Desabilitado*
-   *Atualização em massa* - atualiza em massa esses protótipos de item
-   *Excluir* - exclui esses protótipos de item

Para usar essas opções, marque as caixas de seleção antes dos respectivos
protótipos de item e clique no botão desejado.

[comment]: # ({/065ce16f-065ce16f})

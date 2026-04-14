[comment]: # ({4158fb2b-4158fb2b})
# 4 Regras de descoberta

[comment]: # ({/4158fb2b-4158fb2b})

[comment]: # ({f1d6f235-5ec32232})
#### Visão geral

A lista de regras de descoberta de baixo nível para um template pode ser acessada em *Coleta de dados* → *Templates* clicando em *Descoberta* para o respectivo template.

Uma lista das regras de descoberta de baixo nível existentes é exibida. Também é possível ver todas as regras de descoberta independentemente do template, ou todas as regras de descoberta de um grupo de templates específico, alterando as configurações do filtro.

![](../../../../../../assets/en/manual/web_interface/template_lld_rules.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Template*|O template ao qual a regra de descoberta pertence.<br>Desde o Zabbix 7.0.4, clicar no nome do template abre o [formulário de configuração](/manual/config/templates/template#creating_a_template) do template.|
|*Nome*|Nome da regra, exibido como um link azul.<br>Clicar no nome da regra abre o [formulário de configuração](/manual/discovery/low_level_discovery#discovery_rule) da regra de descoberta de baixo nível.<br>Se a regra de descoberta for herdada de outro template, o nome do template é exibido antes do nome da regra como um link cinza. Clicar no link do template abre a lista de regras de descoberta no nível daquele template.|
|*Itens*|Um link para a lista de protótipos de item é exibido.<br>O número de protótipos de item existentes é exibido em cinza.|
|*Triggers*|Um link para a lista de protótipos de trigger é exibido.<br>O número de protótipos de trigger existentes é exibido em cinza.|
|*Gráficos*|Um link para a lista de protótipos de gráfico é exibido.<br>O número de protótipos de gráfico existentes é exibido em cinza.|
|*Hosts*|Um link para a lista de protótipos de host é exibido.<br>O número de protótipos de host existentes é exibido em cinza.|
|*Chave*|A chave do item usada para descoberta é exibida.|
|*Intervalo*|A frequência de execução da descoberta é exibida.|
|*Tipo*|O tipo de item usado para descoberta é exibido (agent Zabbix, agent SNMP, etc).|
|*Status*|O status da regra de descoberta é exibido - *Habilitado* ou *Desabilitado*. Clicando no status você pode alterá-lo - de Habilitado para Desabilitado (e vice-versa).|

Para configurar uma nova regra de descoberta de baixo nível, clique no botão *Criar regra de descoberta* no canto superior direito.

[comment]: # ({/f1d6f235-5ec32232})

[comment]: # ({a1b3e602-a1b3e602})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

- *Ativar* - altere o status da regra de descoberta de baixo nível para *Ativado*
- *Desativar* - altere o status da regra de descoberta de baixo nível para *Desativado*
- *Excluir* - exclui as regras de descoberta de baixo nível

Para usar essas opções, marque as caixas de seleção antes do respectivo
regras de descoberta e, em seguida, clique no botão necessário.

[comment]: # ({/a1b3e602-a1b3e602})

[comment]: # ({c4c696a7-de8697ee})
##### Usando o filtro

Você pode usar o filtro para exibir apenas as regras de descoberta que são do seu interesse. Para melhor desempenho na busca, os dados são pesquisados com macros não resolvidas.

O ícone *Filtro* está disponível no canto superior direito. Clicando nele, será aberto um filtro onde você pode especificar os critérios de filtragem desejados, como template, nome da regra de descoberta, chave do item, tipo de item, etc.

![](../../../../../../assets/en/manual/web_interface/template_drule_filter.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Grupos de templates*|Filtrar por um ou mais grupos de templates.<br>Especificar um grupo de templates pai seleciona implicitamente todos os grupos aninhados.|
|*Templates*|Filtrar por um ou mais templates.|
|*Nome*|Filtrar por nome da regra de descoberta.|
|*Chave*|Filtrar por chave do item de descoberta.|
|*Tipo*|Filtrar por tipo do item de descoberta.|
|*Intervalo de atualização*|Filtrar por intervalo de atualização.<br>Não disponível para Zabbix trapper e itens dependentes.|
|*Excluir recursos perdidos*|Filtrar por período de *Excluir recursos perdidos*.|
|*Desabilitar recursos perdidos*|Filtrar por período de *Desabilitar recursos perdidos*.|
|*Status*|Filtrar por status da regra de descoberta (Todos/Habilitado/Desabilitado).|

[comment]: # ({/c4c696a7-de8697ee})

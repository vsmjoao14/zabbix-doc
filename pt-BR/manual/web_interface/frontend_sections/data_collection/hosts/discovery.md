[comment]: # ({4158fb2b-4158fb2b})
# 4 Regras de descoberta

[comment]: # ({/4158fb2b-4158fb2b})

[comment]: # ({e8d8718c-6f1f6e75})
#### Visão geral

A lista de regras de descoberta de baixo nível para um host pode ser acessada em
*Coleta de dados → Hosts* clicando em *Descoberta* para o respectivo
host.

Uma lista das regras de descoberta de baixo nível existentes é exibida. Também é
possível ver todas as regras de descoberta independentemente do host, ou todas as
regras de descoberta de um grupo de hosts específico alterando as configurações do filtro.

![](../../../../../../assets/en/manual/web_interface/lld_rules.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Host*|O nome visível do host é exibido.<br>Desde o Zabbix 7.0.4, clicar no nome do host abre o [formulário de configuração](/manual/config/hosts/host#configuring_a_host) do host.<br>Na ausência de um nome visível do host, o nome técnico do host é exibido.|
|*Nome*|Nome da regra, exibido como um link azul.<br>Clicar no nome da regra abre o [formulário de configuração](/manual/discovery/low_level_discovery#discovery_rule) da regra de descoberta de baixo nível.<br>Se a regra de descoberta pertence a um template, o nome do template é exibido antes do nome da regra como um link cinza. Clicar no link do template abre a lista de regras no nível do template.|
|*Itens*|Um link para a lista de protótipos de item é exibido.<br>O número de protótipos de item existentes é exibido em cinza.|
|*Triggers*|Um link para a lista de protótipos de trigger é exibido.<br>O número de protótipos de trigger existentes é exibido em cinza.|
|*Gráficos*|Um link para a lista de protótipos de gráfico é exibido.<br>O número de protótipos de gráfico existentes é exibido em cinza.|
|*Hosts*|Um link para a lista de protótipos de host é exibido.<br>O número de protótipos de host existentes é exibido em cinza.|
|*Chave*|A chave do item usada para descoberta é exibida.|
|*Intervalo*|A frequência de execução da descoberta é exibida.<br>*Nota* que a descoberta também pode ser executada imediatamente pressionando o botão *Executar agora* abaixo da lista.|
|*Tipo*|O tipo de item usado para descoberta é exibido (Zabbix agent, SNMP agent, etc).|
|*Status*|O status da regra de descoberta é exibido - *Habilitado*, *Desabilitado* ou *Não suportado*. Clicando no status você pode alterá-lo - de Habilitado para Desabilitado (e vice-versa); de Não suportado para Desabilitado (e vice-versa).|
|*Info*|Se tudo estiver correto, nenhum ícone é exibido nesta coluna. Em caso de erros, um ícone quadrado com a letra "i" é exibido. Passe o mouse sobre o ícone para ver uma dica de ferramenta com a descrição do erro.|

Para configurar uma nova regra de descoberta de baixo nível, clique no botão
*Criar regra de descoberta* no canto superior direito.

[comment]: # ({/e8d8718c-6f1f6e75})

[comment]: # ({747ed1f9-6ef754df})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Habilitar* - altera o status da regra de descoberta de baixo nível para *Habilitado*.
-   *Desabilitar* - altera o status da regra de descoberta de baixo nível para *Desabilitado*.
-   *Executar agora* - executa a descoberta com base nas regras de descoberta imediatamente. Veja [mais detalhes](/manual/config/items/check_now).
    Observe que, ao executar a descoberta imediatamente, o cache de configuração não é atualizado, portanto, o resultado não refletirá alterações muito recentes na configuração da regra de descoberta.
-   *Excluir* - exclui as regras de descoberta de baixo nível.

Para usar essas opções, marque as caixas de seleção antes das respectivas regras de descoberta e clique no botão desejado.

[comment]: # ({/747ed1f9-6ef754df})

[comment]: # ({1c1c4afa-7b657ae4})
##### Usando o filtro

Você pode usar o filtro para exibir apenas as regras de descoberta que são do seu interesse. Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O link *Filtro* está disponível acima da lista de regras de descoberta. Se você clicar nele, um filtro ficará disponível onde você pode filtrar as regras de descoberta por grupo de hosts, host, nome, chave do item, tipo de item e outros parâmetros.

![](../../../../../../assets/en/manual/web_interface/lld_rule_filter.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Grupos de hosts*|Filtrar por um ou mais grupos de hosts.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.|
|*Hosts*|Filtrar por um ou mais hosts.|
|*Nome*|Filtrar por nome da regra de descoberta.|
|*Chave*|Filtrar por chave do item de descoberta.|
|*Tipo*|Filtrar por tipo de item de descoberta.|
|*Intervalo de atualização*|Filtrar por intervalo de atualização.<br>Não disponível para Zabbix trapper e itens dependentes.|
|*Excluir recursos perdidos*|Filtrar por período de *Excluir recursos perdidos*.|
|*Desabilitar recursos perdidos*|Filtrar por período de *Desabilitar recursos perdidos*.|
|*SNMP OID*|Filtrar por SNMP OID.<br>Disponível apenas se *SNMP agent* for selecionado como tipo.|
|*Estado*|Filtrar por estado da regra de descoberta (Todos/Normal/Não suportado).|
|*Status*|Filtrar por status da regra de descoberta (Todos/Habilitado/Desabilitado).|

[comment]: # ({/1c1c4afa-7b657ae4})

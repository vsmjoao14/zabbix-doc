[comment]: # ({3c6901c1-3322f1ca})
# 5 Grupos de proxy

[comment]: # ({/3c6901c1-3322f1ca})

[comment]: # ({bf799a4f-5a7cf3b0})
#### Visão geral

Em *Administração → Grupos de proxy* é possível configurar grupos de proxy.

Os grupos de proxy são usados no [balanceamento de carga de proxy](/manual/distributed_monitoring/proxies/ha) com distribuição automatizada de hosts entre proxies e alta disponibilidade entre proxies.

[comment]: # ({/bf799a4f-5a7cf3b0})

[comment]: # ({38e8d573-435e52f2})
#### Grupos de proxy

Uma lista dos grupos de proxy existentes com seus detalhes é exibida.

![](../../../../../assets/en/manual/web_interface/proxy_groups.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do grupo de proxy. Clicar no nome do grupo de proxy abre o [formulário de configuração](/manual/distributed_monitoring/proxies/ha#configuring-a-proxy-group) do grupo de proxy.|
|*Estado*|Estado do grupo de proxy (exibido se o grupo contiver pelo menos um proxy):<br>**Desconhecido** - o grupo foi criado enquanto o Zabbix server estava desligado, ou o server ainda não atualizou o estado;<br>**Online** - o número mínimo de proxies comunicou-se com o Zabbix server dentro do período de failover;<br>**Degradando** - o grupo ficará offline em breve devido ao número de proxies online estar abaixo do limite *Mínimo de proxies*;<br>**Offline** - menos do que o número mínimo de proxies comunicou-se com o Zabbix server dentro do período de failover;<br>**Recuperando** - o grupo ficará online em breve devido ao número de proxies online atingir o limite *Mínimo de proxies*.<br>O estado do grupo de proxy pode ser monitorado com os itens [zabbix[proxy group,<name>,state]](/manual/config/items/itemtypes/internal#proxy.group.d) e [zabbix[proxy group,discovery]](/manual/config/items/itemtypes/internal#proxy.group.e).|
|*Período de failover*|Período durante o qual um proxy no grupo de proxy deve se comunicar com o Zabbix server para ser considerado online.|
|*Proxies online*|Número de proxies online (exibido em vermelho se estiver abaixo do mínimo do grupo).|
|*Mínimo de proxies*|Número mínimo de [proxies online](/manual/web_interface/frontend_sections/administration/proxies) necessários para manter o grupo de proxy online.|
|*Proxies*|Contagem de proxies no grupo e uma lista de proxies no grupo, com links para o formulário de configuração do proxy.<br>O número máximo de proxies listados é limitado pelo valor *[Contagem máxima de elementos a serem exibidos dentro da célula da tabela](/manual/web_interface/frontend_sections/administration/general#gui)*.|

Para configurar um novo grupo de proxy, clique no botão *Criar grupos de proxy* no canto superior direito.

[comment]: # ({/38e8d573-435e52f2})

[comment]: # ({a74285d7-069d3ef3})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Excluir* - exclui os grupos de proxy.

Para usar essas opções, marque as caixas de seleção antes dos respectivos grupos de proxy e clique no botão necessário.

[comment]: # ({/a74285d7-069d3ef3})

[comment]: # ({d6633d2f-4336cff9})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os grupos de proxy que lhe interessam. Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O link *Filtro* está disponível acima da lista de grupos de proxy. Se você clicar nele, um filtro ficará disponível onde você pode filtrar grupos de proxy por nome e status.

![](../../../../../assets/en/manual/web_interface/proxy_group_filter.png){width="600"}

[comment]: # ({/d6633d2f-4336cff9})

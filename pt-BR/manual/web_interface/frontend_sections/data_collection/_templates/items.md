[comment]: # ({f72762fa-f72762fa})
# 1 Items

[comment]: # ({/f72762fa-f72762fa})

[comment]: # ({26eba625-0f9f590e})
#### Visão geral

A lista de items de um template pode ser acessada em *Coleta de dados →
Templates* clicando em *Items* para o respectivo template.

Uma lista de items existentes é exibida.

![](../../../../../../assets/en/manual/web_interface/template_items.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Menu do item*|Clique no ícone de três pontos para abrir o [menu do item](/manual/web_interface/menu/item_menu).|
|*Template*|Template ao qual o item pertence.<br>Desde o Zabbix 7.0.4, clicar no nome do template abre o [formulário de configuração](/manual/config/templates/template#creating-a-template) do template.<br>Esta coluna é exibida apenas se vários templates ou nenhum template estiverem selecionados no filtro.|
|*Nome*|Nome do item exibido como um link azul para os detalhes do item.<br>Clicar no link do nome do item abre o [formulário de configuração](/manual/config/items/item#configuration) do item.<br>Se o item for herdado de outro template, o nome do template é exibido antes do nome do item como um link cinza. Clicar no link do template abre a lista de items naquele nível de template.|
|*Triggers*|Ao passar o mouse sobre Triggers, será exibida uma infobox mostrando os triggers associados ao item.<br>O número de triggers é exibido em cinza.|
|*Key*|A chave do item é exibida.|
|*Intervalo*|A frequência da checagem é exibida.|
|*Histórico*|Quantos dias o histórico dos dados do item será mantido é exibido.|
|*Tendências*|Quantos dias o histórico de tendências do item será mantido é exibido.|
|*Tipo*|O tipo do item é exibido (Zabbix agent, SNMP agent, checagem simples, etc).|
|*Status*|O status do item é exibido - *Habilitado* ou *Desabilitado*. Clicando no status você pode alterá-lo - de Habilitado para Desabilitado (e vice-versa).|
|*Tags*|As tags do item são exibidas.<br>Até três tags (pares nome:valor) podem ser exibidas. Se houver mais tags, um link "..." é exibido, permitindo ver todas as tags ao passar o mouse.|

Para configurar um novo item, clique no botão *Criar item* no canto superior direito.

[comment]: # ({/26eba625-0f9f590e})

[comment]: # ({eaf9d65a-eaf9d65a})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Ativar* - altera o status do item para *Ativado*.
-   *Desativar* - altera o status do item para *Desativado*.
-   *Copiar* - copia os items para outros hosts ou templates.
-   *Atualização em massa* - [atualiza várias
    propriedades](/manual/config/items/itemupdate) de vários items de uma só vez.
-   *Excluir* - exclui os items.

Para usar essas opções, marque as caixas de seleção antes dos respectivos items e clique no botão desejado.

[comment]: # ({/eaf9d65a-eaf9d65a})

[comment]: # ({0fa1f63e-b1ec9c56})
##### Usando o filtro

A lista de items pode conter muitos items. Usando o filtro, você pode
filtrar alguns deles para localizar rapidamente os items que está procurando.
Para melhor desempenho de pesquisa, os dados são pesquisados com macros não resolvidas.

O ícone *Filtro* está disponível no canto superior direito. Clicando nele
será aberto um filtro onde você pode especificar os critérios de filtragem desejados.

![](../../../../../../assets/en/manual/web_interface/template_item_filter.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Grupos de templates*|Filtrar por um ou mais grupos de templates.<br>Especificar um grupo de templates pai seleciona implicitamente todos os grupos aninhados.|
|*Templates*|Filtrar por um ou mais templates.|
|*Nome*|Filtrar por nome do item.|
|*Chave*|Filtrar por chave do item.|
|*Mapeamento de valores*|Filtrar pelo mapa de valores utilizado.<br>Este parâmetro não é exibido se a opção *Templates* estiver vazia.|
|*Tipo*|Filtrar por tipo de item (Zabbix agent, SNMP agent, etc.).|
|*Tipo de informação*|Filtrar por tipo de informação (Numérico sem sinal, float, etc.).|
|*Histórico*|Filtrar por quanto tempo o histórico do item é mantido.|
|*Tendências*|Filtrar por quanto tempo as tendências do item são mantidas.|
|*Intervalo de atualização*|Filtrar por intervalo de atualização do item.|
|*Tags*|Especifique tags para limitar o número de items exibidos. É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag é sempre sensível a maiúsculas e minúsculas.<br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados<br>**Igual** - inclui os nomes e valores de tags especificados (sensível a maiúsculas e minúsculas)<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não sensível a maiúsculas e minúsculas)<br>**Não existe** - exclui os nomes de tags especificados<br>**Não é igual** - exclui os nomes e valores de tags especificados (sensível a maiúsculas e minúsculas)<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não sensível a maiúsculas e minúsculas)<br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou<br>**Ou** - basta que uma condição seja atendida|
|*Status*|Filtrar por status do item - *Habilitado* ou *Desabilitado*.|
|*Triggers*|Filtrar items com (ou sem) triggers.|
|*Herdado*|Filtrar items herdados (ou não herdados) de templates vinculados.|

[comment]: # ({/0fa1f63e-b1ec9c56})

[comment]: # ({0d12e874-01412d42})
##### Usando subfiltro

O subfiltro permite modificar ainda mais o filtro do filtro principal.

Ele contém links clicáveis para acesso rápido aos itens relacionados. Os itens são relacionados por uma entidade comum - tag, tipo de item, intervalo de atualização do item, etc. Quando uma entidade é clicada, ela é destacada com um fundo cinza, e os itens são imediatamente filtrados (não é necessário clicar em *Aplicar* no filtro principal).
Clicar em outra entidade a adiciona aos resultados filtrados.
Clicar novamente na entidade remove o filtro.

![](../../../../../../assets/en/manual/web_interface/template_item_subfilter.png){width="600"}

Os subfiltros são gerados com base nos dados filtrados, que são limitados a 1000 registros. Se você quiser ver mais registros no subfiltro, é necessário aumentar o valor do parâmetro *Limite para resultados de pesquisa e filtro* (em *Administração* -> *Geral* -> *[GUI](/manual/web_interface/frontend_sections/administration/general#gui)*).

Ao contrário do filtro principal, o subfiltro é atualizado a cada solicitação de atualização da tabela para sempre ter informações atualizadas sobre as opções de filtragem disponíveis e seus números de contagem.

O número de entidades exibidas é limitado a 100 horizontalmente. Se houver mais, um ícone de três pontos é exibido no final; ele não é clicável.

Um número ao lado de cada entidade clicável indica o número de itens agrupados nela (com base nos resultados do filtro principal).
Quando uma entidade é clicada, os números com outras entidades disponíveis são exibidos com um sinal de mais indicando quantos itens podem ser adicionados à seleção atual.
Entidades sem itens não são exibidas, a menos que tenham sido selecionadas anteriormente no subfiltro.

[comment]: # ({/0d12e874-01412d42})

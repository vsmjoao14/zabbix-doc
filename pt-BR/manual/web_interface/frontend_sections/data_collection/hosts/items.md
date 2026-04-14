[comment]: # ({f72762fa-f72762fa})
# 1 Items

[comment]: # ({/f72762fa-f72762fa})

[comment]: # ({e6cb046b-6feb614f})
#### Visão geral

A lista de items de um host pode ser acessada em *Coleta de dados → Hosts* clicando em *Items* para o respectivo host.

Uma lista de items existentes é exibida.

![](../../../../../../assets/en/manual/web_interface/items.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Menu do item*|Clique no ícone de três pontos para abrir o [menu do item](/manual/web_interface/menu/item_menu).|
|*Host*|Host do item.<br>Desde o Zabbix 7.0.4, clicar no nome do host abre o [formulário de configuração](/manual/config/hosts/host#configuring_a_host) do host.<br>Esta coluna é exibida apenas se vários hosts ou nenhum host estiverem selecionados no filtro.|
|*Nome*|Nome do item exibido como um link azul para os detalhes do item.<br>Clicar no link do nome do item abre o [formulário de configuração](/manual/config/items/item#configuration) do item.<br>Se o item do host pertencer a um template, o nome do template é exibido antes do nome do item como um link cinza. Clicar no link do template abrirá a lista de items no nível do template.<br>Se o item foi criado a partir de um protótipo de item, seu nome é precedido pelo nome da regra de descoberta de baixo nível, em laranja. Clicar no nome da regra de descoberta abrirá a lista de protótipos de item.|
|*Triggers*|Ao passar o mouse sobre Triggers, será exibida uma infobox mostrando os triggers associados ao item.<br>O número de triggers é exibido em cinza.|
|*Chave*|A chave do item é exibida.|
|*Intervalo*|A frequência da checagem é exibida.<br>*Nota* que items passivos também podem ser verificados imediatamente pressionando o [botão Executar agora](#mass_editing_options).|
|*Histórico*|Quantos dias o histórico de dados do item será mantido é exibido.|
|*Tendências*|Quantos dias o histórico de tendências do item será mantido é exibido.|
|*Tipo*|O tipo do item é exibido (Zabbix agent, SNMP agent, checagem simples, etc).|
|*Status*|O status do item é exibido - *Habilitado*, *Desabilitado* ou *Não suportado*. Você pode alterar o status manualmente clicando nele - de Habilitado para Desabilitado (e vice-versa); de Não suportado para Desabilitado (e vice-versa).<br>Items descobertos que foram perdidos são marcados com um ícone de informação. O texto da dica fornece detalhes sobre seu status.|
|*Tags*|As tags do item são exibidas.<br>Até três tags (pares nome:valor) podem ser exibidas. Se houver mais tags, um link "..." é exibido que permite ver todas as tags ao passar o mouse.|
|*Info*|Se o item estiver funcionando corretamente, nenhum ícone é exibido nesta coluna. Em caso de erros, um ícone quadrado com a letra "i" é exibido. Passe o mouse sobre o ícone para ver uma dica com a descrição do erro.|

Para configurar um novo item, clique no botão *Criar item* no canto superior direito.

[comment]: # ({/e6cb046b-6feb614f})

[comment]: # ({ef35b6d9-c14b7517})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Habilitar* - altera o status do item para *Habilitado*
-   *Desabilitar* - altera o status do item para *Desabilitado*
-   *Executar agora* - executa uma checagem para novos valores do item imediatamente.
    Suportado apenas para checagens **passivas** (veja [mais
    detalhes](/manual/config/items/check_now)). Observe que, ao verificar
    os valores imediatamente, o cache de configuração não é atualizado, portanto os
    valores não refletirão alterações muito recentes na configuração do item.
-   *Limpar histórico e tendências* - exclui dados de histórico e tendências dos itens.
-   *Copiar* - copia os itens para outros hosts ou templates.
-   *Atualização em massa* - [atualiza várias
    propriedades](/manual/config/items/itemupdate) de vários itens
    de uma só vez.
-   *Excluir* - exclui os itens.

Para usar essas opções, marque as caixas de seleção antes dos respectivos itens
e clique no botão desejado.

[comment]: # ({/ef35b6d9-c14b7517})

[comment]: # ({db6089a4-d8727c20})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os items de seu interesse.
Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O ícone *Filtro* está disponível no canto superior direito. Clicando nele,
será aberto um filtro onde você pode especificar os critérios de filtragem desejados.

![](../../../../../../assets/en/manual/web_interface/item_filter.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Grupos de hosts*|Filtrar por um ou mais grupos de hosts.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.<br>Grupos de hosts contendo apenas templates não podem ser selecionados.|
|*Hosts*|Filtrar por um ou mais hosts.|
|*Nome*|Filtrar por nome do item.|
|*Chave*|Filtrar por chave do item.|
|*Mapeamento de valores*|Filtrar pelo mapa de valores utilizado.<br>Este parâmetro não é exibido se a opção *Hosts* estiver vazia.|
|*Tipo*|Filtrar por tipo de item (Zabbix agent, SNMP agent, etc.).|
|*Tipo de informação*|Filtrar por tipo de informação (Numérico sem sinal, ponto flutuante, etc.).|
|*Histórico*|Filtrar por quanto tempo o histórico do item é mantido.|
|*Tendências*|Filtrar por quanto tempo as tendências do item são mantidas.|
|*Intervalo de atualização*|Filtrar por intervalo de atualização do item.|
|*Tags*|Especifique tags para limitar o número de items exibidos. É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas)<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas)<br>**Não existe** - exclui os nomes de tags especificados<br>**Diferente** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas)<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas)<br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou<br>**Ou** - basta que uma condição seja atendida|
|*Estado*|Filtrar por estado do item - *Normal* ou *Não suportado*.|
|*Status*|Filtrar por status do item - *Habilitado* ou *Desabilitado*.|
|*Triggers*|Filtrar items com (ou sem) triggers.|
|*Herdado*|Filtrar items herdados (ou não herdados) de um template.|
|*Descoberta*|Filtrar items descobertos (ou não descobertos) por descoberta de baixo nível.|

[comment]: # ({/db6089a4-d8727c20})

[comment]: # ({5ae3bf5b-ffa67bd4})
##### Usando subfiltro

O subfiltro permite modificar ainda mais o filtro do filtro principal.

Ele contém links clicáveis para acesso rápido aos itens relacionados. Os itens são relacionados por uma entidade comum - tag, tipo de item, estado do item, intervalo de atualização do item, etc. Quando uma entidade é clicada, ela é destacada com um fundo cinza e os itens são imediatamente filtrados (não é necessário clicar em *Aplicar* no filtro principal).
Clicar em outra entidade a adiciona aos resultados filtrados.
Clicar novamente na entidade remove o filtro.

![](../../../../../../assets/en/manual/web_interface/item_subfilter.png){width="600"}

Os subfiltros são gerados com base nos dados filtrados, que são limitados a 1000 registros. Se você quiser ver mais registros no subfiltro, precisa aumentar o valor do parâmetro *Limite para resultados de pesquisa e filtro* (em *Administração* -> *Geral* -> *[GUI](/manual/web_interface/frontend_sections/administration/general#gui)*).

Ao contrário do filtro principal, o subfiltro é atualizado a cada solicitação de atualização da tabela para sempre ter informações atualizadas sobre as opções de filtragem disponíveis e seus números de contador.

O número de entidades exibidas é limitado a 100 horizontalmente. Se houver mais, um ícone de reticências é exibido no final; ele não é clicável.

Um número ao lado de cada entidade clicável indica o número de itens agrupados nela (com base nos resultados do filtro principal).
Quando uma entidade é clicada, os números com outras entidades disponíveis são exibidos com um sinal de mais indicando quantos itens podem ser adicionados à seleção atual.
Entidades sem itens não são exibidas, a menos que tenham sido selecionadas anteriormente no subfiltro.

[comment]: # ({/5ae3bf5b-ffa67bd4})

[comment]: # ({6192d6e3-6192d6e3})
# 1 Serviços

[comment]: # ({/6192d6e3-6192d6e3})

[comment]: # ({0f670bd5-dfc7b2ba})
### Visão geral

Nesta seção, você pode ver um status de alto nível de todos os serviços que foram configurados no Zabbix, com base na sua infraestrutura.

Um serviço pode ser uma hierarquia composta por vários níveis de outros serviços, chamados de serviços "filhos", que são atributos para o status geral do serviço (veja também uma visão geral da funcionalidade de [monitoramento de serviços](/manual/it_services)).

As principais categorias de status do serviço são *OK* ou *Problema*, onde o status *Problema* é expresso pelo nome e cor de gravidade do problema correspondente.

Enquanto o modo de visualização permite monitorar os serviços com seu status e outros detalhes, você também pode [configurar](/manual/web_interface/frontend_sections/services/service#editing-services) a hierarquia de serviços nesta seção (adicionar/editar serviços, serviços filhos) alternando para o modo de edição.

Para alternar do modo de visualização para o modo de edição (e vice-versa), clique no respectivo botão no canto superior direito:

-   ![](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/services_view_mode.png) -
    visualizar serviços
-   ![](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/services_edit_mode.png) -
    adicionar/editar serviços e serviços filhos

Observe que o acesso à edição depende das configurações de [função do usuário](/manual/web_interface/frontend_sections/users/user_roles).

[comment]: # ({/0f670bd5-dfc7b2ba})

[comment]: # ({a3df40db-9c989a32})
### Visualizando serviços

![](../../../../../assets/en/manual/web_interface/services_view.png){width="600"}

Uma lista dos serviços existentes é exibida.

Dados exibidos:

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Nome do serviço.<br>O nome do serviço é um link para os [detalhes do serviço](#service-details).<br>O número após o nome indica quantos [serviços filhos](#service-details) o serviço possui.|
|*Status*|Status do serviço:<br>**OK** - sem problemas<br>**\<cor e severidade do problema\>** - indica um problema e sua severidade. Em caso de múltiplos problemas, a cor e a severidade do problema mais crítico são exibidas.|
|*Causa raiz*|Problemas subjacentes que afetam direta ou indiretamente o status do serviço são listados.<br>Os mesmos problemas são listados conforme retornado pela macro {SERVICE.ROOTCAUSE} [macro](/manual/appendix/macros/supported_by_location).<br>Clique no nome do problema para ver mais detalhes sobre ele em *Monitoramento* → *Problemas*.<br>Problemas que não afetam o status do serviço não estão na lista.|
|*Criado em*|O horário em que o serviço foi criado é exibido.|
|*Tags*|As [tags](/manual/it_services/service_tree#service-tags) do serviço são exibidas. As tags são usadas para identificar um serviço em [ações](/manual/web_interface/frontend_sections/alerts/actions) de serviço e [SLAs](/manual/web_interface/frontend_sections/services/sla).|

[comment]: # ({/a3df40db-9c989a32})

[comment]: # ({84099469-84099469})
##### Botões

Os botões do modo de visualização, comuns a todas as seções, estão descritos na página
[Monitoramento](/manual/web_interface/frontend_sections/monitoring#view_mode_buttons).

[comment]: # ({/84099469-84099469})

[comment]: # ({6363368e-a1995254})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os serviços do seu interesse.

![](../../../../../assets/en/manual/web_interface/services_filter.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Filtrar pelo nome do serviço.|
|*Status*|Filtrar pelo status do serviço.|
|*Apenas serviços sem filhos*|Marque a caixa de seleção para exibir apenas serviços sem serviços filhos. Este parâmetro está disponível apenas no [modo de edição](#editing-services) de serviços.|
|*Apenas serviços sem tags de problema*|Marque a caixa de seleção para exibir apenas serviços sem tags de problema. Este parâmetro está disponível apenas no [modo de edição](#editing-services) de serviços.|
|*Tags*|Filtrar pelo nome e valor da tag do serviço, ou pelo nome e valor da tag de problema do serviço (no [modo de edição](#editing-services) de serviços).<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Diferente** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou;<br>**Ou** - basta que uma condição seja atendida.|

[comment]: # ({/6363368e-a1995254})

[comment]: # ({f6008afa-512ba2ca})
### Editando serviços

Clique no botão *Editar* para acessar o modo de edição. Quando estiver no modo de edição, a listagem é complementada com caixas de seleção antes das entradas e também estas opções adicionais:

-   ![](../../../../../assets/en/manual/web_interface/add_service.png) -
    adicionar um serviço filho a este serviço
-   ![](../../../../../assets/en/manual/web_interface/edit_service.png) -
    editar este serviço
-   ![](../../../../../assets/en/manual/web_interface/delete_service.png) -
    excluir este serviço

![](../../../../../assets/en/manual/web_interface/services_edit.png){width="600"}

Para [configurar](/manual/it_services/service_tree#service-configuration) um novo serviço, clique no botão
*Criar serviço* no canto superior direito.

[comment]: # ({/f6008afa-512ba2ca})

[comment]: # ({14689056-10028f4d})
### Detalhes do serviço

Para acessar os detalhes do serviço, clique no nome do serviço. Para retornar à 
lista de todos os serviços, clique em *Todos os serviços*.

Os detalhes do serviço incluem a caixa de informações e a lista de serviços filhos.

![](../../../../../assets/en/manual/web_interface/service_details.png){width="600"}

Para acessar a caixa de informações, clique na guia *Info*. A caixa de informações contém as 
seguintes entradas:

- Nomes dos serviços pais (se houver)
- Status atual deste serviço
- SLA(s) atual(is) deste serviço, no formato `Nome do SLA:indicador de nível de serviço`. 'Nome do SLA' também é um link para o relatório de SLA deste serviço. Se você posicionar o mouse na caixa de informações ao lado do indicador de nível de serviço (SLI), uma lista de informações pop-up será exibida com detalhes do SLI. O indicador de nível de serviço exibe o nível de serviço atual, em porcentagem.
- Tags do serviço

A caixa de informações também contém um link para a [configuração do serviço](/manual/it_services/service_tree#service-configuration).

Para usar o filtro para serviços filhos, clique na guia *Filtro*.

Quando estiver no modo de edição, a listagem de serviços filhos é complementada com opções adicionais de edição:

-   ![](../../../../../assets/en/manual/web_interface/add_service.png) -
    adicionar um serviço filho a este serviço
-   ![](../../../../../assets/en/manual/web_interface/edit_service.png) -
    editar este serviço
-   ![](../../../../../assets/en/manual/web_interface/delete_service.png) -
    excluir este serviço

[comment]: # ({/14689056-10028f4d})



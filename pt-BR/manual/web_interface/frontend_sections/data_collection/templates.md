[comment]: # ({adaceae4-e8fbaf7c})
# 3 Templates

[comment]: # ({/adaceae4-e8fbaf7c})

[comment]: # ({1fef069c-2fff982e})
#### Visão geral

Na seção *Coleta de dados* → *Templates*, os usuários podem configurar e manter templates.

Uma lista dos templates existentes com seus detalhes é exibida.

![](../../../../../assets/en/manual/web_interface/templates.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do template.<br>Clicar no nome do template abre o [formulário de configuração](/manual/config/templates/template#creating_a_template) do template.|
|*Hosts*|Número de hosts editáveis aos quais o template está vinculado; hosts somente leitura não estão incluídos.<br>Clicar em *Hosts* abrirá a lista de hosts filtrando apenas aqueles que estão vinculados ao template.|
|*Entidades (Itens, Triggers, Gráficos, Dashboards, Descoberta, Web)*|Número das respectivas entidades no template (exibido em cinza).<br>Clicar no nome da entidade irá, na listagem completa dessa entidade, filtrar apenas aquelas que pertencem ao template.|
|*Templates vinculados*|Templates que estão [vinculados](/manual/config/templates/nesting) ao template.|
|*Vinculado a templates*|Templates aos quais o template está [vinculado](/manual/config/templates/nesting).|
|*Fornecedor*, *Versão*|Fornecedor e versão do template; exibido se a configuração do template contiver essas informações, e apenas para [templates prontos para uso](/manual/config/templates_out_of_the_box), [templates importados](/manual/xml_export_import/templates#importing) ou templates modificados através da [API de Template](/manual/api/reference/template).<br>Para templates prontos para uso, a versão é exibida da seguinte forma: versão principal do Zabbix, delimitador ("-"), número de revisão (aumentado a cada nova versão do template e reiniciado a cada versão principal do Zabbix). Por exemplo, 6.4-0, 6.4-3, 7.0-0, 7.0-3.|
|*Tags*|[Tags](/manual/config/tagging) do template, com macros não resolvidas.|

Para [configurar um novo template](/manual/config/templates/template), clique no botão *Criar template* no canto superior direito.

Para [importar um template](/manual/xml_export_import/templates#importing) de um arquivo YAML, XML ou JSON, clique no botão *Importar* no canto superior direito.

[comment]: # ({/1fef069c-2fff982e})

[comment]: # ({b55c7499-f09409e4})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os templates de seu interesse.
Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O link *Filtro* está disponível abaixo dos botões *Criar template* e *Importar*.
Se você clicar nele, um filtro ficará disponível onde você pode filtrar os templates por grupo de templates, templates vinculados, nome e tags.

![](../../../../../assets/en/manual/web_interface/template_filter.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Grupos de templates*|Filtra por um ou mais grupos de templates.<br>Especificar um grupo de templates pai seleciona implicitamente todos os grupos aninhados.|
|*Templates vinculados*|Filtra por templates vinculados diretamente.|
|*Nome*|Filtra pelo nome do template.|
|*Fornecedor*|Filtra pelo fornecedor do template.|
|*Versão*|Filtra pela versão do template.|
|*Tags*|Filtra pelo nome e valor da tag do template.<br>A filtragem é possível apenas por tags no nível do template (não herdadas). É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Não é igual** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou;<br>**Ou** - basta que uma condição seja atendida.|

[comment]: # ({/b55c7499-f09409e4})

[comment]: # ({dbb94a8e-1ff75389})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Exportar* - exporta o template para um arquivo YAML, XML ou JSON;
-   *Atualização em massa* - [atualiza várias propriedades](/manual/config/templates/mass) para vários templates de uma vez;
-   *Excluir* - exclui o template, mas mantém suas entidades vinculadas (items, triggers, etc.) nos hosts;
-   *Excluir e limpar* - exclui o template e suas entidades vinculadas dos hosts.

Para usar essas opções, marque as caixas de seleção antes dos respectivos
templates e clique no botão desejado.

[comment]: # ({/dbb94a8e-1ff75389})

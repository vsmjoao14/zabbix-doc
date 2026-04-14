[comment]: # ({41736fb0-41736fb0})
# 2 Triggers

[comment]: # ({/41736fb0-41736fb0})

[comment]: # ({13dc8479-6da73e9a})
#### Visão geral

A lista de triggers de um template pode ser acessada em *Coleta de dados → Templates* clicando em *Triggers* para o respectivo template.

![](../../../../../../assets/en/manual/web_interface/template_triggers.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Severidade*|A severidade do trigger é exibida tanto pelo nome quanto pela cor de fundo da célula.|
|*Template*|Template ao qual o trigger pertence.<br>Desde o Zabbix 7.0.4, clicar no nome do template abre o [formulário de configuração](/manual/config/templates/template#creating_a_template) do template.<br>Esta coluna é exibida apenas se vários templates ou nenhum template estiverem selecionados no filtro.|
|*Nome*|Nome do trigger exibido como um link azul para os detalhes do trigger.<br>Clicar no nome do trigger abre o [formulário de configuração](/manual/config/triggers/trigger#configuration) do trigger.<br>Se o trigger for herdado de outro template, o nome do template é exibido antes do nome do trigger como um link cinza. Clicar no link do template abre a lista de triggers no nível daquele template.|
|*Dados operacionais*|Definição dos dados operacionais do trigger, contendo strings arbitrárias e macros que serão resolvidas dinamicamente em *Monitoramento* → *Problemas*.|
|*Expressão*|A expressão do trigger é exibida. A parte template-item da expressão é exibida como um link, levando ao formulário de configuração do item.|
|*Status*|O status do trigger é exibido - *Habilitado* ou *Desabilitado*. Clicando no status você pode alterá-lo - de Habilitado para Desabilitado (e vice-versa).|
|*Tags*|Se um trigger contiver tags, o nome e o valor da tag serão exibidos nesta coluna.|

Para configurar um novo trigger, clique no botão *Criar trigger* no canto superior direito.

[comment]: # ({/13dc8479-6da73e9a})

[comment]: # ({4829e943-4829e943})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

- *Ativar* - altera o status do gatilho para *Ativado*
- *Desativar* - altera o status do gatilho para *Desativado*
- *Copiar* - copia os gatilhos para outros hosts ou modelos
- *Atualização em massa* - atualiza várias propriedades para vários gatilhos
    de uma vez só
- *Excluir* - exclui os gatilhos

Para usar essas opções, marque as caixas de seleção antes do respectivo
acionadores e, em seguida, clique no botão necessário.

[comment]: # ({/4829e943-4829e943})

[comment]: # ({2b440d6e-4b90c6e1})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os triggers do seu interesse.
Para melhor desempenho na pesquisa, os dados são pesquisados com macros
não resolvidas.

O ícone *Filtro* está disponível no canto superior direito. Clicando nele,
será aberto um filtro onde você pode especificar os critérios de filtragem desejados.

![](../../../../../../assets/en/manual/web_interface/template_trigger_filter.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Grupos de template*|Filtrar por um ou mais grupos de template.<br>Ao especificar um grupo de template pai, todos os grupos aninhados são implicitamente selecionados.|
|*Templates*|Filtrar por um ou mais templates.<br>Se grupos de template já estiverem selecionados acima, a seleção de template será limitada a esses grupos.|
|*Nome*|Filtrar por nome do trigger.|
|*Severidade*|Selecione para filtrar por uma ou várias severidades de trigger.|
|*Status*|Filtrar por status do trigger.|
|*Tags*|Filtrar por nome e valor da tag do trigger. É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tag especificados<br>**Igual** - inclui os nomes e valores de tag especificados (diferencia maiúsculas de minúsculas)<br>**Contém** - inclui os nomes de tag especificados onde os valores de tag contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas)<br>**Não existe** - exclui os nomes de tag especificados<br>**Diferente** - exclui os nomes e valores de tag especificados (diferencia maiúsculas de minúsculas)<br>**Não contém** - exclui os nomes de tag especificados onde os valores de tag contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas)<br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou<br>**Ou** - basta que uma condição seja atendida<br>Macros e [funções de macro](/manual/config/macros/macro_functions) são suportadas nos campos de nome e valor da tag.|
|*Herdado*|Filtrar triggers herdados (ou não herdados) de templates vinculados.|
|*Com dependências*|Filtrar triggers com (ou sem) dependências.|

[comment]: # ({/2b440d6e-4b90c6e1})

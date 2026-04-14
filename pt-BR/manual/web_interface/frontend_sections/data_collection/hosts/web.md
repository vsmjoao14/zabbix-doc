[comment]: # ({0decccc5-0decccc5})
# 5 Cenários Web

[comment]: # ({/0decccc5-0decccc5})

[comment]: # ({d9920c17-f081f01c})
#### Visão geral

A [lista de cenários web](/manual/web_monitoring) de um host pode ser acessada em *Coleta de dados → Hosts*
clicando em *Web* para o respectivo host.

Uma lista de cenários web existentes é exibida.

![](../../../../../../assets/en/manual/web_interface/web_scenarios.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do cenário web. Clicar no nome do cenário web abre o [formulário de configuração](/manual/web_monitoring#configuring-a-web-scenario) do cenário web.<br>Se o cenário web do host pertence a um template, o nome do template é exibido antes do nome do cenário web como um link cinza. Clicar no link do template abrirá a lista de cenários web no nível do template.|
|*Número de etapas*|O número de etapas que o cenário contém.|
|*Intervalo de atualização*|Com que frequência o cenário é executado.|
|*Tentativas*|Quantas tentativas de execução das etapas do cenário web são realizadas.|
|*Autenticação*|O método de autenticação é exibido - Basic, NTLM, Kerberos, Digest ou Nenhum.|
|*Proxy HTTP*|Exibe o proxy HTTP ou 'Não' se não for usado.|
|*Status*|O status do cenário web é exibido - *Habilitado* ou *Desabilitado*.<br>Clicando no status você pode alterá-lo.|
|*Tags*|As tags do cenário web são exibidas.<br>Até três tags (pares nome:valor) podem ser exibidas. Se houver mais tags, um link "..." é exibido, permitindo ver todas as tags ao passar o mouse.|
|*Info*|Se tudo estiver funcionando corretamente, nenhum ícone é exibido nesta coluna. Em caso de erros, um ícone quadrado com a letra "i" é exibido. Passe o mouse sobre o ícone para ver uma dica de ferramenta com a descrição do erro.|

Para configurar um novo cenário web, clique no botão *Criar cenário web*
no canto superior direito.

[comment]: # ({/d9920c17-f081f01c})

[comment]: # ({ad6a5f7b-1f28be9a})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Habilitar* - altera o status do cenário para *Habilitado*
-   *Desabilitar* - altera o status do cenário para *Desabilitado*
-   *Limpar histórico e tendências* - limpa os dados de histórico e tendências dos cenários
-   *Excluir* - exclui os cenários web

Para usar essas opções, marque as caixas de seleção antes dos respectivos cenários web e clique no botão desejado.

[comment]: # ({/ad6a5f7b-1f28be9a})

[comment]: # ({fa10c5cb-a55df61a})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os cenários nos quais está interessado.
Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O link *Filtro* está disponível acima da lista de cenários web.
Clicando nele, será aberto um filtro onde você pode especificar os critérios de filtragem desejados.

![](../../../../../../assets/en/manual/web_interface/web_scenario_filter.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Grupos de hosts*|Filtrar por um ou mais grupos de hosts.<br>Ao especificar um grupo de hosts pai, todos os grupos de hosts aninhados são implicitamente selecionados.|
|*Hosts*|Filtrar por um ou mais hosts.<br>Se grupos de hosts já estiverem selecionados acima, a seleção de hosts será limitada a esses grupos.|
|*Status*|Filtrar pelo status do cenário web.|
|*Tags*|Filtrar por nome e valor da tag do cenário web.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Há vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Diferente** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou;<br>**Ou** - basta que uma condição seja atendida.|

[comment]: # ({/fa10c5cb-a55df61a})

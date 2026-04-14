[comment]: # ({0decccc5-0decccc5})
# 5 Cenários Web

[comment]: # ({/0decccc5-0decccc5})

[comment]: # ({a342cc6f-ebe4d9df})
#### Visão geral

A lista de [cenários web](/manual/web_monitoring) para um template pode ser acessada em *Coleta de dados
→ Templates* clicando em *Web* para o respectivo template.

Uma lista de cenários web existentes é exibida.

![](../../../../../../assets/en/manual/web_interface/template_web_scenarios.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do cenário web. Clicar no nome do cenário web abre o [formulário de configuração](/manual/web_monitoring#configuring-a-web-scenario) do cenário web.<br>Se o cenário web for herdado de outro template, o nome do template é exibido antes do nome do cenário web como um link cinza. Clicar no link do template abre a lista de cenários web no nível daquele template.|
|*Número de etapas*|O número de etapas que o cenário contém.|
|*Intervalo de atualização*|Com que frequência o cenário é executado.|
|*Tentativas*|Quantas tentativas de execução das etapas do cenário web são realizadas.|
|*Autenticação*|O método de autenticação é exibido - Basic, NTLM, Kerberos, Digest ou Nenhum.|
|*Proxy HTTP*|Exibe o proxy HTTP ou 'Não' se não for usado.|
|*Status*|O status do cenário web é exibido - *Habilitado* ou *Desabilitado*.<br>Clicando no status você pode alterá-lo.|
|*Tags*|As tags do cenário web são exibidas.<br>Até três tags (pares nome:valor) podem ser exibidas. Se houver mais tags, um link "..." é exibido que permite ver todas as tags ao passar o mouse.|

Para configurar um novo cenário web, clique no botão *Criar cenário web*
no canto superior direito.

[comment]: # ({/a342cc6f-ebe4d9df})

[comment]: # ({915ace12-915ace12})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

- *Ativar* - altera o status do cenário para *Ativado*
- *Desativar* - altera o status do cenário para *Desativado*
- *Excluir* - exclui os cenários da web

Para usar essas opções, marque as caixas de seleção antes do respectivo web
cenários e, em seguida, clique no botão necessário.

[comment]: # ({/915ace12-915ace12})

[comment]: # ({b10ebbac-647d252a})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os cenários nos quais está interessado.
Para melhor desempenho de pesquisa, os dados são pesquisados com macros não resolvidas.

O link *Filtro* está disponível acima da lista de cenários web. Se você clicar nele, um filtro ficará disponível onde você pode filtrar cenários por grupo de template, template, status e tags.

![](../../../../../../assets/en/manual/web_interface/template_web_scenario_filter.png){width="600"}

[comment]: # ({/b10ebbac-647d252a})

[comment]: # aside: 1

[comment]: # ({057bb0ae-a79e0e24})
# Objeto do painel

Os objetos a seguir estão diretamente relacionados à API `dashboard`.

[comment]: # ({/057bb0ae-a79e0e24})

[comment]: # ({2f0cf290-63e4049e})
### Dashboard

O objeto dashboard possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|dashboardid|ID|ID do dashboard.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome do dashboard.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|userid|ID|ID do usuário que é o proprietário do dashboard.|
|private|integer|Tipo de compartilhamento do dashboard.<br><br>Valores possíveis:<br>0 - dashboard público;<br>1 - *(padrão)* dashboard privado.|
|display\_period|integer|Período padrão de exibição da página (em segundos).<br><br>Valores possíveis: 10, 30, 60, 120, 600, 1800, 3600.<br><br>Padrão: 30.|
|auto\_start|integer|Iniciar apresentação de slides automaticamente.<br><br>Valores possíveis:<br>0 - não iniciar apresentação de slides automaticamente;<br>1 - *(padrão)* iniciar apresentação de slides automaticamente.|

[comment]: # ({/2f0cf290-63e4049e})

[comment]: # ({8068dbc3-b88f0a6a})
### Página do dashboard

O objeto de página do dashboard possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|dashboard\_pageid|ID|ID da página do dashboard.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|name|string|Nome da página do dashboard.<br><br>Padrão: string vazia.|
|display\_period|integer|Período de exibição da página do dashboard (em segundos).<br><br>Valores possíveis: 0, 10, 30, 60, 120, 600, 1800, 3600.<br><br>Padrão: 0 (usará o período de exibição padrão da página).|
|widgets|array|Array de objetos [dashboard widget](object#dashboard-widget).|

[comment]: # ({/8068dbc3-b88f0a6a})

[comment]: # ({7f427e90-2938b685})
#### Widget do dashboard

O objeto widget do dashboard possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|widgetid|ID|ID do widget do dashboard.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|type|string|Tipo do widget do dashboard.<br><br>Valores possíveis:<br>actionlog - Log de ações;<br>clock - Relógio;<br>*(obsoleto)* dataover - Visão geral dos dados;<br>discovery - Status da descoberta;<br>favgraphs - Gráficos favoritos;<br>favmaps - Mapas favoritos;<br>gauge - Medidor;<br>geomap - Geomapa;<br>graph - Gráfico (clássico);<br>graphprototype - Protótipo de gráfico;<br>honeycomb - Colmeia;<br>hostavail - Disponibilidade do host;<br>hostnavigator - Navegador de host;<br>itemhistory - Histórico do item;<br>itemnavigator - Navegador de item;<br>item - Valor do item;<br>map - Mapa;<br>navtree - Árvore de navegação do mapa;<br>piechart - Gráfico de pizza;<br>problemhosts - Hosts com problemas;<br>problems - Problemas;<br>problemsbysv - Problemas por severidade;<br>slareport - Relatório de SLA;<br>svggraph - Gráfico;<br>systeminfo - Informações do sistema;<br>tophosts - Principais hosts;<br>toptriggers - Principais triggers;<br>trigover - Visão geral das triggers;<br>url - URL;<br>web - Monitoramento web.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|name|string|Nome personalizado do widget.|
|x|integer|Posição horizontal a partir do lado esquerdo do dashboard.<br><br>Os valores possíveis variam de 0 a 71.|
|y|integer|Posição vertical a partir do topo do dashboard.<br><br>Os valores possíveis variam de 0 a 63.|
|width|integer|A largura do widget.<br><br>Os valores possíveis variam de 1 a 72.|
|height|integer|A altura do widget.<br><br>Os valores possíveis variam de 1 a 64.|
|view\_mode|integer|O modo de visualização do widget.<br><br>Valores possíveis:<br>0 - *(padrão)* visualização padrão do widget;<br>1 - com cabeçalho oculto;|
|fields|array|Array de objetos [campo do widget do dashboard](object#dashboard-widget-field).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- veja widgets individuais em [Campos do widget do dashboard](/manual/api/reference/dashboard/widget_fields)|

[comment]: # ({/7f427e90-2938b685})

[comment]: # ({80d139ee-5b20bc04})
##### Campo do widget do dashboard

O objeto de campo do widget do dashboard possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|type|integer|Tipo do campo do widget.<br><br>Valores possíveis:<br>0 - Inteiro;<br>1 - String;<br>2 - Grupo de hosts;<br>3 - Host;<br>4 - Item;<br>5 - Protótipo de item;<br>6 - Gráfico;<br>7 - Protótipo de gráfico;<br>8 - Mapa;<br>9 - Serviço;<br>10 - SLA;<br>11 - Usuário;<br>12 - Ação;<br>13 - Tipo de mídia.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|name|string|Nome do campo do widget.<br><br>Valores possíveis: veja [Campos do widget do dashboard](/manual/api/reference/dashboard/widget_fields).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|mixed|Valor do campo do widget dependendo do tipo.<br><br>Valores possíveis: veja [Campos do widget do dashboard](/manual/api/reference/dashboard/widget_fields).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/80d139ee-5b20bc04})

[comment]: # ({ef4c6e72-5c8b3411})
### Grupo de usuários do dashboard

Lista de permissões do dashboard com base nos grupos de usuários. Possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|usrgrpid|ID|ID do grupo de usuários.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|permission|integer|Tipo de nível de permissão.<br><br>Valores possíveis:<br>2 - somente leitura;<br>3 - leitura e gravação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/ef4c6e72-5c8b3411})

[comment]: # ({2e421fc3-d34afa0c})
### Usuário do dashboard

Lista de permissões do dashboard com base nos usuários. Possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|userid|ID|ID do usuário.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|permission|integer|Tipo de nível de permissão.<br><br>Valores possíveis:<br>2 - somente leitura;<br>3 - leitura e gravação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/2e421fc3-d34afa0c})

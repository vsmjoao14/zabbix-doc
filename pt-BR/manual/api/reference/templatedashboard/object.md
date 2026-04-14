[comment]: # aside: 1

[comment]: # ({02b4b5b1-1d7fc2e5})
# Objeto de dashboard de template

Os seguintes objetos estão diretamente relacionados à API `templatedashboard`.

[comment]: # ({/02b4b5b1-1d7fc2e5})

[comment]: # ({f75a8b47-e0343baf})
### Dashboard de template

O objeto dashboard de template possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|dashboardid|ID|ID do dashboard de template.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome do dashboard de template.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|templateid|ID|ID do template ao qual o dashboard pertence.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *constante*<br>- *obrigatório* para operações de criação|
|display\_period|integer|Período padrão de exibição da página (em segundos).<br><br>Valores possíveis: 10, 30, 60, 120, 600, 1800, 3600.<br><br>Padrão: 30.|
|auto\_start|integer|Iniciar apresentação de slides automaticamente.<br><br>Valores possíveis:<br>0 - não iniciar apresentação de slides automaticamente;<br>1 - *(padrão)* iniciar apresentação de slides automaticamente.|
|uuid|string|Identificador universal único, usado para vincular dashboards de template importados aos já existentes. Gerado automaticamente, se não fornecido.|

[comment]: # ({/f75a8b47-e0343baf})

[comment]: # ({414153e6-69f1df50})
### Página do dashboard do template

O objeto de página do dashboard do template possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|dashboard\_pageid|ID|ID da página do dashboard.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|name|string|Nome da página do dashboard.<br><br>Padrão: string vazia.|
|display\_period|integer|Período de exibição da página do dashboard (em segundos).<br><br>Valores possíveis: 0, 10, 30, 60, 120, 600, 1800, 3600.<br><br>Padrão: 0 (usará o período de exibição padrão da página).|
|widgets|array|Array de objetos [widget do dashboard do template](object#template-dashboard-widget).|

[comment]: # ({/414153e6-69f1df50})

[comment]: # ({778c0b4e-9c7cc873})
#### Widget de dashboard de template

O objeto widget de dashboard de template possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|widgetid|ID|ID do widget de dashboard.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|type|string|Tipo do widget de dashboard.<br><br>Valores possíveis:<br>actionlog - Log de ação;<br>clock - Relógio;<br>*(obsoleto)* dataover - Visão geral dos dados;<br>discovery - Status de descoberta;<br>favgraphs - Gráficos favoritos;<br>favmaps - Mapas favoritos;<br>gauge - Medidor;<br>graph - Gráfico (clássico);<br>graphprototype - Protótipo de gráfico;<br>honeycomb - Favo de mel;<br>hostavail - Disponibilidade do host;<br>hostnavigator - Navegador de host;<br>itemnavigator - Navegador de item;<br>item - Valor do item;<br>map - Mapa;<br>navtree - Árvore de navegação de mapa;<br>piechart - Gráfico de pizza;<br>plaintext - Texto simples;<br>problemhosts - Hosts com problemas;<br>problems - Problemas;<br>problemsbysv - Problemas por severidade;<br>slareport - Relatório de SLA;<br>svggraph - Gráfico;<br>systeminfo - Informações do sistema;<br>tophosts - Principais hosts;<br>toptriggers - Principais triggers;<br>trigover - Visão geral de triggers;<br>url - URL;<br>web - Monitoramento web.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|name|string|Nome personalizado do widget.|
|x|integer|Posição horizontal a partir do lado esquerdo do dashboard.<br><br>Os valores possíveis variam de 0 a 71.|
|y|integer|Posição vertical a partir do topo do dashboard.<br><br>Os valores possíveis variam de 0 a 63.|
|width|integer|A largura do widget.<br><br>Os valores possíveis variam de 1 a 72.|
|height|integer|A altura do widget.<br><br>Os valores possíveis variam de 1 a 64.|
|view\_mode|integer|O modo de visualização do widget.<br><br>Valores possíveis:<br>0 - *(padrão)* visualização padrão do widget;<br>1 - com cabeçalho oculto;|
|fields|array|Array de objetos [campo de widget de dashboard de template](object#template-dashboard-widget-field).|

[comment]: # ({/778c0b4e-9c7cc873})

[comment]: # ({fbce811f-76d2eb3b})
##### Campo de widget de dashboard de template

O objeto de campo de widget de dashboard de template possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|type|integer|Tipo do campo do widget.<br><br>Valores possíveis:<br>0 - Inteiro;<br>1 - String;<br>4 - Item;<br>5 - Protótipo de item;<br>6 - Gráfico;<br>7 - Protótipo de gráfico;<br>8 - Mapa;<br>9 - Serviço;<br>10 - SLA;<br>11 - Usuário;<br>12 - Ação;<br>13 - Tipo de mídia.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|name|string|Nome do campo do widget.<br><br>Valores possíveis: veja [Campos de widget de dashboard](/manual/api/reference/dashboard/widget_fields). Observe que alguns parâmetros relacionados ao host (por exemplo, *Grupos de hosts*, *Excluir grupos de hosts* e *Hosts* no widget [*Problemas*](/manual/api/reference/dashboard/widget_fields/problems#parameters), *Grupos de hosts* no widget [*Disponibilidade do host*](/manual/api/reference/dashboard/widget_fields/host_availability#parameters), etc.) não estão disponíveis ao configurar o widget em um dashboard de template. Isso ocorre porque dashboards de template exibem dados apenas do host ao qual o template está vinculado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|mixed|Valor do campo do widget dependendo do tipo.<br><br>Valores possíveis: veja [Campos de widget de dashboard](/manual/api/reference/dashboard/widget_fields). Observe que alguns parâmetros relacionados ao host (por exemplo, *Grupos de hosts*, *Excluir grupos de hosts* e *Hosts* no widget [*Problemas*](/manual/api/reference/dashboard/widget_fields/problems#parameters), *Grupos de hosts* no widget [*Disponibilidade do host*](/manual/api/reference/dashboard/widget_fields/host_availability#parameters), etc.) não estão disponíveis ao configurar o widget em um dashboard de template. Isso ocorre porque dashboards de template exibem dados apenas do host ao qual o template está vinculado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/fbce811f-76d2eb3b})

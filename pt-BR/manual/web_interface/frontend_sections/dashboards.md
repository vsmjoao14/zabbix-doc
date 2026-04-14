[comment]: # (tags: dashboard, screen)

[comment]: # ({c51ed5d4-e22ef2ab})
# 1 Dashboards

[comment]: # ({/c51ed5d4-e22ef2ab})

[comment]: # ({9b93be01-6e26b249})
#### Visão geral

A seção *Dashboards* foi projetada para exibir resumos de todas as informações importantes em um **dashboard**.

Embora apenas um dashboard possa ser exibido por vez, é possível configurar vários dashboards. Cada dashboard pode conter uma ou várias páginas que podem ser alternadas em uma apresentação de slides.

Uma página de dashboard consiste em widgets e cada widget é projetado para exibir informações de um determinado tipo e fonte, que pode ser um resumo, um mapa, um gráfico, o relógio, etc.

O acesso aos hosts nos widgets depende das [permissões](/manual/config/users_and_usergroups/permissions#access-to-hosts) do host.

![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard.png){width="600"}

Páginas e widgets são adicionados ao dashboard e editados no modo de edição do dashboard. As páginas podem ser visualizadas e alternadas no modo de visualização do dashboard.

O período de tempo exibido nos widgets de gráfico é controlado pelo [seletor de *Período de tempo*](/manual/web_interface/time_period_selector) localizado acima dos widgets. O rótulo do seletor de *Período de tempo*, localizado à direita, exibe o período de tempo atualmente selecionado. Clicar no rótulo da guia permite expandir e recolher o seletor de *Período de tempo*.

[comment]: # ({/9b93be01-6e26b249})

[comment]: # ({787bc96d-33700391})
##### Tamanho do dashboard

A largura mínima de um dashboard é de 1200 pixels. O dashboard não será reduzido abaixo dessa largura; em vez disso, uma barra de rolagem horizontal será exibida se a janela do navegador for menor do que isso.

A largura máxima de um dashboard é a largura da janela do navegador. Os widgets do dashboard se estendem horizontalmente para se ajustar à janela.
Ao mesmo tempo, um widget do dashboard não pode ser estendido horizontalmente além dos limites da janela.

Horizontalmente, o dashboard é composto por 72 colunas de largura sempre igual, que se estendem/reduzem dinamicamente (mas não para menos de 1200 pixels no total).

Verticalmente, o dashboard pode conter no máximo 64 linhas; cada linha tem uma altura fixa de 70 pixels.

Um widget pode, portanto, ter até 72 colunas de largura e 64 linhas de altura.

[comment]: # ({/787bc96d-33700391})

[comment]: # ({35e7d1ae-66f99095})
#### Visualizando dashboards

Para visualizar todos os dashboards configurados, clique em *Todos os dashboards* logo abaixo do título da seção.

![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboards.png)

Os dashboards são exibidos com uma tag de [compartilhamento](#sharing):

-   *Meu* - indica um dashboard de propriedade do usuário atual
-   *Compartilhado* - indica um dashboard público ou um dashboard privado compartilhado com qualquer usuário ou grupo de usuários

Observe que as tags de compartilhamento são exibidas apenas para os dashboards de propriedade do usuário atual.
Os dashboards de outros usuários são listados sem tags de compartilhamento.

O filtro localizado à direita acima da lista permite filtrar dashboards pelo nome e por aqueles criados pelo usuário atual.

Para excluir um ou vários dashboards, marque as caixas de seleção dos respectivos dashboards e clique em *Excluir* abaixo da lista.

[comment]: # ({/35e7d1ae-66f99095})

[comment]: # ({fe41bbb5-211bf3e2})
#### Visualizando um dashboard

Para visualizar um dashboard, clique em seu nome na lista de dashboards.

Ao **visualizar** um dashboard, as seguintes opções estão disponíveis:

|   |   |   |
|-|----------|----------------------------------------|
|![](../../../../assets/en/manual/web_interface/dashboard_edit_button.png){width="107"}|<|Alternar para o modo de **edição** do dashboard.<br>O modo de edição também é aberto quando um novo dashboard está sendo criado e quando você clica no botão de edição ![](../../../../assets/en/manual/web_interface/widget_edit.png) de um widget.|
|![](../../../../assets/en/manual/web_interface/dashboard_action_menu2.png)|<|Abre o menu de ações (veja as descrições das ações abaixo).|
|![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard_view_actions.png){width="208"}|<|*Compartilhar* - editar as [preferências de compartilhamento](#sharing) do dashboard.<br>*Criar novo* - [criar](#creating_a_dashboard) um novo dashboard.<br>*Clonar* - criar um novo dashboard copiando as propriedades do existente. Primeiro, será solicitado que você insira os parâmetros do dashboard. Em seguida, o novo dashboard é aberto no modo de edição com todos os widgets do dashboard original.<br>*Excluir* - excluir o dashboard.<br>*Criar novo relatório* - abre uma janela pop-up com o [formulário de configuração](/manual/config/reports) do relatório. Desabilitado se o usuário não tiver permissão para gerenciar relatórios agendados.<br>*Visualizar relatórios relacionados* - abre uma janela pop-up com uma lista de relatórios existentes baseados no dashboard atual. Desabilitado se não houver relatórios relacionados ou se o usuário não tiver permissão para visualizar relatórios agendados.|
|![](../../../../assets/en/manual/web_interface/button_kiosk.png)|<|Exibe apenas o conteúdo da página ([modo quiosque](/manual/web_interface/frontend_sections/monitoring#view_mode_buttons)).<br>O modo quiosque também pode ser acessado com os seguintes parâmetros de URL: `/zabbix.php?action=dashboard.view&kiosk=1`.<br>Para sair para o modo normal: `/zabbix.php?action=dashboard.view&kiosk=0`|

[comment]: # ({/fe41bbb5-211bf3e2})

[comment]: # ({dbdc6806-da387b0f})
##### Compartilhamento

Os dashboards podem ser públicos ou privados.

Dashboards públicos são visíveis para todos os usuários. Dashboards privados são visíveis apenas para seu proprietário e para os usuários/grupos de usuários adicionados nas [preferências de compartilhamento](#sharing).

Para editar o status de compartilhamento de um dashboard, clique na opção *Compartilhamento* no menu de ações ao visualizar um único dashboard:

|Parâmetro|Descrição|
|---------|-----------|
|*Tipo*|Selecione o tipo de dashboard:<br>**Privado** - o dashboard é visível apenas para grupos de usuários e usuários selecionados<br>**Público** - o dashboard é visível para todos|
|*Lista de compartilhamento de grupos de usuários*|Selecione os grupos de usuários que terão acesso ao dashboard.<br>Você pode permitir acesso somente leitura ou leitura e gravação.|
|*Lista de compartilhamento de usuários*|Selecione os usuários que terão acesso ao dashboard.<br>Você pode permitir acesso somente leitura ou leitura e gravação.|

Veja [Permissões para dashboards](#permissions-to-dashboards) para saber como as opções de compartilhamento limitam as ações disponíveis para os usuários.

[comment]: # ({/dbdc6806-da387b0f})

[comment]: # ({538b420a-226e4f93})
#### Editando um dashboard

Ao **editar** um dashboard, as seguintes opções estão disponíveis:

|   |   |   |
|-|----------|----------------------------------------|
|![](../../../../assets/en/manual/web_interface/dashboard_properties.png)|<|Editar os [parâmetros](#creating_a_dashboard) gerais do dashboard.|
|![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard_add_button.png)|<|Adicionar um novo widget.<br>Clicar no botão de seta abrirá o menu de ações (veja as descrições das ações abaixo).|
| |![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard_edit_actions.png)|*Adicionar widget* - adiciona um novo widget<br>*Adicionar página* - adiciona uma nova página<br>*Colar widget* - cola um widget copiado. Esta opção fica desabilitada se nenhum widget tiver sido copiado. Apenas uma entidade (widget ou página) pode ser copiada por vez.<br>*Colar página* - cola uma página copiada. Esta opção fica desabilitada se nenhuma página tiver sido copiada.|
|![](../../../../assets/en/manual/web_interface/dashboard_save.png)|<|Salvar as alterações do dashboard.|
|![](../../../../assets/en/manual/web_interface/dashboard_cancel.png)|<|Cancelar as alterações do dashboard.|

[comment]: # ({/538b420a-226e4f93})

[comment]: # ({539b1090-4750aaf1})
#### Criando um dashboard

É possível criar um novo dashboard de duas maneiras:

-   Clique em *Criar dashboard*, ao visualizar todos os dashboards
-   Selecione *Criar novo* no menu de ações, ao visualizar um único dashboard

Primeiro, será solicitado que você insira os parâmetros gerais do dashboard:

![dashboard\_properties.png](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard_properties.png)

|Parâmetro|Descrição|
|--|--------|
|*Proprietário*|Selecione o usuário do sistema que será o proprietário do dashboard.|
|*Nome*|Insira o nome do dashboard.|
|*Período padrão de exibição da página*|Selecione o período pelo qual uma página do dashboard será exibida antes de alternar para a próxima página em uma [apresentação de slides](#creating_a_slideshow).|
|*Iniciar apresentação de slides automaticamente*|Marque esta caixa de seleção para executar uma apresentação de slides automaticamente quando houver mais de uma página de dashboard.|

Ao clicar em *Aplicar*, um dashboard vazio será aberto:

![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard_add.png){width="600"}

Para preencher o dashboard, você pode adicionar widgets e páginas.

Clique no botão *Salvar alterações* para salvar o dashboard. Se você clicar em *Cancelar*, o dashboard não será criado.

[comment]: # ({/539b1090-4750aaf1})

[comment]: # ({f204a47d-0136f9fd})
#### Adicionando widgets

Você pode adicionar vários [widgets](/manual/web_interface/frontend_sections/dashboards/widgets) (Log de ações, Relógio, Status de descoberta, etc.) a um dashboard.
Os widgets podem ser adicionados de duas maneiras:

-   Clique no botão *Adicionar* ou na seta ao lado dele e selecione *Adicionar widget* no menu de ações.
    Após configurar o widget, ele será adicionado em seu tamanho padrão e posicionado após qualquer widget existente.

![](../../../../assets/en/manual/web_interface/dashboard_add_button.png)

-   Mova o mouse para um espaço vazio no dashboard.
    Observe que um espaço reservado aparece, então clique nele para abrir o formulário de configuração do widget.
    Após configurar o widget, ele será adicionado em seu tamanho padrão ou redimensionado para caber no espaço disponível.
    Alternativamente, arraste o espaço reservado para determinar o tamanho do widget e solte-o para abrir o formulário de configuração do widget (se um widget for [copiado](#copyingpasting-widgets) para a área de transferência, você será solicitado primeiro a escolher entre *Adicionar widget* ou *Colar widget*).

| | |
|-|-|
|![](../../../../assets/en/manual/web_interface/dashboard_click.png)|![](../../../../assets/en/manual/web_interface/dashboard_select.png)|

No formulário de configuração do widget:

1.  Selecione o tipo de widget.
2.  Configure os parâmetros do widget.
3.  Clique em *Adicionar* para adicionar o widget ao dashboard.

![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widget_add.png){width="600"}

#### Editando widgets

Cada widget inclui controles em seu canto superior direito:

-   ![](../../../../assets/en/manual/web_interface/widget_edit.png) - editar o widget
-   ![](../../../../assets/en/manual/web_interface/button_widget_menu.png) - abrir o [menu do widget](#widget_menu)

Após editar, clique em *Aplicar* no widget e depois em *Salvar alterações* no canto superior direito do dashboard para aplicar suas alterações.

[comment]: # ({/f204a47d-0136f9fd})

[comment]: # ({dd8de031-c9679ae2})
#### Copiando/colando widgets

Você pode copiar e colar widgets do dashboard para criar rapidamente novos widgets com a mesma configuração.
Os widgets podem ser copiados e colados dentro do mesmo dashboard ou entre dashboards abertos em abas diferentes.

Para copiar um widget, use o [menu do widget](#widget_menu). Para colar um widget copiado (disponível no [modo de edição](#editing-a-dashboard) do dashboard):

-   Clique na seta ao lado do botão *Adicionar* e selecione *Colar widget*.
-   Alternativamente, clique em uma área vazia do dashboard e selecione *Colar widget*.

Você também pode colar um widget copiado sobre um widget existente usando a opção *Colar* no seu [menu de widget](#widget_menu).

[comment]: # ({/dd8de031-c9679ae2})

[comment]: # ({6d7c0c7f-70c1bf80})
#### Criando uma apresentação de slides

Uma apresentação de slides será executada automaticamente se o dashboard contiver duas ou mais páginas (consulte [Adicionando páginas](#adding_pages)) e se uma das seguintes condições for verdadeira:

-   A opção *Iniciar apresentação de slides automaticamente* estiver marcada nas propriedades do dashboard
-   A URL do dashboard contiver o parâmetro `slideshow=1`

As páginas são alternadas de acordo com os intervalos definidos nas propriedades do dashboard e das páginas individuais. Clique em:

-   *Parar apresentação de slides* - para parar a apresentação de slides
-   *Iniciar apresentação de slides* - para iniciar a apresentação de slides

![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard_page_tabs.png)

Os controles relacionados à apresentação de slides também estão disponíveis no [modo quiosque](#viewing_a_dashboard) (onde apenas o conteúdo da página é exibido):

-   ![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/slideshow_stop_kiosk.png) -
    parar apresentação de slides
-   ![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/slideshow_start_kiosk.png) -
    iniciar apresentação de slides
-   ![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/slideshow_back_kiosk.png) -
    voltar uma página
-   ![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/slideshow_next_kiosk.png) -
    ir para a próxima página

[comment]: # ({/6d7c0c7f-70c1bf80})

[comment]: # ({cb3ddb4e-53487df8})
#### Adicionando páginas

Para adicionar uma nova página a um dashboard:

-   Certifique-se de que o dashboard está no [modo de
    edição](#viewing-a-dashboard)
-   Clique na seta ao lado do botão *Adicionar* e selecione a opção
    *Adicionar página*

![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard_page_add.png)

-   Preencha os parâmetros gerais da página e clique em *Aplicar*. Se
    você deixar o nome em branco, a página será adicionada com o nome
    `Página N`, onde 'N' é o número incremental da página. O período de
    exibição da página permite personalizar por quanto tempo uma página
    é exibida em uma apresentação de slides.

![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard_page_properties.png)

Uma nova página será adicionada, indicada por uma nova aba (*Página 2*).

![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard_page_new.png)

As páginas podem ser reordenadas arrastando e soltando as abas das
páginas. A reordenação mantém a nomenclatura original da página. Sempre
é possível ir para cada página clicando em sua aba.

Quando uma nova página é adicionada, ela está vazia. Você pode adicionar
widgets a ela conforme descrito acima.

[comment]: # ({/cb3ddb4e-53487df8})

[comment]: # ({284ad334-90a8c064})
#### Copiando/colando páginas

As páginas do dashboard podem ser copiadas e coladas, permitindo criar uma nova página
com as propriedades de uma existente. Elas podem ser coladas no mesmo
dashboard ou em um dashboard diferente.

Para colar uma página existente no dashboard, primeiro copie-a, usando o
[menu da página](#page_menu):

![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard_page_copy.png)

Para colar a página copiada:

-   Certifique-se de que o dashboard está no [modo de edição](#viewing-a-dashboard)
-   Clique na seta ao lado do botão *Adicionar* e selecione a opção *Colar página*

[comment]: # ({/284ad334-90a8c064})

[comment]: # ({00f487c9-7680d810})
#### Menu da página

O menu da página pode ser aberto clicando nos três pontos
![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/dashboard_page_menu.png)
ao lado do nome da página:

![](../../../../assets/en/manual/web_interface/frontend_sections/dashboards/page_menu.png)

Ele contém as seguintes opções:

-   *Copiar* - copia a página
-   *Excluir* - exclui a página (as páginas só podem ser excluídas no
    modo de edição do dashboard)
-   *Propriedades* - personaliza os parâmetros da página (o nome e o período de exibição da página em uma apresentação de slides)

[comment]: # ({/00f487c9-7680d810})

[comment]: # ({1f5816b7-0d0ccdf9})
#### Menu do widget

O menu do widget contém diferentes opções dependendo se o dashboard está no modo de edição ou visualização:

|Menu do widget|Opções|
|----|------|
|No modo de edição do dashboard:<br>![widget\_menu\_edit.png](../../../../assets/en/manual/web_interface/widget_menu_edit.png)|*Copiar* - copia o widget<br>*Colar* - cola um widget copiado sobre este widget<br>Esta opção fica desabilitada se nenhum widget foi copiado.<br>*Excluir* - exclui o widget|
|No modo de visualização do dashboard:<br>![widget\_menu\_view.png](../../../../assets/en/manual/web_interface/widget_menu_view.png)|*Copiar* - copia o widget<br>*Baixar imagem* - baixa o widget como uma imagem PNG<br>(disponível apenas para widgets de [gráfico](/manual/web_interface/frontend_sections/dashboards/widgets/graph)/[gráfico clássico](/manual/web_interface/frontend_sections/dashboards/widgets/graph_classic))<br>*Intervalo de atualização* - seleciona a frequência de atualização<br>do conteúdo do widget|

[comment]: # ({/1f5816b7-0d0ccdf9})

[comment]: # ({2c31e4e3-3fd2543c})
#### Permissões para dashboards

As permissões para dashboards para usuários comuns e usuários do tipo 'Admin' (desde que o acesso aos dashboards e a opção *Criar e editar dashboards* estejam habilitados para a [função de usuário](/manual/web_interface/frontend_sections/users/user_roles#default-permissions) atribuída a eles) são limitadas conforme descrito abaixo.

-   Eles podem visualizar e clonar um dashboard público mesmo que nenhum usuário ou grupo de usuários seja adicionado nas [preferências de compartilhamento](#sharing) do dashboard.
-   Eles podem visualizar e clonar um dashboard privado se tiverem pelo menos direitos de *Leitura* definidos por meio das [preferências de compartilhamento](#sharing).
-   Eles podem editar e excluir um dashboard apenas se tiverem direitos de *Leitura e gravação* definidos por meio das [preferências de compartilhamento](#sharing).
-   Eles não podem alterar o proprietário do dashboard.

[comment]: # ({/2c31e4e3-3fd2543c})


